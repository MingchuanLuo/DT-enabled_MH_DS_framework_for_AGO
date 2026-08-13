# DT-enabled_MH_DS_framework_for_AGO

# A Digital Twin-Enabled Multi-Horizon Decision Support Framework for Priority-Aware Airport Ground Operations

This repository contains the agent-based digital twin (DT) model accompanying the paper:

> **Mingchuan Luo, Hartmut Fricke.** *"A Digital Twin-Enabled Multi-Horizon Decision Support Framework for Priority-Aware Airport Ground Operations: From Predictive Assessment to Prescriptive Delay Mitigation."*
> Institute of Logistics and Aviation, Technische Universität Dresden.

The model is a high-fidelity digital twin of airport ground operations at **Pier H, Amsterdam Schiphol Airport**, implemented on the **AnyLogic** simulation platform.

## Data availability note

The operational data used to calibrate and validate the model were derived from Amsterdam Schiphol Airport and, due to the data provider's restrictions, **are not included** in this repository. For this reason, **no validation data are provided here**. To allow the experiments to be reproduced, we provide only the **flight schedule of the single (hectic) operational day** used in the paper (37 aircraft turnarounds), which forms the common basis for all experiments in Section 5 of the paper.

---

## 1. Getting Started

1. The model can be opened and run with the free **AnyLogic Personal Learning Edition (PLE)**.
2. Open the project (`.alp`) file in AnyLogic and run it. In the graphical editor, each component of the model is represented as a **block**.
3. The main process logic resides in the **`Main`** agent, which hosts the source, the process blocks (Queue, Seize, MoveTo, etc.), the agents, and the control logic.
4. **All agents of the model are contained within this `.alp` file.** Each agent (aircraft agent, ground manager agent, GSE agent, and task agent) can be opened by clicking on it, where its **statechart** (states and transitions) and its associated **parameters and variables** can be inspected.
5. When the model runs, the **Model Overview** offers several views for observing the simulation:
   - **2D** and **3D** — the running airport environment, showing aircraft and GSE agents being animated on the stands and along the movement paths;
   - **Logic** — the control logic (process blocks, queues, seizes, and the ground handling workflow);
   - **Charts** — the KPI analysis (departure delay, turnaround time, punctuality rate, etc.).
6. The specific results of each simulation experiment are recorded in **`results.xlsx`** for convenient inspection and follow-up analysis.

---

## 2. Common Configuration (before running any experiment)

Several global settings determine which experiment is being reproduced.

### 2.1 Flight schedule (Source block)

In `Main`, the **`Source`** block generates the aircraft. The flight schedule is **loaded from the model database**, from which the aircraft agents are created. Switch the arrival-time input of the Source block according to the experiment:

| Source input | Experiments |
|---|---|
| **SIBT** (scheduled in-block time) | (1) Strategic GSE fleet-size optimization, (2) Tactical schedule assessment, (6) Feedback re-optimization |
| **AIBT** (actual in-block time) | (3) Operational service-rule comparison, (4) Monte Carlo statistical assessment, (5) Breakpoint simulation |

> **Important:** When switching between SIBT and AIBT in the Source block, the corresponding parameters of the **`aircraftAgent`** must be updated accordingly, so that each aircraft is activated at the correct time.

### 2.2 Adjustable settings

The following can be changed either in the **simulation experiment settings** or directly in the **control logic module**:

- **GSE fleet size** — number of fueling dispensers, catering trucks, watering trucks, and loaders.
- **`on SOBT` flag** —
  - `false`: an aircraft is released as soon as its turnaround finishes → used to **record the number of aircraft in each delay interval** (punctuality statistics / time margin).
  - `true`: an aircraft waits until SOBT before release → used to **record the mean delay**.
- **GSE speed** — default **30 km/h**.

### 2.3 Time-related variables

All service, separation, preparation, and baggage times are drawn by the **`sample...Time`** series of functions in the **control logic module**. To switch between stochastic sampling and fixed mean values, or to set a variable to zero for a mitigation strategy, edit these functions there.

### 2.4 Service rule: FIFO vs. priority-based

Two GSE service rules are implemented, both configured in the **control logic module**:

**FIFO rule**
- In **all `Queue` blocks**, set the queuing discipline to **FIFO**.
- In **every ground-operation `Seize` block**, set the **Task priority** to **0**.

**Priority-based rule**
- In **all `Queue` blocks**, set the queuing discipline to **priority-based**, with the **agent priority** taken from the **priority value** defined in the flight schedule.
- In **every ground-operation `Seize` block**, set the **Task priority** to the **priority value**.

> **Why the priority-based rule is applied only at the operational level:** The flight priority value is computed from the **actual in-block time (AIBT)** relative to the scheduled times (see Section 4.5.1 of the paper). This actual arrival information becomes available only at the operational level. Consequently, the priority-based rule is meaningful only in the short-term (operational) horizon, whereas the strategic and tactical experiments (driven by SIBT) use the **FIFO** rule.

---

## 3. Experiments

The six experiments follow Section 5 of the paper and are numbered accordingly. The results of each run are written to **`results.xlsx`**.

### Experiment 1 — Strategic GSE Fleet-Size Optimization

Run the **optimization experiment** in AnyLogic. Configure the settings as in Section 5.1, then adjust the parameters and the model time accordingly:

