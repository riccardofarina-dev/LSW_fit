# LSW fitting of photoluminescence spectra

This Python jupyter notebook fits a photoluminescence (PL) spectrum from a semiconnductor with two models:

| Function | Model | PL spectrum to fit |
|---|---|---|
| `LSW_Fit` | Lasher-Stern-Würfel (LSW) emission | band-edge spectrum peak |
| `LSW_SkewedVoigt_Fit` | LSW emission + skewed Voigt peak | band-edge + second peak (substrate) |

## Files

Keep these in the same folder:

- `LSW_fitting.ipynb`: fit functions (first cell) and example (second cell)
- `G_convolution.npz`: precomputed function G used by the LSW model (arrays `epsilon` and `G_values`)
- `spectrum.h5`: example of spectrum to fit, containing:
  - `energy`: photon energy in eV
  - `spectrum_energy`: intensity in arbitrary units

## Quick start

1. Required Python packages:

   ```
   pip install numpy scipy matplotlib lmfit h5py
   ```

2. Run the first cell to load G and define the functions.
3. In the second cell, set `fpath` to your file. The fits are performed with the following call. 
The fitting window should be sufficiently wide to include the entire spectrum.

   ```python
   result_lsw  = LSW_Fit(spectrum, energy, fit_start=0.51, fit_end=0.75) #eV
   result_full = LSW_SkewedVoigt_Fit(spectrum, energy, fit_start=0.51, fit_end=1) #eV
   ```

    Both functions return a dictionary. Each parameter is a `(value, error)` pair, where the error is the standard error from the fit:
  
  ```python
  Eg, Eg_err = result_lsw["E_g"]
  T, T_err   = result_full["T_c"]
  ```



4. In case the fit fails, initial paramters can be modified in cell 1.
   ```python
    # Bounds and initial guesses for [A, Δμ, E_g, T_c, γ]
    lower = [0,      0.2, 0.2, 0,      0.0001]
    upper = [np.inf, 0.8, 0.9, np.inf, 0.1   ]
    p0    = [0.01,   0.5, 0.6, 100,    0.01  ]

    
    # [A1, Δμ, E_g1, T_c, γ1, amplitude, center, sigma, gamma_v, skew]
    lower = [0,      0.2, 0.4,  0,      0.0001, 0,      0.70, 0.001, 0.001, -10]
    upper = [np.inf, 0.8, 0.75, np.inf, 0.1,    np.inf, 1.00, 0.5,   0.5,   10 ]
    p0    = [0.01,   0.5, 0.55, 100,    0.01,   0.01,   0.85, 0.02,  0.02,  0  ]

   ```


## The models

### LSW

$$
I(E) = A \sqrt{\gamma} E^2 G\left(\frac{E - E_g}{\gamma}\right) \frac{1}{\exp\left(\frac{E - \Delta\mu}{k_B T_c}\right) - 1} \left[1 - \frac{2}{\exp\left(\frac{E - \Delta\mu}{2 k_B T_c}\right) + 1}\right]
$$

By considering the substitution $x = \frac{E - \Delta\mu}{k_B T_c}$, the final formula becomes:

$$
I(E) = A \sqrt{\gamma} E^2 G\left(\frac{E - E_g}{\gamma}\right) \frac{1}{\left(e^{x/2} + 1\right)^2}
$$

$G$ is a square-root density of states convolved with an exponential tail. It describes absorption above the bandgap and the tail below it:

$$
G(\varepsilon) = \frac{1}{2} \int_{-\infty}^{\varepsilon} \sqrt{\varepsilon - x'} e^{-|x'|} dx'
$$

The following table explain the fitting parameters for the LSW model:

| Key in `LSW_Fit` | Key in `LSW_SkewedVoigt_Fit` | Meaning | Unit |
|---|---|---|---|
| `A` | `A1` | Amplitude | arb. |
| `Delta_mu` | `Delta_mu` | Quasi-Fermi level splitting (chemical potential) | eV |
| `E_g` | `E_g1` | Bandgap | eV |
| `T_c` | `T_c` | Carrier temperature | K |
| `gamma` | `gamma1` | Urbach tail broadening energy | eV |

### Skewed Voigt

The Voigt profile is an empirical fitting function for the second peak from the substrate (if present). The model is based on `lmfit.lineshapes.skewed_voigt` function from the lmfit package and added to the LSW term.

| Key | Meaning | Unit |
|---|---|---|
| `amplitude` | Peak amplitude (of the normalized spectrum) | eV |
| `center` | Center of the Voigt before skewing | eV |
| `sigma` | Gaussian width | eV |
| `gamma_v` | Lorentzian width | eV |
| `skew` | Asymmetry factor: negative = tail towards low energy, 0 = symmetric | – |

NOTE: When `skew` is not zero, `center` is **not** the position of the peak maximum!

## Example of fitting

![LSW and LSW + skewed Voigt fits](Example_fit.svg)

*`spectrum.h5` fitted with the LSW model (fitting range 0.51–0.75 eV) and the LSW + skewed Voigt model (fitting range 0.51–1 eV).*

| Parameter | Unit | LSW | LSW + skewed Voigt |
|---|---|---|---|
| $A$ | arb. | 19.1 ± 1.0 | 16.7 ± 0.4 |
| $\Delta\mu$ | eV | 0.6406 ± 0.0007 | 0.6411 ± 0.0003 |
| $E_g$ | eV | 0.5739 ± 0.0014 | 0.5713 ± 0.0007 |
| $T_c$ | K | 90 ± 3 | 78.5 ± 1.6 |
| $\gamma$ | eV | 0.0168 ± 0.0009 | 0.0151 ± 0.0006 |
| amplitude | eV | – | 0.0659 ± 0.0012 |
| center | eV | – | 0.9146 ± 0.0004 |
| sigma | eV | – | 0.0820 ± 0.0039 |
| gamma_v | eV | – | 0.0270 ± 0.0055 |
| skew | – | – | −4.4 ± 0.3 |


## Practical notes

- **Normalization.** Each spectrum is divided by its maximum before fitting. This affects only `A`/`A1` and `amplitude`. Multiply them by `spectrum.max()` to return to the original intensity scale.
- **Very large errors on both `A` and `Delta_mu`.** This happens when Δμ is well below the bandgap, $E_g - \Delta\mu \gg k_B T_c$ (low excitation or high temperature). The emission occurs mostly at $E \gtrsim E_g$, so $x = (E - \Delta\mu)/(k_B T_c)$ is large, the +1 in the denominator is negligible, and:

  $$\frac{1}{\left(e^{x/2} + 1\right)^2} \approx e^{-x} = e^{\Delta\mu/(k_B T_c)} \cdot e^{-E/(k_B T_c)}$$

  The term $e^{\Delta\mu/(k_B T_c)}$ (Boltzmann tail) does not depend on energy, so Δμ becomes a scaling factor, exactly like `A`. The fit can only determine the product $A \cdot e^{\Delta\mu/(k_B T_c)}$, not the two parameters separately. When Δμ is close to or above $E_g$, this simplification is not valid anymore, therefore the Boltzmann tail factor is not separated from the energy.

## Acknowledgment
A huge thanks to my colleague Victor T. van Lange (PhD from Eindhoven University of Technology) for the initial version of the LSW fitting code and for the initial introduction to the model.  

