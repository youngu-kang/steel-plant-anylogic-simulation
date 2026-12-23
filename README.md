# steel-plant-anylogic-simulation

Hybrid simulation model built in **AnyLogic** to analyze production flows, crane reliability, and equipment bottlenecks in a steel manufacturing plant.

Developed for the *Process Modeling & Simulation* coursework at Constructor University Bremen (Fall 2026).

## What was implemented
- **Extended plant production logic:** Added operational flow logic on top of a baseline steel manufacturing plant model to track bottlenecks and throughput.
- **Agent-based modeling:** Built statecharts to represent operational states and transitions for ladles and steel coils.
- **System Dynamics submodel:** Modeled both manual and automated slab refurbishing processes.
- **Equipment reliability:** Implemented overhead crane breakdown and preventive maintenance mechanisms using downtime blocks and exponential failure distributions.
- **Visualization:** Added real-time charts/dashboards to monitor throughput, equipment utilization, and operational constraints.

## Tools & Methods
- **Software:** AnyLogic (PLE)
- **Paradigms:** Agent-Based Modeling (ABM), Discrete-Event Simulation (DES), System Dynamics (SD)
- **Focus Areas:** Bottleneck analysis, downtime/maintenance modeling, utilization tracking

## Files
*(Update this list based on what you upload)*
- `screenshots/` - Model layout, statecharts, SD submodel, and simulation result charts
- `*.alp` - AnyLogic model file (optional)

## How to view
Since `.alp` files cannot be previewed directly on GitHub, check the `screenshots/` folder for the plant layout, agent statecharts, System Dynamics diagram, and utilization graphs. To run the simulation, open the `.alp` file in AnyLogic.
