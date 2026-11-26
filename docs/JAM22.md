# JAM22: Polarized antimatter in the proton from global QCD analysis

- **Repository:** [QCDHUB/JAM22](https://github.com/QCDHUB/JAM22) — submodule `releases/JAM22` at `4064bab` (5.2 GB)
- **Authors:** C. Cocuzza, W. Melnitchouk, A. Metz, N. Sato
- **Reference:** Phys. Rev. D 106, L031502 (2022) — [inspire 2029139](https://inspirehep.net/literature/2029139)
- **Data / order:** Simultaneous unpolarized + polarized PDF and FF analysis (see paper for the data set). NLO.
- **Grid range:** x ≥ 1e-6, 1.14 ≤ Q ≤ 316 GeV

## Sets

| Set | Content | Members |
| :-- | :-- | --: |
| `JAM22-PDF_proton_nlo` | proton PDFs | 1057 |
| `JAM22-PPDF_proton_nlo` | proton helicity PDFs | 1057 |
| `JAM22-FF_pion_nlo` | pi+ FFs | 1057 |
| `JAM22-FF_kaon_nlo` | K+ FFs | 1057 |
| `JAM22-FF_hadron_nlo` | h+ FFs | 1057 |
| `JAM22-STF_proton` | F2, FL, F3 by channel + W± (17 codes) | 1057 |
| `JAM22-STF_neutron` | F2, FL, F3 by channel (11 codes) | 1057 |
| `JAM22-STF_deuteron` | nuclear F2, FL, F3 (11 codes) | 1057 |
| `JAM22-STF_helium` | 3He F2, FL, F3 (11 codes) | 1057 |
| `JAM22-STF_tritium` | 3H F2, FL, F3 (11 codes) | 1057 |
| `pos_gluon/JAM22-*_pos_gluon` | PDF, PPDF, FF (pi, K, h) restricted to Δg > 0 replicas | 979 |
| `neg_gluon/JAM22-*_neg_gluon` | same, restricted to Δg < 0 replicas | 78 |

Member 0 is the replica average; see [CONVENTIONS.md](CONVENTIONS.md) for flavour codes.

## Notes

- All sets in the top directory are replica-matched (member k = same fit across PDF/PPDF/FF/STF).
- `pos_gluon/` and `neg_gluon/` hold 978 and 77 replicas (1055 of the 1056 in the main sets); the mapping of their member indices to the main sets is not documented.
- `SetDesc` is identical for every set; rely on the directory name.
