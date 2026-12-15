# Zero-Dependency Lean 4 Formal Complexity & Quantum Oracle Corpus

- **Author:** Ivan Antsipau (Lida, Belarus)
- **Toolchain:** Lean `v4.35.0` (`Init`-only — zero `Mathlib`, zero `Std`, zero `sorryAx`)
- **Verification:** Audited via `#print axioms` (`[propext, Classical.choice, Quot.sound]`)

## 1. Classical Circuit Complexity & Barriers (350+ Verified Modules)

1. **Master Overview Preprint** — 21 Zenodo deposits covering 20 Ramsey & circuit complexity benchmarks (`10.5281/zenodo.24948795`)
2. **Complete Classical Core (350 Modules, 1,659 Theorems)** — Schnorr `3n - 3`, Khrapchenko `n^2`, Subbotovskaya shrinkage, Razborov–Smolensky, Razborov sunflower (`10.5281/zenodo.25104124`)
3. **Complexity Theory Barriers & Proof Complexity (27 Modules)** — Relativization, Natural Proofs, Algebrization, Karp–Lipton, Williams, GCT, `AC0-Frege`, `LK`, `Cutting Planes`, `SoS` (`10.5281/zenodo.25103844`)
4. **Karchmer–Wigderson & `NC1 != mNC1` (Modules M234–M238)** — KW equivalence, Fooling Sets, Savitch reachability (`10.5281/zenodo.25103525`)

## 2. Quantum Complexity, Oracle Separations & Quantum Info (Modules M239–M247)

1. **M239 — Clifford+T & `P <= BQP`** (`QuantumComplexity_M239.lean`, MD5 `13887a7356db8c7796ebb53aaaab745e`) — `10.5281/zenodo.25024537`
2. **M240 — Bernstein–Vazirani & `P^A != BQP^A`** (`BernsteinVaziraniOracle_M240.lean`, MD5 `9e10648f1f19a14c972d9cc231724fce`) — `10.5281/zenodo.25104972`
3. **M241 — Simon's Algorithm & `BPP^A != BQP^A`** (`SimonOracle_M241.lean`, MD5 `bf4b8719d5492cda9a5043751b281604`) — `10.5281/zenodo.25106256`
4. **M242 — Grover Search & BBBV `Omega(sqrt(2^n))`** (`GroverBBBVOracle_M242.lean`, MD5 `62757092ad4593bbaadfbd6cbcc17b76`) — `10.5281/zenodo.25107180`
5. **M243 — Feynman Path Integral & `BQP <= PSPACE / PP`** (`FeynmanPathBQP_PP_M243.lean`, MD5 `c18e0642d09b63fde85035059acfaef4`) — `10.5281/zenodo.25107560`
6. **M244 — Quantum Fourier Transform & Shor Reduction** (`QuantumFourierOrderFinding_M244.lean`, MD5 `2b198c6f968bce23b2eb0eac51c8602b`) — `10.5281/zenodo.25107919`
7. **M245 — Forrelation & `BQP^A` vs `PH^A`** (`ForrelationBQP_PH_M245.lean`, MD5 `4ce282fcd80c7b45a2c7e7a547f51e7c`) — `10.5281/zenodo.25120406`
8. **M246 — Unitary Evolution & `BQP`-Completeness** (`QuantumCircuitEvalBQPComplete_M246.lean`, MD5 `9874843c71be3d223d83920a784714d7`) — `10.5281/zenodo.25121817`
9. **M247 — Holevo–Nayak Bound & `n`-Qubit Channel Capacity** (`HolevoBoundQuantumInfo_M247.lean`, MD5 `290de4c3c73f81ca57070e762ee07c47`) — `10.5281/zenodo.25133403`

## 3. Classical, Quantum & ZK Circuit Upper Bounds (Modules M248–M253)

