# jam-arxiv: JAM LHAPDF tables

Central index of the LHAPDF grids released by the JAM Collaboration. Each
published analysis keeps its tables in its own QCDHUB repository; this
repository collects them as git submodules under `releases/` and documents
what each one contains in `docs/`.

| Analysis | Content | Paper | Repo | Summary |
| :-- | :-- | :-- | :-- | :-- |
| JAM15 | helicity PDFs, twist-3, g1/g2 (p, n) | [PRD 93, 074005 (2016)][15.paper] | [JAM15][15.repo] | [docs/JAM15.md](docs/JAM15.md) |
| JAM16 | pi+, K+ FFs from SIA | [PRD 94, 114004 (2016)][16.paper] | [JAM16][16.repo] | [docs/JAM16.md](docs/JAM16.md) |
| JAM17 | helicity PDFs + pi+, K+ FFs | [PRL 119, 132001 (2017)][17.paper] | [JAM17][17.repo] | [docs/JAM17.md](docs/JAM17.md) |
| JAM20SIDIS | proton PDFs + pi+, K+, h+ FFs | [arXiv:2101.04664][20SIDIS.paper] | [JAM20SIDIS][20SIDIS.repo] | [docs/JAM20SIDIS.md](docs/JAM20SIDIS.md) |
| JAM21PDF | proton PDFs (SeaQuest, MARATHON), STFs, HT, off-shell | [inspire 1915661][21PDF.paper] | [JAM21PDF][21PDF.repo] | [docs/JAM21PDF.md](docs/JAM21PDF.md) |
| JAM22polJets | unpolarized + helicity PDFs with jets | [inspire 2005440][22polJets.paper] | [jam22polJets][22polJets.repo] | [docs/JAM22polJets.md](docs/JAM22polJets.md) |
| JAM22 | PDFs, helicity PDFs, pi/K/h FFs, STFs (p, n, d, 3He, 3H) | [inspire 2029139][22.paper] | [JAM22][22.repo] | [docs/JAM22.md](docs/JAM22.md) |
| treyand23 | one PDF-like set, metadata not filled in | — | [treyand23][trey.repo] | [docs/treyand23.md](docs/treyand23.md) |
| transversity2025 | LO transversity (JAM3D*, JAMDiFF; with/without LQCD) | — | [transversity2025][tr.repo] | [docs/transversity2025.md](docs/transversity2025.md) |
| JAMpol25 | PDFs, helicity PDFs, STFs, polarized STFs | — | [JAMpol25][pol25.repo] | [docs/JAMpol25.md](docs/JAMpol25.md) |

Common conventions (member numbering, flavour codes for structure functions,
known metadata issues) are in [docs/CONVENTIONS.md](docs/CONVENTIONS.md).

## Getting the tables

```bash
git clone https://github.com/QCDHUB/jam-arxiv.git
cd jam-arxiv
git submodule update --init --depth 1                 # all releases (~12 GB)
git submodule update --init --depth 1 releases/JAM22  # or a single one
```

On the JLab farm a full checkout is at `/work/JAM/share/jam-arxiv`. Its
`provisional/` directory may also hold unpublished JAM sets for internal use;
they are git-ignored and documented in place.

## Using a set

Point LHAPDF at the directory that contains the set directory:

```bash
export LHAPDF_DATA_PATH=/work/JAM/share/jam-arxiv/releases/JAM22:$LHAPDF_DATA_PATH
```

The release directories do not ship a global `lhapdf.conf`; keep your LHAPDF
installation's `share/LHAPDF` on `LHAPDF_DATA_PATH` as well (otherwise LHAPDF
stops with "Metadata for key: Interpolator not found").

```python
import lhapdf
pdfs = lhapdf.mkPDFs("JAM22-PDF_proton_nlo")   # member 0 = mean, 1..N = replicas
xu = pdfs[1].xfxQ2(2, 0.3, 10.0)
```

Uncertainties are Monte Carlo replica spreads: use members 1..N (not member 0)
for means, standard deviations and confidence intervals.

[15.paper]: https://inspirehep.net/literature/1418180
[16.paper]: https://inspirehep.net/literature/1485196
[17.paper]: https://inspirehep.net/literature/1599958
[20SIDIS.paper]: https://inspirehep.net/literature/1840421
[21PDF.paper]: https://inspirehep.net/literature/1915661
[22polJets.paper]: https://inspirehep.net/literature/2005440
[22.paper]: https://inspirehep.net/literature/2029139
[15.repo]: https://github.com/QCDHUB/JAM15
[16.repo]: https://github.com/QCDHUB/JAM16
[17.repo]: https://github.com/QCDHUB/JAM17
[20SIDIS.repo]: https://github.com/QCDHUB/JAM20SIDIS
[21PDF.repo]: https://github.com/QCDHUB/JAM21PDF
[22polJets.repo]: https://github.com/QCDHUB/jam22polJets
[22.repo]: https://github.com/QCDHUB/JAM22
[trey.repo]: https://github.com/QCDHUB/treyand23
[tr.repo]: https://github.com/QCDHUB/transversity2025
[pol25.repo]: https://github.com/QCDHUB/JAMpol25
