# The Spring, the Three Times, and the Square Law

**Scientific Operation Note (`EB-2026-12-11-01`) · 11 December 2026 · Phantom O'Vanish (Stephen M. Griffin)**  
**Companion to:** [The Phantom IQ Challenge — The silo model](Phantom-IQ-Challenge.md#the-silo-model) · [Phrasebook Phrase 14](Phrasebook.md)  
**HAT Shelf:** Linear, Duffing, and gas-spring arithmetic — `Derived` · Three-times bound — `Postulated` · Silo analogy — `Metaphor`

Nothing here is a claim about a real silo; it is the arithmetic of the stored-potential model and its fallible experimental test.

---

## 1. Linear Hooke's Law (`E = ½kx²`)

For a linear spring exerting restoring force `F = kx` (where `x` is compression from rest and `k` is the spring constant), the stored mechanical work is:

`W = ∫₀ˣ kx' dx' = ½kx²`

For two compressions `x₁` and `x₂`, the spring constant `k` cancels out in the energy ("pop") ratio:

`E₂ / E₁ = (x₂ / x₁)² = r²`, where `r = x₂ / x₁` is the compression ratio relative to baseline compression `x₁`.

| Compression ratio `r = x₂ / x₁` | Pop ratio `E₂ / E₁ = r²` | Note |
|---:|---:|---|
| `1.00×` | `1.00×` | Baseline compression `x₁` |
| `1.50×` | `2.25×` | +50% extra compression |
| **`1.7321×` (`√3`)** | **`3.00×`** | **+73.21% extra compression gives exact 3× pop** |
| **`2.00×`** | **`4.00×`** | **Double compression gives 4× pop (3× is a conservative 75% lower bound)** |
| `3.00×` | `9.00×` | Triple compression gives 9× pop, not 3× |

Hooke's law does not prove the three-times hypothesis; it fixes the linear compression ratio for `3×` pop at `√3 ≈ 1.7321` (+73.21% extra compression) and places a `3×` pop at double compression (`2.00×`) safely below the linear ideal (`4.00×`).

---

## 2. Where the Simple Law Can Bend (`1) Phantom submits:`)

> **1) Phantom submits:** Hooke's law is linear only for small deflections. A stiffening spring (`F = kx + αx³`, `α > 0`) stores more than `½kx²`, so three times the pop can arrive with less than 73% extra compression. A gas spring is nonlinear too. The silo is not literally a spring — the map is stored potential, and the exact curve is an experiment, not an assumption.

### 2.1 Stiffening Duffing Spring (`F = kx + αx³`, `α > 0`) — `Derived`

Integrating `F(x) = kx + αx³` yields `E(x) = ½kx² + ¼αx⁴`. Writing `β = αx₁² / (2k)` for the dimensionless ratio of quartic to quadratic stored energy at baseline compression `x₁`:

`E₂ / E₁ = (r² + βr⁴) / (1 + β)`

Note the physical mechanism: merely storing more energy does not lower the required compression ratio (doubling `k` cancels out in `E₂ / E₁`). What lowers `r` is the higher-order `x⁴` term outgrowing `x²`. As `β` increases from `0` to `∞`, the exact compression ratio for `3×` pop drops monotonically from `√3 = 1.7321×` (+73.21%), passes through exact `√2 = 1.4142×` (+41.42%) at `β = 1`, and approaches the pure-cubic lower floor `3^(1/4) = 1.3161×` (+31.61%).

### 2.2 Gas Springs (Ambient vs. Pre-Charged) — `Derived`

Let `s = Ax / V₀ ∈ [0, 1)` be the piston stroke fraction, `m = Pᵢ / P₀` the initial internal-to-ambient pressure ratio, and `γ` the polytropic exponent (`γ = 1.0` isothermal, `γ = 1.4` adiabatic air).

- **Ambient-filled cylinder (`m = 1`):** Stiffens continuously above Hooke's law with no cubic floor as the piston approaches bottom-out (`s → 1`). Across `s₁ ∈ [0.10, 0.50]`, `3×` pop arrives at `+46.01%` to `+68.78%` extra stroke (isothermal) or `+42.19%` to `+67.93%` extra stroke (adiabatic air).
- **Pre-charged commercial gas strut (`m = 5–10`, `s₁ = 0.10`):** High initial preload produces a nearly constant force at small strokes, so stored work grows almost linearly (`2.19×–2.21×` pop at `2×` stroke, needing `+156.09%–+159.19%` extra stroke for `3×` pop). This directly confirms that the exact curve is an experiment, not an assumption.

---

## 3. Verified Numerical Comparison Table (`Shelf: Derived`)

All 119 cells below were recomputed directly in Python (`r = x₂ / x₁`; `limit` = piston reaches full bottom-out `s = 1.0` at `2.00×` stroke).

