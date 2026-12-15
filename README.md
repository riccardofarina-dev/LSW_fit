# LSW fitting of photoluminescence spectra

This notebook fits a photoluminescence (PL) spectrum with two models:

| Function | Model | Use it when |
|---|---|---|
| `LSW_Fit` | Lasher-Stern-Würfel (LSW) emission | you only need the band-edge peak |
| `LSW_SkewedVoigt_Fit` | LSW emission + skewed Voigt peak | a second peak at higher energy is present |

## Files

Keep these in the same folder:

- `LSW_fitting.ipynb`: fit functions (first cell) and example (second cell)
- `G_convolution.npz`: precomputed function G used by the LSW model (arrays `epsilon` and `G_values`)
- `spectrum.h5`: spectrum to fit, with two datasets of equal length:
  - `energy`: photon energy in eV
  - `spectrum_energy`: intensity in arbitrary units

## Quick start

1. Install the required packages:

   ```
   pip install numpy scipy matplotlib lmfit h5py
   ```

2. Run the first cell to load G and define the functions.
3. In the second cell, set `fpath` to your file and adjust the fit windows (in eV):

   ```python
   result_lsw  = LSW_Fit(spectrum, energy, fit_start=0.51, fit_end=0.75)
   result_full = LSW_SkewedVoigt_Fit(spectrum, energy, fit_start=0.51, fit_end=1)
   ```

4. Run the second cell. It prints the fitted parameters and plots both fits next to each other.

For `LSW_Fit`, the window should contain only the band-edge peak. For `LSW_SkewedVoigt_Fit`, it should contain both peaks.

## Reading the results

Both functions return a dictionary. Each parameter is a `(value, error)` pair, where the error is the standard error from the fit:

```python
Eg, Eg_err = result_lsw["E_g"]
T, T_err   = result_full["T_c"]
```

`result["fit_curve"]` is the fitted curve, evaluated at `result["energy"]`. It covers the full energy range of the data, so it is an extrapolation outside the fit window.

## The models

### LSW

```
I(E) = A · √γ · E² · G((E − E_g)/γ) · 1/[exp((E − Δμ)/(k_B·T_c)) − 1] · {1 − 2/[exp((E − Δμ)/(2·k_B·T_c)) + 1]}
```

G is a square-root density of states convolved with an exponential tail. It describes absorption above the bandgap and the tail below it:

```
G(ε) = 1/2 · ∫ √(ε − x) · exp(−|x|) dx,   x from −∞ to ε
```

The last two factors of I(E) are the thermal emission term and the band-filling correction.

| Key in `LSW_Fit` | Key in `LSW_SkewedVoigt_Fit` | Meaning | Unit |
|---|---|---|---|
| `A` | `A1` | Amplitude | arb. |
| `Delta_mu` | `Delta_mu` | Quasi-Fermi level splitting | eV |
| `E_g` | `E_g1` | Bandgap | eV |
| `T_c` | `T_c` | Carrier temperature | K |
| `gamma` | `gamma1` | Tail broadening energy | eV |

### Skewed Voigt

This is an empirical line shape for the second peak, taken from `lmfit.lineshapes.skewed_voigt` and added to the LSW term.

| Key | Meaning | Unit |
|---|---|---|
| `amplitude` | Peak area (of the normalized spectrum) | eV |
| `center` | Center of the Voigt before skewing | eV |
| `sigma` | Gaussian width | eV |
| `gamma_v` | Lorentzian width | eV |
| `skew` | Asymmetry: negative = tail towards low energy, 0 = symmetric | – |

When `skew` is not zero, `center` is **not** the position of the peak maximum. Read the maximum from the fitted curve instead.

## Example output

Band-edge parameters obtained from the spectrum in the notebook:

| Parameter | LSW (0.51–0.75 eV) | LSW + skewed Voigt (0.51–1 eV) |
|---|---|---|
| Δμ (eV) | 0.6406 ± 0.0007 | 0.6411 ± 0.0003 |
| E_g (eV) | 0.574 ± 0.001 | 0.571 ± 0.001 |
| T_c (K) | 90 ± 3 | 78 ± 2 |
| γ (eV) | 0.017 ± 0.001 | 0.015 ± 0.001 |

## Practical notes

- **Normalization.** Each spectrum is divided by its maximum before fitting. This affects only `A`/`A1` and `amplitude`. Multiply them by `spectrum.max()` to return to the original intensity scale.
- **Poor or failed fit.** The initial guesses (`p0`) and bounds (`lower`, `upper`) are set inside each fit function for a bandgap near 0.6 eV and a second peak between 0.7 and 1.0 eV. Change them for other samples, and check that no fitted value sits on a bound.
- **"Residuals are not finite" error.** The LSW formula is undefined when a data point is exactly at E = Δμ. The initial guess for Δμ is 0.5 eV, so start the window slightly above it (e.g. 0.51 eV) or change the guess.
- **Very large errors on both `A` and `Delta_mu`.** These two parameters cannot be separated when Δμ is several k_B·T_c below E_g. In that case, do not rely on the fitted Δμ.
