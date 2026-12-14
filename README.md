# BMS_EMBEDDED_NEURONS

[![MATLAB](https://img.shields.io/badge/MATLAB-R2026b-orange.svg)](https://www.mathworks.com/products/matlab.html)
[![Simulink](https://img.shields.io/badge/Simulink-MBD-blue.svg)](https://www.mathworks.com/products/simulink.html)
[![Chemistry](https://img.shields.io/badge/Chemistry-4S1P%20LiFePO4%20(15Ah)-green.svg)](#key-specifications--protection-thresholds)
[![Architecture](https://img.shields.io/badge/Architecture-Model--Based%20Design%20(MBD)-purple.svg)](#system-architecture)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)](#current-model-status)

An Intelligent Battery Management System (BMS) with Fault Diagnosis, Simulated Load Disconnect, and Dataset-Mapped ML Advisory Integration for Electric Mobility, combining **Model-Based Design (MBD)** in MATLAB/Simulink with embedded telemetry targets.

---

## 📌 Overview

**BMS_EMBEDDED_NEURONS** bridges high-fidelity Simulink simulation with embedded microcontroller firmware and data-driven fault diagnosis. Starting from a **4S1P LiFePO₄ (15 Ah)** battery plant in MATLAB/Simulink (`R2026b`), the project implements discrete-time Coulomb-counting SOC estimation, current-sensor offset and out-of-range plausibility diagnostics, multi-threshold fault detection (UVP, OVP, OCP, OTP), a unified `Protection_Trip` disconnect switch, and curated battery datasets mapped toward embedded/edge ML advisory inference.

---

## ⚡ Key Specifications & Protection Thresholds

| Parameter / Protection | Value / Limit | Description |
| :--- | :--- | :--- |
| **Cell Chemistry** | $\text{LiFePO}_4$ (Lithium Iron Phosphate) | High thermal stability and safety margin |
| **Pack Topology** | **4S1P** (4 cells in series, 1 parallel) | Nominal ~12.8 V |
| **Nominal Capacity** | **15 Ah** (54,000 Coulombs) | Capacity base for discrete-time Coulomb counting |
| **Initial SOC ($\text{SOC}_0$)** | **80%** (`0.8`) | Configured default initialization |
| **SOC Limits** | `[0.0, 1.0]` (0% - 100%) | Bounded by Saturation block |
| **Cell Undervoltage (UVP)** | **$< 2.50\text{ V}$** | Triggers `Cell_Undervoltage_Fault` |
| **Cell Overvoltage (OVP)** | **$> 3.65\text{ V}$** | Triggers `Cell_Overvoltage_Fault` |
| **Overcurrent (OCP)** | **$> 2.00\text{ A}$** | Triggers `Overcurrent_Fault` (on measured current) |
| **Overtemperature (OTP)** | **$> 50.0^\circ\text{C}$** | Triggers `Overtemperature_Fault` (updated from $60^\circ\text{C}$ in `.slx`) |
| **Sensor Offset Model** | **$+0.05\text{ A}$** | $I_{\text{measured}} = I_{\text{actual}} + 0.05\text{ A}$ |
| **Sensor Plausibility Range** | **$[-3.0\text{ A},\ +3.0\text{ A}]$** | Out-of-range check flags `Current_Sensor_Suspect` |
| **Protection Output** | Unified `Protection_Trip` | 4-input Logical OR controlling disconnect `Switch` (`0 A` on trip) |
| **Simulation Solver** | Discrete (Fixed-Step) | Sample time: $1\text{ s}$, Duration: $0 - 3600\text{ s}$ |

---

## 🏗️ System Architecture

The model is framed inside a top-level **`BMS`** boundary and integrates load excitation, closed-loop disconnect switching, plant estimation, sensor diagnostics, fault evaluation, protection OR logic, and real-time monitoring:

```
+================================================================================================================+
|                                                  BMS BOUNDARY                                                  |
|                                                                                                                |
|  +--------------------------+      +------------------------+      +----------------------------------------+  |
|  |   Current Profile (4x    |----->|   Protection Switch    |----->|           Battery Plant (4S)           |  |
|  |   Step Blocks -> Add)    |      |  (Pass I if Trip == 0; |      |         [Area: battery_plant]          |  |
|  +--------------------------+      |   0 A Constant if Trip)  |      |  - Discrete Integrator (Coulomb Count) |  |
|                                    +-----+-------------+----+      +-------------------+--------------------+  |
|                                          ^             |                               | [SOC]                 |
|                                          |             | [Protected I]                 +---> [ Display2 ]      |
|                                          |             v                               |---> [ Scope ]         |
|  +---------------------------------+     |      +------+----------------+              |                       |
|  |         Protection Sys.         |-----+      |     Sensor Model      |              |                       |
|  |   4-Input OR -> Protection_Trip |     |      | [Area: sensor_model]  |              |                       |
|  |   -> [ Display (Trip) ]         |     |      | I_meas = I_act + 0.05 |              |                       |
|  +----------------^----------------+     |      +------+----------------+              |                       |
|                   |                      |             | [I_measured]                  |                       |
|                   | [4 Fault Flags]      |             +---> [ Display1 ]              |                       |
|  +----------------+----------------+     |             |                               |                       |
|  |         BMS Controller          |<----+-------------+                               |                       |
|  | - OCP (> 2 A)   - UVP (< 2.5 V) |     |             |                               |                       |
|  | - OVP (> 3.65V) - OTP (> 50 °C) |     |             v                               |                       |
|  +---------------------------------+     |   +---------+---------------------------+   |                       |
|                                          |   | Current Sensor Plausibility Check   |   |                       |
|  +---------------------------------+     |   | (> 3.0 A) OR (< -3 A)               |   |                       |
|  |           Monitoring            |<----+   | -> Scopes + Current_Sensor_Suspect  |   |                       |
|  |       [Area: Monitoring]        |         +-------------------------------------+   |                       |
|  | - SOC, I, Cell_V, Temp, Trip    |<--------------------------------------------------+                       |
|  +---------------------------------+                                                                           |
+================================================================================================================+
```

### Subsystems & Signal Flow

1. **Battery Plant (`Battery Plant` / `battery_plant`)**
   - Discrete-time Coulomb-counting SOC estimator for a **4S1P LiFePO₄ 15 Ah** pack:
     $$\text{SOC}[k] = \text{SOC}[k-1] - \frac{I[k]\Delta t}{Q}$$
     with $Q = 54{,}000\text{ C}$ ($15\text{ Ah} \times 3600\text{ s}$), gain $k = -\frac{1}{15 \times 3600}$, initial condition $\text{SOC}_0 = 0.8$, and saturation $[0, 1]$.
   - Feeds top-level **`Display2`**, trajectory **`Scope`**, and **`Monitoring`**.

2. **Sensor Model & Plausibility Check (`Sensor Model` / `sensor_model`)**
   - Injects a fixed offset of $+0.05\text{ A}$ ($I_{\text{measured}} = I_{\text{actual}} + 0.05\text{ A}$) for robustness testing, feeding **`Display1`**, **`BMS Controller`**, and **`Monitoring`**.
   - **Sensor Range Diagnostic:** Compares measured current against $> 3.0\text{ A}$ (`Current_Above_Range`) and $< -3\text{ A}$ (`Current_Below_Range1`), OR-ing both flags into **`Current_Sensor_Suspect`**.

3. **BMS Controller (`BMS Controller`)**
   - Evaluates measured pack current, `Cell_Voltage` test input, and `Battery_Temperature` test input using strict relational operators:
     - **Overcurrent (`Overcurrent_Fault`):** $I_{\text{measured}} > 2\text{ A}$
     - **Cell Undervoltage (`Cell_Undervoltage_Fault`):** $V_{\text{cell}} < 2.5\text{ V}$
     - **Cell Overvoltage (`Cell_Overvoltage_Fault`):** $V_{\text{cell}} > 3.65\text{ V}$
     - **Overtemperature (`Overtemperature_Fault`):** $T_{\text{batt}} > 50^\circ\text{C}$

4. **Protection System & Simulated Disconnect (`Protection Sys.` + `Switch`)**
   - Combines all four fault flags via a **4-input Logical OR** into **`Protection_Trip`**.
   - Drives a root-level **`Switch`** block (`u2 > 0`): passes requested profile current during normal operation (`Trip = 0`) and disconnects to **`0 A`** (`Constant1`) when any fault trips (`Trip = 1`), monitored via **`Display`** and **`Display3`**.

5. **Monitoring (`Monitoring` / Root Scopes & Displays)**
   - Root-level displays (`Display`, `Display1`, `Display2`, `Display3`, `Current_Sensor_Suspect`) and scopes (`Scope`, `Current_Above_Range`, `Current_Below_Range1`).
   - 5-channel `Monitoring` subsystem displays `SOC`, `Pack_Current`, `Cell_Voltage`, `Battery_Temperature`, and `Protection_Trip`.

---

## 🧪 Test & Validation Summary

From [BMS_Simulink_Subsystems_and_Test_Report.docx](BMS_Simulink_Subsystems_and_Test_Report.docx) (demonstration model checks using $1\text{ A}$ test profile and single cell-voltage/temperature inputs):

| Test Case | Test Inputs | Expected Behavior | Observed Result | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Normal Operation** | $1\text{ A}$ profile, $35^\circ\text{C}$, $V_{\text{cell}} = 3.0\text{–}3.5\text{ V}$, $3600\text{ s}$ | `Trip = 0`, current passes, $\text{SOC} \approx 0.7333$ | $I_{\text{meas}} = 1.05\text{ A}$, $\text{SOC} = 0.7333$, `Trip = 0` | ✅ PASS |
| **Undervoltage (UVP)** | $V_{\text{cell}} = 2.4\text{ V}$, $1\text{ A}$ requested, $35^\circ\text{C}$ | `UV = 1`, `Trip = 1`, protected current $= 0\text{ A}$ | `Trip = 1`, Plant current $= 0\text{ A}$, SOC held at $0.8$, $I_{\text{meas}} = 0.05\text{ A}$ | ✅ PASS |
| **Overvoltage (OVP)** | $V_{\text{cell}} = 3.7\text{ V}$, $35^\circ\text{C}$ | `OV = 1`, `Trip = 1`, protected current $= 0\text{ A}$ | `Trip = 1`, Plant current $= 0\text{ A}$, $I_{\text{meas}} = 0.05\text{ A}$ | ✅ PASS |
| **Overtemperature (OTP)** | $T > \text{threshold}$ ($65^\circ\text{C}$ planned), normal $V$ | `OT = 1`, `Trip = 1`, protected current $= 0\text{ A}$ | Pending recorded validation | ⏳ PENDING |
| **Overcurrent (OCP)** | $I_{\text{measured}} > 2\text{ A}$, normal $V/T$ | `OC = 1`, `Trip = 1`, protected current $= 0\text{ A}$ | Pending recorded validation | ⏳ PENDING |

> **Note:** At $0\text{ A}$ actual disconnected current, `Sensor Model` reports $0.05\text{ A}$ due to the modeled offset; disconnect is verified directly at the `Switch` output (`Display3`) and `Battery Plant` input.

---

## 📊 Datasets & ML Advisory Roadmap

Public datasets archived and mapped in [Data_SETS/BMS_Dataset_Mapping.docx](Data_SETS/BMS_Dataset_Mapping.docx) to support future advisory ML fault diagnosis and SOH/RUL estimation (intended telemetry flow: *BMS measurements $\rightarrow$ serial/Wi-Fi telemetry $\rightarrow$ laptop/ESP32 inference $\rightarrow$ OLED display*, keeping deterministic protection cutoffs independent):

| Dataset / Resource | Location / Reference | Intended Role |
| :--- | :--- | :--- |
| **EV Lithium-Ion Battery Fault Diagnosis Dataset** | `Data_SETS/EV Lithium Ion Battery Fault Diagnosis Dataset.zip` | Baseline tabular fault classifier (`SOC`, `T`, `V` $\rightarrow$ healthy / fault classes) |
| **Industrial LiFePO₄ BMS Dataset (25.6 V, 40 Ah, 8S)** | `Data_SETS/Industrial LiFePO₄ Battery Management System Datas.zip` | Chemistry-aligned cycle-level SOH, RUL, and cell-voltage spread reference |
| **Tsinghua EV Battery Fault Dataset** | Mapped in `BMS_Dataset_Mapping.docx` | Time-window fault/anomaly trend reference |
| **Vloong Public EV Failure Dataset** | Mapped in `BMS_Dataset_Mapping.docx` | Segment-level failure prediction once per-cell extrema are logged |
| **CALCE & NASA Aging Datasets** | Mapped in `BMS_Dataset_Mapping.docx` | LFP cell trajectory validation, capacity fade, SOH/RUL trends |

---

## 📁 Repository Structure

```
BMS_EMBEDDED_NEURONS/
├── Data_SETS/                                                 # Curated datasets & ML mapping documentation
│   ├── BMS_Dataset_Mapping.docx                               # Public dataset mapping for 4S LFP & ML workflow
│   ├── EV Lithium Ion Battery Fault Diagnosis Dataset.zip     # Simple & multi-class EV battery fault datasets
│   └── Industrial LiFePO₄ Battery Management System Datas.zip # 3,000-cycle LFP BMS dataset & specs
├── Documentation/                                             # Development progress logs
│   └── Daily_Development_Log.md                               # Daily log entries (Days 1–3)
├── Firmware/                                                  # Embedded C/C++ target workspace (WIP)
│   └── firmware.txt                                           # Initial firmware placeholder
├── MATLAB_Model/                                              # Simulink MBD model
│   └── Intelligent_BMS_4S_LiFePO4.slx                         # 4S LiFePO4 Simulink BMS & fault simulation
├── BMS_Simulink_Subsystems_and_Test_Report.docx               # Subsystems, thresholds & test validation report
└── README.md                                                  # Project overview, architecture & status
```

---

## 📝 Daily Development Log

- **9 Dec 2026 — MBD Updates & Test Validation Report:** Added closed-loop disconnect `Switch` (`0 A` on trip), current-sensor plausibility window check (`[-3 A, +3.0 A]` $\rightarrow$ `Current_Sensor_Suspect`), adjusted OTP threshold to $50^\circ\text{C}$, and documented normal/UVP/OVP test results in [BMS_Simulink_Subsystems_and_Test_Report.docx](BMS_Simulink_Subsystems_and_Test_Report.docx).
- **8–9 Dec 2026 — Datasets & Mapping:** Added `Data_SETS/` with EV fault diagnosis and Industrial LiFePO₄ cycle datasets plus [BMS_Dataset_Mapping.docx](Data_SETS/BMS_Dataset_Mapping.docx).
- **3 Dec 2026 — Firmware Scaffold:** Initialized `Firmware/firmware.txt`.
- **26–29 Nov 2026 — Days 1–3:** Built 4S1P Coulomb-counting plant, variable step load profile, UVP/OVP/OCP/OTP comparators, 4-input OR `Protection_Trip`, area annotations, and root-level displays. *(See [Daily_Development_Log.md](Documentation/Daily_Development_Log.md) for detailed logs).*

---

## 📊 Current Model Status

| Subsystem / Feature | Status | Implementation Details |
|:---|:---:|:---|
| **Battery Plant SOC Model** | ✅ Completed | 4S1P LiFePO₄ discrete Coulomb counting ($T_s = 1\text{ s}$, $[0, 1]$ saturation) |
| **Constant & Variable Profiles** | ✅ Completed | $1\text{ A}$ validated ($80\% \rightarrow 73.33\%$); piecewise Step + Add profile ready |
| **Fault Detection Logic** | ✅ Completed | UVP ($< 2.5\text{ V}$), OVP ($> 3.65\text{ V}$), OCP ($> 2\text{ A}$), OTP ($> 50^\circ\text{C}$) |
| **Protection System & Disconnect** | ✅ Completed | 4-input OR `Protection_Trip` driving root disconnect `Switch` (`0 A`) |
| **Sensor Offset & Range Check** | ✅ Completed | $+0.05\text{ A}$ offset + `[-3 A, +3.0 A]` `Current_Sensor_Suspect` check |
| **Monitoring & Live Dashboard** | ✅ Completed | Root numerical displays, scopes, and 5-channel `Monitoring` subsystem |
| **UVP & OVP Fault Tests** | ✅ Validated | Verified `Protection_Trip = 1` and `0 A` disconnect in Simulink |
| **Datasets & ML Mapping** | ✅ Added | Fault & Industrial LFP datasets + dataset mapping report |
| **OTP & OCP Fault Tests** | ⏳ Pending | Individual fault outputs & trip responses to be recorded |
| **4-Cell & Thermal Plant** | ⏳ Pending | Expand single `Cell_Voltage` / constant `T` to 4 independent cells + thermal model |
| **Embedded Firmware & ML** | ⏳ Pending | MCU telemetry/protection firmware and advisory ML inference pipeline |

---

## 🎯 Next Planned Work

1. Run and document dedicated **Overtemperature (`OTP`)** and **Overcurrent (`OCP`)** fault tests (recording both individual fault flags and `Protection_Trip`).
2. Add trip latch/reset logic and resolve algebraic-loop / Simulink status warnings.
3. Expand from single `Cell_Voltage` and constant temperature inputs to **4 independent cells** with per-cell UV/OV checks and a dynamic thermal model.
4. Build out embedded target firmware in `Firmware/` and prototype the ML fault-diagnosis pipeline using `Data_SETS/`.

---

## 🚀 Getting Started

### Prerequisites
- **MATLAB & Simulink**: Version **R2026b** (or compatible release).

### Running the Simulink Model
1. Clone the repository:
   ```bash
   git clone https://github.com/joeljo777/BMS_EMBEDDED_NEURONS.git
   cd BMS_EMBEDDED_NEURONS
   ```
2. Open MATLAB and navigate to the repository root.
3. Open the model:
   ```matlab
   open('MATLAB_Model/Intelligent_BMS_4S_LiFePO4.slx');
   ```
4. Run the simulation to observe SOC, protected current (`Display3`), measured current (`Display1`), `Current_Sensor_Suspect`, and `Protection_Trip` (`Display`).

---

# ** The CHASE Continues **
