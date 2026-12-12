# Dataset — NASA C-MAPSS, FD001

The notebook downloads the files automatically; they are not stored here.

| File | Content |
|---|---|
| `train_FD001.txt` | 100 engines, full life until failure (20,631 rows) |
| `test_FD001.txt` | 100 engines, life stopped before failure (13,096 rows) |
| `RUL_FD001.txt` | True remaining life of each test engine at its last cycle |

**Columns (26):** engine number, cycle, 3 operating settings, 21 sensors (s1–s21: temperatures, pressures, fan and core speeds, fuel flow…).

**Source:** NASA Prognostics Data Repository — Turbofan Engine Degradation Simulation (C-MAPSS). Saxena et al., PHM 2008.