1. **M248 — Lupanov `(k, s)`-Representation & `O(2^n / n)` Circuit Upper Bound** (`LupanovUpperBound_M248.lean`, MD5 `d843ff9dd5289182dfc13e04c3a7d4a7`) — `10.5281/zenodo.25134060`
2. **M249 — Barrington's Theorem (Width-5 `S_5` Branching Programs, Length `<= 4^d`)** (`BarringtonWidth5_M249.lean`, MD5 `b3df658ced56696a49d583c8b6100c41`) — `10.5281/zenodo.25134423`
3. **M250 — Savitch's Theorem (`NSPACE(s) <= DSPACE(s^2)`)** (`SavitchUpperBound_M250.lean`, MD5 `b241d59f2ca09d21aa366f2a1b226a51`) — `10.5281/zenodo.25135498`
4. **M251 — Quantum Amplitude Estimation (`QAE` Quadratic Speedup `O(1/eps)`)** (`QuantumAmplitudeEstimation_M251.lean`, MD5 `26fb5e27f084a0adf8a327687d2238d4`) — `10.5281/zenodo.25135635`
5. **M252 — Superdense Coding (`2 Bits/Qubit` via Shared Bell Pair)** (`SuperdenseCodingTeleportation_M252.lean`, MD5 `d95709d6fd5c9321690961a0273afb70`) — `10.5281/zenodo.25135726`
6. **M253 — ZK Arithmetic Circuit S-Box Upper Bounds (MiMC `x^3` & Poseidon `x^5`)** (`ZKCircuitUpperBounds_M253.lean`, MD5 `22e454f609320586d14e505e22938a96`) — `10.5281/zenodo.25135896`
7. **M254 — Bonami–Beckner Noise Operator & Symmetric `q`-Stability Threshold (`q = 9` vs `q = 10`)** (`BonamiBecknerQStability_M254.lean`, MD5 `434759e348cf64555eaad98dca840bd9`) — `10.5281/zenodo.25137403`
8. **M255 — Bonami–Beckner Noise Operator & Symmetric `q`-Stability Lower Endpoint (`q = 1/2`)** (`BonamiBecknerLowerEndpoint_M255.lean`, MD5 `44f8d30db25a780a45a287dab88575db`) — `10.5281/zenodo.25153734`
9. **M256 — Bonami–Beckner `(2, 4)`-Hypercontractivity & Sharp Threshold `ρ² <= 1/3`** (`BonamiBecknerHypercontractivity_M256.lean`, MD5 `5d0f8fe1aae2d82cd63d26bc33a45a43`) — `10.5281/zenodo.25154116`
10. **M257 — Boolean Influence & Discrete Poincaré Inequality (`Var(f) <= I(f)`)** (`BooleanPoincareInfluence_M257.lean`, MD5 `99207ba12bc119536671772c6deb7cfa`) — `10.5281/zenodo.25154425`

## Quick Verification

Download any `.lean` deposit file and run:

```bash
lean <ModuleName>.lean
```

### Latest Formalized Modules (M258–M265, Lean 4.35.0 `Init`-Only)

| Module | File | Zenodo DOI | MD5 Checksum |
| :--- | :--- | :--- | :--- |
| **M258** | `QuantumNoCloningBellViolation_M258.lean` | [`10.5281/zenodo.25186383`](https://doi.org) | `96576cf94af056b750a6d29f9b9faa94` |
| **M259** | `QuantumPolynomialMethod_M259.lean` | [`10.5281/zenodo.25186643`](https://doi.org) | `fd2d6fa01361bf217882c3d7de99aba6` |
| **M260** | `HuangSensitivityTheorem_M260.lean` | [`10.5281/zenodo.25187070`](https://doi.org) | `47adbe140b7cee6687f43207e67fe69e` |
| **M261** | `QuantumCommunicationComplexity_M261.lean` | [`10.5281/zenodo.25187758`](https://doi.org) | `feaeb2465e4c9cbb63fbc1cc213a5112` |
| **M262** | `ValiantVaziraniIsolation_M262.lean` | [`10.5281/zenodo.25197043`](https://doi.org) | `2cf93bd7296f5bc2095fe2bc506a086d` |
| **M263** | `SparsificationETH_M263.lean` | [`10.5281/zenodo.25197296`](https://doi.org) | `3ca20c4d8edcd16e2f805ee2af5a69a7` |
| **M264** | `BLRLinearityPCP_M264.lean` | [`10.5281/zenodo.25197562`](https://doi.org) | `a98df7bde70c358046cb0f5b97d58f9c` |
| **M265** | `QuantumErrorCorrectionKnillLaflamme_M265.lean` | [`10.5281/zenodo.25197816`](https://doi.org) | `a34950b677f1118e2f94150922c54d73` |

### Latest Formalized Modules (M266-M272, Lean 4.35.0 Init-Only)

| Module | File | Zenodo DOI | MD5 Checksum |
| :--- | :--- | :--- | :--- |
| **M266** | `M266_LexLeaderSymmetryBreaking.lean` | `10.5281/zenodo.25253226` | `90a4d76a20456e76fb3e787aefe632be` |
| **M267** | `M267_YaoMinimaxPrinciple.lean` | `10.5281/zenodo.25253724` | `cad4c271ca8868c24b48011ffb02780b` |
| **M268** | `M268_CookLevinTableauReduction.lean` | `10.5281/zenodo.25254066` | `2dbaaea5d505664e4776a0ef10fc2e39` |
| **M269** | `M269_GreedyDeltaPlusOneColoring.lean` | `10.5281/zenodo.25254366` | `824f6ba5894f097f98d87f587fa6ec4b` |
| **M270** | `M270_MarkovChebyshevConcentration.lean` | `10.5281/zenodo.25254732` | `1a1fda28d87a0de3baf230a3dceb5a3b` |
| **M271** | `M271_CauchySchwarzLagrangeIdentity.lean` | `10.5281/zenodo.25254872` | `0599cd61a4c55ee15bcd2c20ce4c1fa8` |
| **M272** | `M272_CubeAndConquerUNSATSoundness.lean` | `10.5281/zenodo.25255111` | `17c6d7b0a1132d6afe39b7a3eaf8c035` |
