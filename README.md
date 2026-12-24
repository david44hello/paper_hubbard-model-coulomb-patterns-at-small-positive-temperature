# Weak Coulomb Repulsion Turns the Phase Separation of the Strongly Repulsive Hubbard Model into Patterns That Survive at Small Positive Temperature

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-24)  
**Permanent record:** https://mathpreprints.org/BXBWR.GTRCV  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25605802  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25605801

## Abstract

We consider the Hubbard model on the square and on the simple cubic lattice, that is, in dimension d = 2 and d = 3, with a large fixed repulsion U, close to half filling. At zero and at small positive temperature it separates into a phase with few holes and a phase that is rich in holes, as was proved in companion papers. We add a weak Coulomb repulsion g/|x-y| between the electrons, with a uniform neutralizing background. It does not allow this separation on large scales. Emery and Kivelson called this a frustrated phase separation. Here we prove what it does in thermal equilibrium. There is a number c > 0, which depends on the accuracy that is wanted, but not on U and g, such that at every temperature 0 < T ≤ cJ, where J = 4/U is the exchange energy, and for small g the two phases form a pattern on the scale g^(-1/d). The Coulomb repulsion raises the free energy per site by g^(1/d) f_d(θ), up to a factor that depends only on U and is the same as at zero temperature, and up to a relative error that is small if U is large and T/J is small. Here θ is the part of the volume that the phase rich in holes fills, and f_d(θ) is the lowest energy of a classical problem with the area of the interface and the Coulomb energy of the charges. In the equilibrium state the pattern of the holes has locally nearly the smallest classical energy. If one of the two phases fills only a small part of the volume, it forms nearly round droplets or bubbles of nearly one size. So the pattern survives at temperatures that are much larger than its energy per site. The reason is that each droplet is large. The proof combines the restricted free energies of the two phases without the Coulomb repulsion with estimates near the interfaces at temperature zero. For every prescribed accuracy U has to be large and T/J small, both depending only on the accuracy, on the size of the windows in which the pattern is seen, and on how close θ is to 0 or 1, and then g has to be small. We also show that without the Coulomb repulsion the phase separation persists up to a temperature that is a fixed part of J.

## Contents

- `paper/hubbard_model_coulomb_patterns_small_positive_temperature_v1.pdf`: the paper (v1, 21 pages).
- `paper/hubbard_model_coulomb_patterns_small_positive_temperature_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-24 16:00:24 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981456** (`2026-12-24 17:52:55 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
