# Adjustable-Load Steam Cogeneration (CHP) Plant Simulation

## Overview
This repository contains steady-state **Aspen HYSYS (v12.1)** simulations of an ideal steam cogeneration (Combined Heat and Power) plant with adjustable power and process-heating loads. The working fluid is pure water (`54,000 kg/h` or `15 kg/s`) modeled with the **ASME Steam** property package.

High-pressure superheated steam leaves the boiler (`E-100`) at `7000 kPa` and `500 °C` and can be routed across three paths:
1. A throttling valve (`VLV-100`) dropping pressure to `500 kPa` directly for process heating.
2. A high-pressure turbine (`K-100`, `7000 → 500 kPa`) with intermediate steam extraction to the process heater (`E-102`).
3. A low-pressure turbine (`K-101`, `500 → 5 kPa`) exhausting to the condenser (`E-101`).

Condensate streams from both the process heater (`500 kPa`) and condenser (`5 kPa`) are pumped back to `7000 kPa` (`P-101`, `P-100`), mixed (`MIX-100`), and returned to the boiler.

## Objectives
- Simulate a flexible steam CHP flowsheet across three distinct operating modes using a single unified topology.
- Compare net power output, process heat delivery, boiler duty, and energy utilization factor (EUF) across pure heating, pure power, and combined operation.
- Validate HYSYS stream enthalpies against standard steam-table results and examine how condensate mixing affects boiler feedwater conditions (Stream 11).

## Operating Cases & Results

| Metric | Case A: Process Heating Only | Case B: Power Only | Case C: Cogeneration (CHP) |
|---|---:|---:|---:|
| **Flow Split (Valve / Extraction / Condenser)** | `100% / 0% / 0%` | `0% / 0% / 100%` | `10% / 70% / 20%` |
| **Boiler Heat Input (`E-100`)** | `41.46 MW` | `49.00 MW` | `42.97 MW` |
| **Process Heat Delivered (`E-102`)** | `41.57 MW` | `0.00 MW` | `26.20 MW` |
| **Net Power Output (`K-100 + K-101 - Pumps`)** | `-0.11 MW` | `19.96 MW` | `10.96 MW` |
| **Condenser Heat Rejection (`E-101`)** | `0.00 MW` | `29.04 MW` | `5.81 MW` |
| **Boiler Feedwater Temp — Stream 11** | `152.56 °C` | `33.07 °C` | `129.02 °C` |
| **Boiler Feedwater Enthalpy — Stream 11** | `-15,278.25 kJ/kg` | `-15,780.80 kJ/kg` | `-15,378.76 kJ/kg` |
| **Utilization Factor (EUF)** | **~100%** | **40.74%** | **86.49%** |

## Project Highlights
- **Single-Flowsheet Multi-Mode Setup:** All three operating scenarios are handled by adjusting split ratios on `TEE-100` and `TEE-101` without rebuilding the flowsheet.
- **Utilization Gain in CHP Mode:** Shifting from pure power generation (Case B) to cogeneration (Case C) cuts condenser heat rejection from `29.04 MW` down to `5.81 MW`, raising overall energy utilization from `40.74%` to `86.49%` (`25.51%` electrical + `60.98%` thermal).
- **Boiler Feedwater Mixing Effect (Stream 11):** Specific enthalpies of all individual process streams remain consistent across the three cases, except Stream 11 (boiler inlet), whose temperature and enthalpy shift significantly (`33.07 °C` to `152.56 °C`) depending on the mixing ratio of hot process condensate (`500 kPa`) and cold condenser condensate (`5 kPa`).
- **Reference-State Verification:** Stream enthalpy differences align with textbook steam-table values once the enthalpy reference offset between HYSYS (heat-of-formation basis) and steam tables (triple-point liquid basis) is accounted for.

## Assumptions
- Ideal steady-state cycle: `100%` adiabatic efficiency for expanders (`K-100`, `K-101`) and pumps (`P-100`, `P-101`), and `0 kPa` pressure drop in heat exchangers.
- Isenthalpic throttling across `VLV-100` (`7000 kPa → 500 kPa`, outlet at `465.72 °C`).
- Saturated liquid outlets (`VF = 0`) from both the process heater (`E-102`) and condenser (`E-101`).

## Repository Structure
- `simulations/` — Aspen HYSYS v12.1 cases (`case_a_process_heating.hsc`, `case_b_power_only.hsc`, `case_c_cogeneration.hsc`)
- `reports/` — Exported HYSYS stream tables and simulation summaries (`.txt`, `.xlsx`, `.pdf`)
- `summary/` — Cross-case comparison of Stream 11 and enthalpy notes