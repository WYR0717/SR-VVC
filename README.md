# SR-VVC · State-Routed Volt/VAR Control

Research companion for inverter-based voltage control on the **322-bus MAPDN distribution feeder**. The experiments measure how often the entire feeder stays within voltage limits, how far violations spread across buses, and how long each dispatch takes.

[Results](#selected-results) · [Summary data](data/) · [Experimental setup](#experimental-setup) · [Encrypted archives](#release-assets) · [Quick start](#quick-start-on-windows)

## Selected results

### How often did every bus stay within limits?

Across 30 stress-enriched validation windows, SR-VVC kept all 322 buses within 0.95–1.05 p.u. on **14,222 of 14,370 dispatches (98.970%)**. Iterative sensitivity LP reached 98.935% and AC optimal power flow (AC OPF) reached 98.838%. The margin over AC OPF was 19 dispatches. AC OPF had a lower overall fraction of violating bus–steps (0.0617% versus 0.1143%) and lower mean line loss (0.1155 versus 0.1341 MW). On the separate ten-window random test, SR-VVC and AC OPF both achieved full compliance on all 4,790 dispatches.

<img src="figures/feeder-compliance.png" width="640" alt="Full-feeder compliance across controllers. Each learning policy is shown under its native and shared execution settings.">

The paired markers show how the same learning policies performed with native and shared execution. Each of the six policy families uses five trained checkpoints. [Validation results by controller](data/validation.csv)

### How long did a dispatch take?

Mean end-to-end latency on one CPU thread was **418.8 ms for SR-VVC**, 439.2 ms for iterative sensitivity LP, and 935.1 ms for AC OPF. The horizontal axis uses 1,407 timed dispatches per controller across three windows after warm-up. The vertical axis uses compliance across all 30 validation windows.

<img src="figures/dispatch-latency.png" width="640" alt="Single-thread dispatch latency against 30-window compliance for SR-VVC, its predecessor, iterative sensitivity LP, and AC OPF.">

Each horizontal segment connects the median (left tick) to the mean (filled marker). [Mean, median, and 95th-percentile latency](data/latency.csv)

### How far did voltage violations spread?

With the overvoltage screen held fixed, switching from peak-first to peak-capped aggregate recovery reduced the total number of violating bus–steps from **10,144 to 5,287 (47.9% fewer)** across the 30 validation windows. It added five fully compliant dispatches. Most of the benefit was therefore in how many buses remained outside the band during a violation. [Paired component results](data/ablation.csv)

<img src="figures/day840-voltage-profile.png" width="640" alt="Post-dispatch voltages at 322 buses ordered by zone for two controllers replayed from the same state on day 840, step 197.">

At step 197 on start day 840, the two controllers received the same feeder state. The peak-first recovery variant left 207 buses below the lower limit and 12 above the upper limit. SR-VVC left **24 below and 18 above**, reducing the total from 219 to 42. The largest upper-limit excursion increased from 0.02652 to 0.03321 p.u. [Matched-state replay counts](data/day840-replay.csv)

## Experimental setup

| Component | Configuration |
| --- | --- |
| Feeder | MAPDN `case322_3min_final` · 322 buses, 22 radial zones, 38 PV inverters |
| Evaluation windows | 30 fixed validation windows and 10 held-out test windows. Each complete window contains 479 measured dispatches at three-minute intervals. |
| Physical comparators | Iterative Volt/VAR droop, iterative voltage-sensitivity linear programming, and AC optimal power flow |
| Frozen learning baselines | COMA, MATD3, MADDPG, and three constrained MAPPO-based variants (FOCOPS-style, IPO-style, MACPO-style). Each has five independently trained checkpoints. |

The **controllable-step ratio (CR)** is the fraction of dispatches in which every bus is within limits. One **violating bus–step** is one bus outside the limits at one dispatch. The runner also records voltage extremes, active line losses, inverter reactive loading, and AC power-flow calls. [Summary files, units, and evaluation panels](data/README.md)

## Release assets

**Pre-publication access.** The source and policy checkpoints are available as [AES-256 encrypted downloads](https://github.com/WYR0717/SR-VVC/releases/tag/encrypted-v1). Readable source code is planned for release after paper acceptance and author confirmation.

| File | Contents | Needed for |
| --- | --- | --- |
| [`SR-VVC-github-source.zip.gpg`](./SR-VVC-github-source.zip.gpg) | Controller, simulator, evaluation scripts, pinned environments, and window manifests | All runs |
| `SR-VVC-policy-checkpoints.zip.gpg` | 30 trained policy checkpoints, completion records, and policy configurations | Frozen learning baselines only |

The MAPDN maintainers distribute the feeder model and PV/load profiles separately. The archive passphrase is shared separately with authorized users.

## Quick start on Windows

The tested environment uses Python 3.10, pandapower 3.3.0, and PyTorch 2.9.0. The commands below use PowerShell, GnuPG, and Conda.

**1. Extract the source.** Run these commands in the directory containing the downloaded archive. GnuPG will prompt for the passphrase.

```powershell
gpg --output SR-VVC-github-source.zip --decrypt SR-VVC-github-source.zip.gpg
Expand-Archive .\SR-VVC-github-source.zip -DestinationPath .
Set-Location .\SR-VVC
conda env create -n srvvc -f .\experiment_code\environment_win.yml
conda activate srvvc
python tools/verify_setup.py
```

**2. Install the feeder data.** Place `model.p`, `pv_active.csv`, `load_active.csv`, and `load_reactive.csv` in `experiment_code/environments/var_voltage_control/data/case322_3min_final/`. The input verifier checks their SHA-256 fingerprints. [MAPDN dataset and download instructions](https://github.com/Future-Power-Networks/MAPDN#downloading-the-dataset)

**3. Replay two dispatches.** From the extracted `SR-VVC` directory, run:

```powershell
python tools/verify_inputs.py data experiment_code
Set-Location .\experiment_code
python -m reproduction.run_c322_sr_vvc --split validation --window 18 --max-steps 2
```

Open `outputs/area/validation/window18_first2.json` from the current directory. Look for `result.metrics.steps` equal to **2**, then inspect `result.rows` for the individual dispatches. Omit `--max-steps 2` for the complete window. To run a physical comparator on the same window, add `--method droop`, `--method lp_reference`, or `--method ac_opf`.

<details>
<summary><strong>Optional: evaluate a frozen learning policy</strong></summary>

Start in the download directory after extracting the source. The weight archive expands directly into `experiment_code/`.

```powershell
gpg --output SR-VVC-policy-checkpoints.zip --decrypt SR-VVC-policy-checkpoints.zip.gpg
Expand-Archive .\SR-VVC-policy-checkpoints.zip -DestinationPath .\SR-VVC\experiment_code
Set-Location .\SR-VVC
conda activate srvvc
python tools/verify_inputs.py checkpoints experiment_code
python learning_baselines/evaluate.py --policy coma --seed 0 --window 18
```

The six policy identifiers and additional options are documented in `learning_baselines/README.md` inside the source archive.

</details>

## Inside the source archive

| Path after extraction | Purpose |
| --- | --- |
| `experiment_code/reproduction/run_c322_sr_vvc.py` | Entry point for SR-VVC, component variants, and physical comparators |
| `experiment_code/environments/var_voltage_control/` | Feeder simulation and nonlinear AC verification |
| `learning_baselines/evaluate.py` | Replay a trained policy on a selected validation window |
| `tools/` | Validate the packaged configuration, external data, and checkpoints |
| `THIRD_PARTY.md` | Upstream software credits and license notices |

The simulation environment builds on [Multi-Agent Reinforcement Learning for Active Voltage Control on Power Distribution Networks (MAPDN)](https://github.com/Future-Power-Networks/MAPDN).
