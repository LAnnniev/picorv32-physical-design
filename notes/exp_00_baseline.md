# Exp 00: Baseline (from reports/metrics.csv, RUN_2026.05.23_18.46.17)

- **Environment Status**: Current Codespace has no OpenLane / PDK preinstalled; actual flow execution to be run in an OpenLane + `sky130A` environment.
- **Config (`config.json` vs `metrics.csv`)**: `CLOCK_PERIOD` in `config.json` is `4.5` (`DIE_AREA: "0 0 900 900"`, `FP_CORE_UTIL: 35`, `PL_TARGET_DENSITY: 0.35`, `SYNTH_STRATEGY: "AREA 0"`); `metrics.csv` baseline (`RUN_2026.05.23_18.46.17`) recorded `CLOCK_PERIOD: 15.0` (suggested `15.0` / `66.67 MHz`), `critical_path_ns: 4.79`.
- **Timing (WNS / TNS)**: `wns = 0.0`, `spef_wns = 0.0`, `tns = 0.0`, `spef_tns = 0.0`, `critical_path_ns = 4.79`.
- **Area & Cells**: `DIEAREA_mm^2 = 0.81`, `CoreArea_um^2 = 778376.5248`, `FP_CORE_UTIL = 35`, `PL_TARGET_DENSITY = 0.35`, `synth_cell_count = 9406`, `TotalCells = 84688` (including `DecapCells = 49563`, `FillCells = 12626`, `NonPhysCells = 11197`, `WelltapCells = 11016`, `DiodeCells = 286`).
- **Congestion / Routing / Power**: `wire_length = 687596`, `vias = 82904`, `HPWL = 522030174.0`, `level = 23`, `power_typical_internal_uW = 0.014`, `power_typical_switching_uW = 0.013`, `power_typical_leakage_uW = 1.02e-07`, total runtime `1h18m42s` (routed `27m6s`).
- **Physical Verification**: `tritonRoute_violations = 0`, `Short_violations = 0`, `MetSpc_violations = 0`, `Magic_violations = 0`, `lvs_total_errors = 0`, `pin_antenna_violations = 75`, `net_antenna_violations = 67`.
