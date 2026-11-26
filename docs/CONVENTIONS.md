# Conventions shared by the JAM LHAPDF sets

## Members

All sets use `ErrorType: replicas`. Member 0 is the average of the replicas;
members 1..N are the Monte Carlo replicas. Compute central values and
uncertainties from members 1..N.

LHAPDF reads members `0 .. NumMembers-1`. In a few releases `NumMembers` is
one less than the number of member files on disk, so LHAPDF silently ignores
the last replica (see the table below).

## Flavour codes

Parton sets use the PDG codes `-5..5` and `21`. The older sets (JAM15,
JAM16) store charge-conjugation-even combinations instead:

| Code | Meaning |
| --: | :-- |
| 901–905 | q+ = q + qbar for q = d, u, s, c, b (JAM15, JAM16) |
| 21 | gluon |

Unpolarized structure-function sets (STF) store the structure functions
themselves (not divided by x), including target-mass corrections, higher
twist and, for nuclei, nuclear smearing as used in the fit:

| Code | Quantity | Exchange |
| --: | :-- | :-- |
| 908, 909, 910 | F2, FL, F3 | full neutral current (γ + γZ + Z) |
| 900, 901 | F2, FL | γ only |
| 902, 903, 904 | F2, FL, F3 | γZ interference |
| 905, 906, 907 | F2, FL, F3 | Z only |
| 930, 931, 932 | W2, WL, W3 | W− charged current (proton only) |
| 940, 941, 942 | W2, WL, W3 | W+ charged current (proton only) |

Polarized structure functions: JAM15 uses 950/951 for g1/g2 and 967–971 for
their leading-twist, twist-3 and twist-4 pieces (see `SetDesc`); JAMpol25
`PSTF` sets use 908/909 (see [JAMpol25.md](JAMpol25.md)).

## Particle codes

2212 proton, 2112 neutron, 1000010020 deuteron, 1000020030 helium-3,
1000010030 tritium, 211 pi+, 321 K+.

## Known metadata issues (left as released)

| Release | Issue |
| :-- | :-- |
| JAMpol25 | `JAM25-PDF_proton_nlo`, `JAM25-PPDF_proton_nlo`: 200 member files but `NumMembers: 199`. |
| transversity2025 | every set has one more member file than `NumMembers`; `SetDesc`/`Authors`/`Reference` are `...`; a stray `.ipynb_checkpoints/` holds a copy of an `.info` file. |
| treyand23 | `.info` keeps template placeholders (`<description>`, `<authors>`, `<particle>`). |
| JAM21PDF | `old/JAM21PDF-STF_neutron` and `-STF_deuteron` carry `Particle: 2212`; README cites arXiv:2101.04664 (the JAM20SIDIS paper). |
| JAM15 | g1/g2 neutron set carries `Particle: 2212`. |
| JAM16 | README lists the kaon set as `JAM15_FF_kaon_nlo`; the directory is `JAM16_FF_kaon_nlo`. |
