# Summary data

These CSVs accompany the figures and comparisons on the [project homepage](../README.md#selected-results). The voltage band is 0.95–1.05 p.u. throughout.

| File | Comparison | How to read it |
| --- | --- | --- |
| [validation.csv](validation.csv) | Eleven controllers or policy families on 30 stress-enriched windows | A deterministic controller contributes 14,370 dispatches. Each learning family contributes 71,850 across five checkpoints on the same windows. The policy rows report shared execution, with a separate native-execution CR column. That column is empty for deterministic controllers. |
| [latency.csv](latency.csv) | Four AC-verified controllers on the same three timing windows | End-to-end single-thread CPU time in milliseconds per dispatch. The first ten dispatches of each window were excluded, leaving 1,407 measurements per controller. The latency figure pairs mean time from these runs with CR from the 30-window panel. |
| [ablation.csv](ablation.csv) | Three variants on the full validation panel and its 26-window subset | The 26 windows exclude the four start days used during controller design. The subset is part of the 30-window panel, so the two sets of counts overlap. |
| [day840-replay.csv](day840-replay.csv) | Two actions evaluated from the same feeder state on start day 840, step 197 | Bus counts and maximum excursions are measured after dispatch. The excursions are positive distances below 0.95 or above 1.05 p.u. The peak-first LP in this replay is a recovery variant of the controller. The validation comparison also includes a separate iterative sensitivity LP benchmark. |

`cr_pct` is the percentage of dispatches with all 322 buses in band. `violating_bus_steps_pct` is the percentage of all bus–dispatch pairs outside the band. `pf_calls_per_dispatch` counts nonlinear AC power-flow calls. AC OPF also performs one optimization solve per dispatch. Mean active line loss is in MW.
