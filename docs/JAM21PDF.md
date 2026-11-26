# JAM21PDF: Unpolarized proton PDFs with SeaQuest and MARATHON data

- **Repository:** [QCDHUB/JAM21PDF](https://github.com/QCDHUB/JAM21PDF) — submodule `releases/JAM21PDF` at `c037f92` (1.3 GB)
- **Authors:** C. Cocuzza, W. Melnitchouk, A. Metz, N. Sato (the `old/` sets also list J. Ethier)
- **Reference:** The jam-arxiv index links [inspire 1915661](https://inspirehep.net/literature/1915661) (SeaQuest/STAR sea asymmetry, PRD 104, 074031). The repository README abstract is the MARATHON isovector-EMC paper ([inspire 1858194](https://inspirehep.net/literature/1858194), PRL 127, 242001), and its "Reference" line cites arXiv:2101.04664, which is the JAM20SIDIS paper. **Confirm the intended reference.**
- **Data / order:** Unpolarized global analysis incl. SeaQuest and MARATHON. NLO.
- **Grid range:** x ≥ 1e-6, 1.14 ≤ Q ≤ 316 GeV

## Sets

| Set | Content | Members |
| :-- | :-- | --: |
| `JAM21PDF_proton_nlo` | proton PDFs (current release) | 1007 |
| `old/JAM21PDF-PDF_proton_nlo` | earlier proton PDFs | 1150 |
| `old/JAM21PDF-STF_proton` | proton STFs: F2, FL, F3 (908–910), W± (930–942) | 1150 |
| `old/JAM21PDF-STF_neutron` | neutron STFs (908–910) | 1150 |
| `old/JAM21PDF-STF_deuteron` | deuteron STFs (908–910) | 1150 |
| `old/JAM21PDF-HT_proton` | proton higher-twist contribution to F2 (908) | 1150 |
| `old/JAM21PDF-HT_neutron` | neutron higher-twist contribution to F2 (908) | 1150 |
| `old/JAM21PDF-offshell` | off-shell correction to F2 (908) | 1150 |

Member 0 is the replica average; see [CONVENTIONS.md](CONVENTIONS.md) for flavour codes.

## Notes

- `old/` is a different (earlier) replica ensemble from `JAM21PDF_proton_nlo`; do not mix them.
- `old/…STF_neutron` and `…STF_deuteron` carry `Particle: 2212`.
