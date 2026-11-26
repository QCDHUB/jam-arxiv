# JAMpol25: JAMpol25 analysis (polarized, with JLab 12 GeV data)

- **Repository:** [QCDHUB/JAMpol25](https://github.com/QCDHUB/JAMpol25) — submodule `releases/JAMpol25` at `2415ce7` (1.5 GB)
- **Authors:** JAM Collaboration (not itemised in the `.info` files)
- **Reference:** not recorded in the repository
- **Data / order:** The sets in `jlab12/data/` were produced from the repository's `jlab12` fit directory. NLO.
- **Grid range:** x ≥ 1e-6, 1.14 ≤ Q ≤ 316 GeV

## Sets

| Set | Content | Members |
| :-- | :-- | --: |
| `jlab12/data/JAM25-PDF_proton_nlo` | proton PDFs | 200 files / NumMembers 199 |
| `jlab12/data/JAM25-PPDF_proton_nlo` | proton helicity PDFs | 200 / 199 |
| `jlab12/data/JAM25-STF_proton` | F2, FL, F3 by channel + W± | 199 |
| `jlab12/data/JAM25-STF_neutron` | F2, FL, F3 by channel | 199 |
| `jlab12/data/JAM25-STF_helium` | 3He F2, FL, F3 by channel | 199 |
| `jlab12/data/JAM25-PSTF_proton` | proton polarized STFs, codes 908, 909 (g1, g2 — check `SetDesc` in the repo before use) | 199 |
| `jlab12/data/JAM25-PSTF_neutron` | neutron polarized STFs, codes 908, 909 | 199 |

Member 0 is the replica average; see [CONVENTIONS.md](CONVENTIONS.md) for flavour codes.

## Notes

- Each set is also stored as a `.zip` next to the directory.
- The repository also contains the full analysis tree (`inputs/`, `drivers/`, `final01/`, …), not only tables.
