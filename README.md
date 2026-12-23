# Steel Manufacturing Process Simulation (AnyLogic)

A discrete-event, agent-based, and system dynamics simulation model of a steel manufacturing facility built in **AnyLogic**. This project models end-to-end steel production—from scrap input and melting to casting, cold rolling, coil storage, crane maintenance, and slab refurbishing—and optimizes key operational parameters to maximize total production.

> **Note:** This repository contains a portfolio version of a university group project (`PMS_Steel_Mfg_Group09`). Personal identifiers have been removed from shared documentation.

## Preview

* **2D Process Layout:**
  <img width="902" height="567" alt="Screenshot 2026-12-23 at 21 39 07" src="https://github.com/user-attachments/assets/13846de5-e42c-4317-b17c-a7e96bc726bc" />

* **Simulation Run:**
   <img width="758" height="370" alt="Screenshot 2026-12-23 at 21 40 49" src="https://github.com/user-attachments/assets/9fe0e011-afea-4681-a6b4-60f2aebc9697" />

## Project Overview

The simulation is structured around the `Main` agent and covers six core components:

1. **2D Simulation Model**
   - Models the steel production line using key blocks including `ScrapInput1/2`, `EAF_1/2` (Electric Arc Furnaces), `LadleFurnace_1/2`, `RH_Plant`, `CSP_Furnace`, `casting`, `batch`, `PLTCM`, `SL`, `BAF`, `SPM`, `CAL`, and `storageCoils`.
   - Configurable parameters: `inputRate`, `ladlesWeight`, `coilWeight`, `coilsPerLadle`, `cranesNumber`, `probPLTCM`, and `probCR`.

2. **Performance Metrics & Diagrams**
   - Tracks and visualizes total production (via the `totalProduction` function), slab processing time, slab/coil production counts, product-type breakdown bar charts, and crane utilization.

3. **Agent Statecharts & Visual Feedback**
   - Implements stage-based color changes using statecharts for both `Ladle` and `Coil` agents to monitor material flow and processing status in real time.

4. **Optimization Experiment**
   - Maximizes total production by tuning input rate and resource capacity.
   - **Optimal Result:** `totalProduction = 1,036` achieved at `inputRate = 9` and `cranesNumber = 20`.

5. **Crane Breakdowns & Maintenance**
   - Incorporates reliability modeling using `MTTF`, `MTTM`, and `MTTR` parameters.
   - Uses a `Downtime` block, `maintenanceEvent`, and a dedicated crane statechart to capture unplanned failures and scheduled maintenance.

6. **Slab Refurbishing Sub-Model (System Dynamics)**
   - Integrates a System Dynamics sub-model to represent the slab refurbishing loop alongside the discrete-event production line.

## Repository Structure

```text
├── model/
│   └── PMS_Steel_Mfg_Group09.alp  # AnyLogic simulation model
├── docs/
│   ├── PMS_Steel_Mfg_Report.pdf   # Sanitized project report (25 pages)
│   └── images/                    # Screenshots of 2D layout, charts, and statecharts
└── README.md
```

## Key Parameters

| Parameter | Description |
| :--- | :--- |
| `inputRate` | Material input rate into the production line |
| `ladlesWeight` | Weight capacity per ladle |
| `coilWeight` | Target weight per finished coil |
| `coilsPerLadle` | Number of coils produced per ladle |
| `cranesNumber` | Number of overhead cranes available |
| `probPLTCM` | Routing probability to PLTCM |
| `probCR` | Routing probability to cold rolling |
| `MTTF` / `MTTM` / `MTTR` | Mean Time To Failure / Maintenance / Repair for cranes |

## How to Run

1. Open **AnyLogic** (AnyLogic PLE 8.9).
2. Select **File → Open** and choose `model/PMS_Steel_Mfg_Group09.alp`.
3. Run the **Simulation** experiment to observe real-time 2D animation, statecharts, and KPI diagrams.
4. Run the **Optimization** experiment to reproduce the maximum production configuration (`inputRate = 9`, `cranesNumber = 20`).

## Tools & Concepts

* **Simulation Software:** AnyLogic (Discrete-Event Simulation, Agent-Based Statecharts, System Dynamics)
* **Topics:** Manufacturing Systems, Resource Utilization, Reliability & Maintenance Modeling, Parameter Optimization

## Author

* **Youngu Kang** — B.Sc. Industrial Engineering & Management (Minor in Data Science), Constructor University Bremen
