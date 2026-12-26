# Takagi–Sugeno Fuzzy Vehicle Experiments

This repository accompanies the manuscript *Inverse Optimal-Control Distillation for Takagi–Sugeno Fuzzy Vehicle Systems* by Chengyu Huang, Zecheng Yuan, Guici Chen, and Nallappan Gunasekaran. The manuscript studies a single front-steering input, five cost features, and a 20-node Takagi–Sugeno observer-based controller. The archived experiments contain model and CARLA simulations.

- [Download the scheduled stability certificate, audit scripts and 256 Town04 runs (v1.2.0)](https://github.com/jijohklgbu/ts-fuzzy-vehicle-reproduction/releases/tag/v1.2.0)
- [Download inverse MPC recovery code, fitted weights and the 27-run Town06 extension (v1.1.0)](https://github.com/jijohklgbu/ts-fuzzy-vehicle-reproduction/releases/tag/v1.1.0)
- [Download the original source and experiment-data archives (v1.0.0)](../../releases/tag/v1.0.0)
- [Download the compact headline evidence](headline-evidence.zip)

## Experiment archives

| Study | Recorded scope | Location |
| --- | --- | --- |
| Town04 curves | 96 runs across eight starts, two wheel settings and six controller variants | `town04-runs-1.zip` and `town04-runs-2.zip` (v1.2.0) |
| Town04 lateral force and command faults | 96 force runs and 64 steering faults, including state-limit violations | Both parts of `town04-pulses` and `town04-biases` (v1.2.0) |
| Nominal stability, identification bounds and archived comparisons | Three gain banks, 15 error-bound checks and the route-level analysis | `revision-source-and-tables.zip` (v1.2.0) |
| Nominal-plan identification and solver-trial audit | Five expert profiles | `inverse-mpc-source-and-fit.zip` (v1.1.0) |
| Recovered-cost Town06 extension | 27 runs, 166,861 whole-run records and 10,800 fixed-window samples | `town06-27-logs.zip` (v1.1.0) |
| Objective-consistent inverse-cost fit | 240 contexts and 3,360 candidates | Compact headline evidence |
| Multi-node model comparison | 6,480 runs and 2,332,800 control samples | Model raw archives, parts 1–3 |
| Matched Town06 development comparison | 45 cells, 282,193 whole-run records, and 18,000 fixed-score records | Town06 raw archives, parts 1–3 |
| Prior demonstrations, controller calibration, integration, and CARLA studies | Supporting experiments reported in the simulation section | Supporting data archives |

For v1.2.0, check the seven ZIP files against `REVISION-SHA256SUMS.txt` and extract them into one directory. Run the checks in the enclosed README. The 124,160 logged cycles can be analysed without CARLA. Running new simulations also requires the v1.1.0 runtime. The command-fault tests showed shorter violations and larger tracking errors with the filter. The stability certificate concerns the nominal model and its sampled comparison system.

For v1.1.0, extract both named ZIP files into the same fresh directory and follow the enclosed README. The automatic GitHub source snapshots omit these assets.

For v1.0.0, extract the source archive and the selected data archives into a fresh directory. The data archives preserve repository-relative paths. Extract every part for a complete multi-part study. Use the source archive's setup instructions and the study manifests to identify the inputs, scripts, and expected outputs. CARLA runtime steps require the matching simulator and map assets. The archived outputs and saved-data checks can be inspected independently of a new simulation run.

Each release includes SHA-256 checksums for the packaged files. Numerical records retain their archived values and unsuccessful outcomes. Portable metadata identifies any changes to local filesystem references. No software or data license has been specified.