| Spring Model | `r` for `2×` Pop | `r` for `3×` Pop | Extra for `3×` Pop | `r` for `4×` Pop | Pop at `1.50×` | Pop at `√3` (`1.732×`) | Pop at `2.00×` |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Hooke's law (linear, `F = kx`)** | **1.4142×** | **1.7321×** | **+73.21%** | **2.0000×** | **2.25×** | **3.00×** | **4.00×** |
| Duffing mild stiffening (`β = 0.10`) | 1.3622× | 1.6173× | +61.73% | 1.8184× | 2.51× | 3.55× | 5.09× |
| Duffing moderate stiffening (`β = 0.25`) | 1.3197× | 1.5359× | +53.59% | 1.7026× | 2.81× | 4.20× | 6.40× |
| Duffing strong stiffening (`β = 0.50`) | 1.2829× | 1.4705× | +47.05% | 1.6142× | 3.19× | 5.00× | 8.00× |
| **Duffing balanced stiffening (`β = 1.00`)** | **1.2496×** | **1.4142× (`√2`)** | **+41.42%** | **1.5402×** | **3.66×** | **6.00×** | **10.00×** |
| Duffing heavy stiffening (`β = 5.00`) | 1.2052× | 1.3416× | +34.16% | 1.4468× | 4.59× | 8.00× | 14.00× |
| **Pure cubic limit (`F = αx³`, `β → ∞`)** | **1.1892×** | **1.3161× (`3^(1/4)`)** | **+31.61%** | **1.4142×** | **5.06×** | **9.00×** | **16.00×** |
| Duffing mild softening (`β = −0.02`) | 1.4295× | 1.7711× | +77.11% | 2.0707× | 2.19× | 2.88× | 3.76× |
| Gas, ambient isothermal (`m=1, γ=1.0, s₁=0.10`) | 1.3937× | 1.6878× | +68.78% | 1.9304× | 2.34× | 3.17× | 4.32× |
| Gas, ambient isothermal (`m=1, γ=1.0, s₁=0.25`) | 1.3588× | 1.6132× | +61.32% | 1.8140× | 2.52× | 3.57× | 5.13× |
| Gas, ambient isothermal (`m=1, γ=1.0, s₁=0.40`) | 1.3175× | 1.5264× | +52.64% | 1.6807× | 2.85× | 4.40× | 7.30× |
| Gas, ambient adiabatic air (`m=1, γ=1.4, s₁=0.10`) | 1.3897× | 1.6793× | +67.93% | 1.9172× | 2.35× | 3.21× | 4.39× |
| Gas, ambient adiabatic air (`m=1, γ=1.4, s₁=0.25`) | 1.3484× | 1.5919× | +59.19% | 1.7820× | 2.59× | 3.72× | 5.44× |
| Gas, ambient adiabatic air (`m=1, γ=1.4, s₁=0.40`) | 1.3006× | 1.4938× | +49.38% | 1.6342× | 3.04× | 4.89× | 8.75× |
| Gas, ambient adiabatic air (`m=1, γ=1.4, s₁=0.50`) | 1.2643× | 1.4219× | +42.19% | 1.5295× | 3.69× | 7.43× | `limit` |
| Pre-charged gas strut (`m=5, γ=1.4, s₁=0.10`) | 1.8416× | 2.5609× | +156.09% | 3.1831× | 1.57× | 1.86× | 2.21× |
| Pre-charged gas strut (`m=10, γ=1.4, s₁=0.10`) | 1.8545× | 2.5919× | +159.19% | 3.2336× | 1.57× | 1.85× | 2.19× |

![Where the Square Law Bends: Hooke's Law, Duffing Stiffening, and Gas Springs](figures/spring_three_times_curves.png)

---

## 4. The Test (Tightened Under House Rule 11)

Measure the compression ratio `r = x₂ / x₁` and the pop ratio `E₂ / E₁`; plot the experimental point `(r, E₂ / E₁)` against Hooke's square law `E₂ / E₁ = r²`:

- **On the curve (`E₂ / E₁ ≈ r²`):** The linear Hookean model passes.
- **Above the curve (`E₂ / E₁ > r²`):** The spring is stiffening (Duffing `α > 0` or ambient gas compression), and Hooke's square law was **conservative**.
- **Below the curve (`E₂ / E₁ < r²`):** The system is softening, pre-loaded (like a pre-charged gas strut), or losing energy to damping/hysteresis, so Hooke's square law was **optimistic**. *(Note: only the owner's predicted `3×` pop at `2×` compression sits below Hooke's `4×` as a conservative lower bound.)*
- **If it flops:** Ker Plop — the test was designed to fail.

### Corrections Logged Beside the Record (House Rule 11 · 11 December 2026)

1. **Test-rule polarity:** The 7 December draft line *"Below it, the model is conservative"* is kept on record and clarified above for experimental data points (above `r²` = square law conservative; below `r²` = square law optimistic).
2. **Chart x-axis label:** The 7 December plot labelled its horizontal axis `"× the rest length"`. No physical spring compresses to `3×` its rest length; the corrected axis in `figures/spring_three_times_curves.png` is `"Compression ratio r = x₂ / x₁ (relative to baseline compression x₁)"`.

---

**Rights:** © 2026 Stephen M. Griffin (Phantom O'Vanish). Reuse with attribution.
