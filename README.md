# Zero-Dependency Lean 4 Formal Complexity & Quantum Oracle Corpus

- **Author:** Ivan Antsipau (Lida, Belarus)
- **Toolchain:** Lean `v4.35.0` (`Init`-only — zero `Mathlib`, zero `Std`, zero `sorryAx`)
- **Verification:** Audited via `#print axioms` (`[propext, Classical.choice, Quot.sound]`)

## 1. Classical Circuit Complexity & Barriers (350+ Verified Modules)

1. **Master Overview Preprint** — 21 Zenodo deposits covering 20 Ramsey & circuit complexity benchmarks (`10.5281/zenodo.24948795`)
2. **Complete Classical Core (350 Modules, 1,659 Theorems)** — Schnorr `3n - 3`, Khrapchenko `n^2`, Subbotovskaya shrinkage, Razborov–Smolensky, Razborov sunflower (`10.5281/zenodo.25104124`)
3. **Complexity Theory Barriers & Proof Complexity (27 Modules)** — Relativization, Natural Proofs, Algebrization, Karp–Lipton, Williams, GCT, `AC0-Frege`, `LK`, `Cutting Planes`, `SoS` (`10.5281/zenodo.25103844`)
4. **Karchmer–Wigderson & `NC1 != mNC1` (Modules M234–M238)** — KW equivalence, Fooling Sets, Savitch reachability (`10.5281/zenodo.25103525`)

## 2. Quantum Complexity & Oracle Separations (Modules M239–M246)

1. **M239 — Clifford+T & `P <= BQP`** (`QuantumComplexity_M239.lean`, MD5 `13887a7356db8c7796ebb53aaaab745e`) — `10.5281/zenodo.25024537`
2. **M240 — Bernstein–Vazirani & `P^A != BQP^A`** (`BernsteinVaziraniOracle_M240.lean`, MD5 `9e10648f1f19a14c972d9cc231724fce`) — `10.5281/zenodo.25104972`
3. **M241 — Simon's Algorithm & `BPP^A != BQP^A`** (`SimonOracle_M241.lean`, MD5 `bf4b8719d5492cda9a5043751b281604`) — `10.5281/zenodo.25106256`
4. **M242 — Grover Search & BBBV `Omega(sqrt(2^n))`** (`GroverBBBVOracle_M242.lean`, MD5 `62757092ad4593bbaadfbd6cbcc17b76`) — `10.5281/zenodo.25107180`
5. **M243 — Feynman Path Integral & `BQP <= PSPACE / PP`** (`FeynmanPathBQP_PP_M243.lean`, MD5 `c18e0642d09b63fde85035059acfaef4`) — `10.5281/zenodo.25107560`
6. **M244 — Quantum Fourier Transform & Shor Reduction** (`QuantumFourierOrderFinding_M244.lean`, MD5 `2b198c6f968bce23b2eb0eac51c8602b`) — `10.5281/zenodo.25107919`
7. **M245 — Forrelation & `BQP^A` vs `PH^A`** (`ForrelationBQP_PH_M245.lean`, MD5 `4ce282fcd80c7b45a2c7e7a547f51e7c`) — `10.5281/zenodo.25120406`
8. **M246 — Unitary Evolution & `BQP`-Completeness** (`QuantumCircuitEvalBQPComplete_M246.lean`, MD5 `9874843c71be3d223d83920a784714d7`) — `10.5281/zenodo.25121817`

## Quick Verification

Download any `.lean` deposit file and run:

```bash
lean <ModuleName>.lean
```
# lean4-zero-dependency-complexity-corpus-