1. Random sampling of variables
2. 1000 iterations, each with **10 replications**
3. Start at **SIBT** of each aircraft
4. Delay calculated on **SOBT**
5. **FIFO** rule
6. `on SOBT` flag = **true**
7. Run separately for the three periods of the day (morning 05:00–12:00, afternoon 12:00–18:00, evening 18:00–21:00) — **adjust the model time** to each period.

### Experiment 2 — Tactical Flight-Schedule Assessment

Run the **simulation experiment** with the settings of Section 5.2:

1. Fixed **mean** values of the time-related variables (set in the `sample...Time` functions)
2. Start at **SIBT** of each aircraft
3. **FIFO** rule
4. `on SOBT` flag = **false**

Run the **basic scenario** and the **four delay mitigation strategies** (Section 4 below), and read the resulting stand-occupancy Gantt chart.

### Experiment 3 — Operational Service-Rule Comparison (FIFO vs. Priority-Based)

Run the **simulation experiment** with the settings of Section 5.3.1:

1. Fixed **mean** values of the time-related variables
2. Start at **AIBT** of each aircraft
3. `on SOBT` flag = **false**

The comparison is run **twice**—once under **FIFO** and once under the **priority-based** rule (both configured as described in Section 2.4). For each rule, run the **basic scenario** and the **four delay mitigation strategies** as described in Section 4.

### Experiment 4 — Monte Carlo Statistical Assessment

Run the **Monte Carlo experiment** with the settings of Section 5.3.2:

1. Random sampling of variables
2. 1000 iterations, each with **10 replications**
3. Start at **AIBT** of each aircraft
4. Delay calculated on **SOBT**
5. **FIFO** and **priority-based** rules (Section 2.4)
6. Set the **`on SOBT` flag** according to the metric collected (see Section 2.2): `false` to record the number of aircraft per delay interval; `true` to record the mean delay.

Run for the basic scenario and the four strategies under both rules.

### Experiment 5 — Real-Time Intervention via Breakpoint Simulation

Run the **simulation experiment** with the settings of Section 5.3.3:

1. Fixed **mean** values of the time-related variables
2. Start at **AIBT** of each aircraft
3. **FIFO** rule
4. `on SOBT` flag = **false**
5. Run the simulation under the **basic** configuration, **pause it at 12:00**, then **increase the GSE fleet size** (switch to Strategy 1) — the fleet size is changed in the **Logic** view of the Model Overview — and **resume**. The model continues from the synchronized state under the new configuration.

### Experiment 6 — Feedback Re-Optimization

Repeat the **strategic optimization (Experiment 1)** with the same settings, but under the chosen service rule and delay mitigation strategy, adjusted in the **control logic module**. In our design (FIFO, Strategy 2):

1. In the control logic module, set **all 11 `sampleSeparationTime`** functions to **0** (i.e., the reduced separation times of Strategy 2).
2. Keep all other settings of Experiment 1 unchanged (random sampling of variables, 1000 iterations × 10 replications, start at SIBT, delay on SOBT, FIFO, `on SOBT` = true, three periods).
3. Re-run the optimization and compare the re-optimized fleet size with the baseline result of Experiment 1.

---

## 4. Configuring the Basic Scenario and the Four Delay Mitigation Strategies

Each strategy is realized by modifying the **control logic module** while leaving the rest of the workflow intact, so that its individual effect is isolated. The configurations below apply under **either** service rule (only the initial rule setting of Section 2.4 differs).

**Basic scenario**
- All `sample...Time` functions active (as in the paper).
- Baseline fleet size: **2 fueling dispensers, 2 catering trucks, 2 watering trucks, 6 loaders**.
- **`MoveTo` blocks:** deboarding and boarding use **`is placed to`**; all other services use **`moves to`**.
- GSE speed = **30 km/h**.

**Strategy 1 — Additional ground resources**
- At simulation start, set the enlarged fleet size: **3 fueling, 3 catering, 3 watering, 8 loaders**.

**Strategy 2 — Reduced separation times**
- In `Main`, set **all 11 `sampleSeparationTime`** functions to **0**.

**Strategy 3 — Reduced separation and preparation times**
- Set **all 11 `sampleSeparationTime`** functions **and the 2 `samplePreparationTime`** functions to **0**.

**Strategy 4 — Proactive dispatching via A-CDM**
- Set **all 11 `sampleSeparationTime`**, the **2 `samplePreparationTime`**, and the **2 baggage-time functions (`sampleBagDropTime` and `sampleBagTakeTime`)** to **0**.
- Set **all `MoveTo` blocks** to **`is placed to`**.

---

## 5. Notes

- **All agents are contained in the `.alp` file**; click on any agent to view its statechart, parameters, and variables (see Section 1).
- The **flight schedule is loaded from the model database** via the `Source` block (see Section 2.1).
- The **flight priority value** of each aircraft is defined in the flight schedule and is used both as the queue **agent priority** and the Seize **Task priority** under the priority-based rule.
- All `sample...Time` functions are located in the **control logic module**; switching between sampled and mean values, or setting a variable to zero for a strategy, is done there.
- The results of each experiment are recorded in **`results.xlsx`**; the **Model Overview** (2D, 3D, Logic, Charts) allows the running environment, the control logic, and the KPI analysis to be observed (see Section 1).
- Because the raw operational data are restricted, only the **one-day flight schedule** is provided; the validation dataset is **not** included.

---

## Citation

If you use this model, please cite the accompanying paper (citation details to be added upon publication).

## Acknowledgement

This work was supported and funded by EUROCONTROL under the ABM4APOC project (grant agreement no. 19-220468-C).
