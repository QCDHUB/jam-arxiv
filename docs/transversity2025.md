# transversity2025: JAM transversity PDFs as of Feb. 2025 (leading order)

- **Repository:** [QCDHUB/transversity2025](https://github.com/QCDHUB/transversity2025) — submodule `releases/transversity2025` at `e852c93` (734 MB)
- **Authors:** not recorded in the repository
- **Reference:** not recorded in the repository (JAM3D* and JAMDiFF analyses)
- **Data / order:** LO; with and without lattice-QCD constraints.
- **Grid range:** x ≥ 1e-6, 1.14 ≤ Q ≤ 316 GeV

## Sets

| Set | Content | Members |
| :-- | :-- | --: |
| `JAM23-transversity_proton_lo` | JAM3D* transversity with LQCD; flavours u, d, s and antiquarks | 263 files / NumMembers 262 |
| `JAM23-transversity_proton_lo_nolat` | JAM3D* without LQCD | 370 / 369 |
| `JAMDiFF23-transversity_lo` | JAMDiFF transversity with LQCD; PDG flavours | 970 / 969 |
| `JAMDiFF23-transversity_lo_nolat` | JAMDiFF without LQCD | 976 / 975 |

Member 0 is the replica average; see [CONVENTIONS.md](CONVENTIONS.md) for flavour codes.

## Notes

- `NumMembers` is one less than the number of member files, so LHAPDF ignores the last replica.
- `SetDesc`, `Authors` and `Reference` are `...`.
- README says the `_nolat` JAMDiFF set is "with LQCD included" — almost certainly a typo for "without".
