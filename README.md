# SR-VVC · State-Routed Volt/VAR Control

Research companion for inverter-based voltage control on the **322-bus MAPDN distribution feeder**.

**中文简介**　本仓库提供 322 节点配电网电压控制实验的运行环境、代码包和复现说明。

[Experiments](#experimental-setup) · [Archives](#release-assets) · [Quick start](#quick-start-on-windows)

## Experimental setup

| Component | Configuration |
| --- | --- |
| Feeder | MAPDN `case322_3min_final` · 322 buses, 22 radial zones, 38 PV inverters |
| Evaluation windows | 30 fixed validation windows and 10 held-out test windows. Each complete window contains 479 measured dispatches at three-minute intervals. |
| Physical comparators | Iterative Volt/VAR droop, iterative voltage-sensitivity linear programming, and AC optimal power flow |
| Frozen learning baselines | COMA, MATD3, MADDPG, and three constrained MAPPO-based variants (FOCOPS-style, IPO-style, MACPO-style). Each has five independently trained checkpoints. |

Two metrics capture different aspects of voltage regulation. The **controllable-step ratio** counts a dispatch as compliant only when every bus is within limits. **Violating bus–steps** count each bus outside the band at each dispatch. A controller can therefore reduce the number of affected buses even when a dispatch still misses full-feeder compliance. The runner also records voltage extremes, active line losses, inverter reactive loading, and AC power-flow calls.

## Release assets

**Pre-publication access.** The source and policy checkpoints are available as [AES-256 encrypted downloads](https://github.com/WYR0717/SR-VVC/releases/tag/encrypted-v1). Readable source code is planned for release after paper acceptance and author confirmation.

| File | Contents | Needed for |
| --- | --- | --- |
| `SR-VVC-github-source.zip.gpg` | Controller, simulator, evaluation scripts, pinned environments, and window manifests | All runs |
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
