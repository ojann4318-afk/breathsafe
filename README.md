# BreathSafe — Clip-On Personal PM2.5 Monitor for Online Motorcycle-Taxi Drivers

**Competition:** STACK 2026 by GDGoC ITB (Case 2: Stronger Communities and Everyday Services)  
**Team:** Mirja Batagor Phd (Universitas Gunadarma)

## Overview
BreathSafe helps online motorcycle-taxi (*ojek online*) drivers monitor near-face PM2.5 exposure and check mask fit at safe stops through a glanceable 3-band LED clip-on unit paired with an offline-first Android Chrome PWA.

## Project Status (Semifinal Build)
- **Completed / Working (Simulated Feed):** Android Chrome PWA interface, 1-minute PM2.5 band classification (`≤ 15.5` Green, `15.6–55.4` Yellow, `> 55.4 µg/m³` Red), humidity-correction logic, safe-stop mask-check prompt, and local shift logging via IndexedDB.
- **Planned (Final Day Build):** Physical clip-on hardware integration (PMS5003, 5V blower, AHT20, Seeed Studio XIAO nRF52840, 3 LEDs, and wrist-worn battery pack) over Web Bluetooth.
- *Note: All telemetry shown in the current PWA build uses a labelled simulated data feed (`SIMULATED BLE FEED`).*

## Quick Start (Local Run)
1. Clone this repository:
   ```bash
   git clone [https://github.com/ojann4318-afk/breathsafe](https://github.com/ojann4318-afk/breathsafe)
