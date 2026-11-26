# JAM22polJets: How well do we know the gluon polarization in the proton?

- **Repository:** [QCDHUB/JAM22polJets](https://github.com/QCDHUB/jam22polJets) — submodule `releases/jam22polJets` at `c4bafb6` (833 MB)
- **Authors:** Y. Zhou, W. Melnitchouk, N. Sato
- **Reference:** [inspire 2005440](https://inspirehep.net/literature/2005440)
- **Data / order:** Simultaneous unpolarized + helicity analysis including single-jet production from unpolarized and polarized hadron collisions. `SU23` in the set names refers to the SU(3) treatment used for these sets; `pos_g`/`neg_g` split replicas by the sign of the gluon helicity. NLO.
- **Grid range:** x ≥ 1e-6, 1.14 ≤ Q ≤ 316 GeV

## Sets

| Set | Content | Members |
| :-- | :-- | --: |
| `JAM22_pol_SU23_both_g` | helicity PDFs, all solutions | 647 |
| `JAM22_pol_SU23_pos_g` | helicity PDFs, Δg > 0 solutions | 556 |
| `JAM22_pol_SU23_neg_g` | helicity PDFs, Δg < 0 solutions | 91 |
| `JAM22_upol_SU23_both_g` | unpolarized PDFs from the same replicas, all | 647 |
| `JAM22_upol_SU23_pos_g` | unpolarized PDFs, Δg > 0 replicas | 556 |
| `JAM22_upol_SU23_neg_g` | unpolarized PDFs, Δg < 0 replicas | 91 |

Member 0 is the replica average; see [CONVENTIONS.md](CONVENTIONS.md) for flavour codes.

## Notes

- The `pol_*` and `upol_*` sets are replica-matched: member k of each comes from the same fit.
- `Particle: p` (not a PDG code).
