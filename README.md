# ssab-scope3-cat4-subarctic-logistics
Sub-arctic BEV/E4 sizing, P/P/M/N charging queues, 12 MWp PV + 6 MW/18 MWh BESS + V1G, and 10-yr DCF for SSAB Cat. 4.
# SSAB Scope 3 Category 4 Logistics & Sub-Arctic Energy Transition

Bottom-up engineering, queueing, tariff, and 10-year discounted cash flow analysis (6% real WACC) of **SSAB AB’s Scope 3 Category 4** upstream freight logistics across maritime, rail, and heavy road corridors anchored in Luleå (65.6°N) and the 920 km E4 corridor[cite: 7].

## Baseline & Corridor Breakdown

* **Category 4 Baseline:** 24.71 billion t·km and 2.471 MtCO₂e/yr (0.100 kg CO₂e/t·km blended GLEC v3.0 factor)[cite: 7].
* **Modal Split:**
  * Maritime freight (60.0% of t·km): 1.705 MtCO₂e/yr (69.00% of Category 4 emissions)[cite: 7].
  * Electrified rail (20.0% of t·km): 0.049 MtCO₂e/yr (2.00% of Category 4 emissions)[cite: 7].
  * Heavy road freight (20.0% of t·km): 0.717 MtCO₂e/yr (29.00% of Category 4 emissions)[cite: 7].

## Engineering & Portfolio Highlights

* **Sub-Arctic BEV & E4 Corridor Sizing:** At -20°C and heavy steel coil loads, specific energy rises from 1.65 to 2.2358 kWh/km (1,006.10 kWh/day over a 450 km duty cycle), setting a 180.97 km minimum distance between charging stations (DMEC) and 7 charging hubs along the 920 km E4 corridor[cite: 7].
* **Markov Queueing (`P/P/M/N`):** At the 160-truck Luleå hub (12 × 600 kW chargers, 35-min sessions, buffer K = 36), charger utilization reaches 77.78% with 4.15 min mean queue wait, 1.105 trucks mean queue length, and 0.0171% blocking probability[cite: 7].
* **Solar PV + LFP BESS + V1G Peak Shaving:** 12 MWp PV (11,040.0 MWh/yr at 65.6°N) paired with a 6 MW / 18 MWh LFP BESS and V1G smart charging cuts hub peak demand by 6.0 MW (11.5 MW to 5.5 MW), generating $1,074,614.40/yr in combined demand charge, PV self-consumption, and TOU arbitrage savings[cite: 7].
* **10-Year Portfolio Summary:** Abates 646,821.8 tCO₂e/yr (26.18% of Category 4; 6.47 MtCO₂e over 10 years) on $244.50M CapEx with -$123.65M 10-year net NPV and a -$19.12/tCO₂e portfolio marginal abatement cost (MAC)[cite: 7].
* **GoO / PPA Accounting Integrity:** Without retired Nordic renewable Guarantees of Origin (GoOs)/PPAs, Luleå hub charging emissions jump 12.4× (from 878.73 to 10,935.33 tCO₂e/yr under the 224 kg CO₂e/MWh European residual mix)[cite: 7].

## Repository Contents

* `models/` — Fleet sizing, queueing, tariff/BESS, and NPV workbooks *(update with exact filenames)*
* `docs/` — Technical report and deck *(update with exact filenames)*

## Context & References

Completed for **CP0036: Strategies for Carbon Footprint Mitigation and Reduction**, National University of La Plata (UNLP), November 2026[cite: 7]. Part of the combined CP0036 portfolio repository *(add link)*. Informed by SSAB AB (2025), Smart Freight Centre GLEC v3.0 (2023), EU AFIR / HDV CO₂ regulations, and AIB (2026)[cite: 7].
