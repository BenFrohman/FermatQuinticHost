# V(F5)

[![Lean certificate](https://github.com/BenFrohman/FermatQuinticHost/actions/workflows/certify.yml/badge.svg?branch=main)](https://github.com/BenFrohman/FermatQuinticHost/actions/workflows/certify.yml)
[![Lean 4](https://github.com/BenFrohman/FermatQuinticHost/actions/workflows/lean.yml/badge.svg?branch=main)](https://github.com/BenFrohman/FermatQuinticHost/actions/workflows/lean.yml)


[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23942892.svg)](https://doi.org/10.5281/zenodo.23942892) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Current official CI kernel certificate

[certificates/kernel-certificate-run47090228873-79fe0535/](certificates/kernel-certificate-run47090228873-79fe0535/) holds the unmodified CI artifact from [run 47090228873](https://github.com/BenFrohman/FermatQuinticHost/actions/runs/47090228873) on commit `79fe0535` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.22.0`
- `Build completed successfully.`
- `RESULT: 0 hits`
- `AUDIT PASS: 19 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 41794839040, run 43954444749) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `c885bce`, `leanprover/lean4:v4.22.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **19 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 1 of 1 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/FermatQuinticHost/actions/runs/43938003511)).

Copyright (c) 2026 Benjamin Stanley Frohman (`@BenFrohman`). Apache-2.0.

The real host is the Fermat quintic fourfold

```text
F5 = x0^5 + x1^5 + x2^5 + x3^5 + x4^5 + x5^5
V(F5) subset P^5
```

Certificate: [`Hodge/VF5.lean`](Hodge/VF5.lean) and [`CERTIFICATE.md`](CERTIFICATE.md).
`Hodge/NewHost.lean` is a placeholder filename, not the host name.

`hostLabel` is a string. `T_F` is not used. `Z` on the sextic is uncomputed.
Primitive `H^{3,1}` container dimension is 120, not 0.

Toolchain: Lean `v4.22.0`, Init only.

---
## Archival DOI & Cryptographic Provenance

- **Dedicated 1-to-1 Zenodo DOI:** [10.5281/zenodo.23942892](https://doi.org/10.5281/zenodo.23942892)
- **Author:** Benjamin Stanley Frohman (ORCID: [0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))
- **License:** Apache License, Version 2.0 (`Copyright (c) 2026 Benjamin Stanley Frohman`)
- **Earliest Commit Provenance:** `799c9815446e3e64d7f21701d0efdfdbed697ae5` (2026-10-03 04:45:56 PM CDT (UTC-5))
- **SealGuard SHA-256 Merkle Root:** `82742eda09c97d563550c5b39a04d977180ed06f4db48975f2b045d57974bb52` (`PROVENANCE_MERKLE_ROOT.json`)
- **Titan Audit Certificate:** `audit/TITAN_AUDIT_CERTIFICATE.json` (Ed25519 key `b428fb72676f1c52`)
- **Scope & Scientific Boundary:** Explicitly certified as a host definition and arithmetic invariant module (`Hodge/VF5.lean`) with Z uncomputed; not a proof or disproof of the Clay Hodge Conjecture.

## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23652989.svg)](https://doi.org/10.5281/zenodo.23652989) FermatQuinticHost: Init-Only Lean 4.22 Host Certificate for the Fermat Quintic Fourfold V(F_5) in P^5 — all versions: [10.5281/zenodo.23652989](https://doi.org/10.5281/zenodo.23652989); latest version: [10.5281/zenodo.23942892](https://doi.org/10.5281/zenodo.23942892)
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867531.svg)](https://doi.org/10.5281/zenodo.23867531) FermatQuinticHost: Init-Only Lean 4.22 Host Certificate for the Fermat Quintic Fourfold V(F_5) in P^5 — all versions: [10.5281/zenodo.23867531](https://doi.org/10.5281/zenodo.23867531); latest version: [10.5281/zenodo.23867532](https://doi.org/10.5281/zenodo.23867532)

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). Zenodo DOI: [10.5281/zenodo.23942892](https://doi.org/10.5281/zenodo.23942892).

## License and attribution

This work is licensed under the Apache License 2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Any use, reproduction, or redistribution, in whole or in part, must retain the NOTICE file and credit Benjamin Stanley Frohman as the author. If you use this work in a publication, please cite it (see [CITATION.cff](CITATION.cff) / the Zenodo DOI).

## Zenodo records: current versions

Zenodo records cited above or linking to this repository, with their concept DOI and the current version on Zenodo. Version DOIs cited elsewhere in this README for a specific earlier version are left as they were.

- A Lean 4 Host Certificate for the Fermat Quintic Fourfold: Smoothness via the Jacobian Criterion and Euler Identity: concept DOI (all versions) [10.5281/zenodo.24190680](https://doi.org/10.5281/zenodo.24190680); current version (2026-11-13) [10.5281/zenodo.24190681](https://doi.org/10.5281/zenodo.24190681).
