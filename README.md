# Noise-Robust Langevin Extension (Rounded Transition)

**ID:** `eq-paper1-langevin-noise`  
**Tier:** derived  
**Score:** 84  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\dot{\phi}=\Delta-\lambda G\sin\phi + \sqrt{2D}\,\eta(t)
$$

## Description

Adds phase diffusion to the Adler/RSJ dynamics. Locking becomes 'almost locked' with exponentially rare slips; the sharp lock/slip transition rounds but remains detectable via r_b. Essential for any real experimental comparison.

## Assumptions

- White noise approximation valid (correlation time ≪ phase dynamics timescale).
- D > 0 but small enough that lock survives (D ≪ λG).
- Stratonovich vs Itô distinction negligible for additive noise.

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
