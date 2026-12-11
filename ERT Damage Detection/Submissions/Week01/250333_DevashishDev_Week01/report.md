# Week 1: Least squares on a two-layer composite bar

**ID:** 250333_DevashishDev

## Experimental parameters (from my data file)

- Bar length L = 0.1 m, interface at d = 0.0306 m, grounded end at x = L
- Cross-section A = 1e-4 m², current I = 0.002 A, so J = I/A = 20 A/m²
- Probe noise standard deviation: noise_std = 0.005 V (5 mV), 25 probes

## Part A: Physics

**A1. Why J is the same in both layers.** In steady state, with no current sources, charge conservation gives ∇·J = 0. The sides of the bar are insulated, so no current leaks out and the current flows only along x. Then ∇·J = 0 reduces to dJ/dx = 0, so J is constant along the whole bar, including across the interface. Both layers carry the same J = I/A.

**A2. What is continuous and what jumps at x = d.** The voltage φ and the current density J are continuous at x = d. The electric field E jumps.

- φ is continuous: from the given formula, φ(d⁻) = Jρ₁·(d − d) + Jρ₂(L − d) = Jρ₂(L − d), and φ(d⁺) = Jρ₁·0 + Jρ₂(L − d) = Jρ₂(L − d). The two limits are equal.
- J is continuous because of A1.
- E = J/σ, and J is the same on both sides while σ changes from σ₁ to σ₂, so E jumps. Their ratio is

  E₂/E₁ = (J/σ₂)/(J/σ₁) = σ₁/σ₂.
