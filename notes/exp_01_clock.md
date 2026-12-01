# Exp 01: Single-Variable Clock Period Experiment

- **Variable Changed**: `CLOCK_PERIOD` (`4.5` -> `5.0` in `config.json`)
- **Unchanged Parameters**: `DIE_AREA: "0 0 900 900"`, `FP_CORE_UTIL: 35`, `PL_TARGET_DENSITY: 0.35`, `SYNTH_STRATEGY: "AREA 0"`
- **Backend Hypothesis & Analysis**:
  - Baseline `metrics.csv` shows `critical_path_ns = 4.79` ns under a `15.0` ns clock (`wns = 0.0` ns).
  - Tightening clock period from `15.0` ns to `5.0` ns (`200 MHz`) leaves only `0.21` ns margin on the `4.79` ns critical path, pushing synthesis/STA/CTS to select higher-drive cells, restructure logic, or size buffers—typically trading higher cell area/power and tighter hold/transition margins for setup closure.
  - Conversely, `4.5` ns (`222 MHz`) is below the `4.79` ns critical path without further logic/path optimization, explaining setup violation risk.
- **Actual Flow Run (Pending OpenLane + sky130A Env)**:
  - WNS / TNS:
  - Total Cells / Wire Length / DRC / LVS:
