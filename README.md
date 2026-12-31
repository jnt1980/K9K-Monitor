# K9K Monitor

**Read-only OBD monitoring app for Renault / Dacia / Nissan 1.5 dCi (K9K) diesels.**
Dual round-gauge dashboard for Android — DPF/regeneration, EGR, turbo, power, injectors and more. It only **reads** from the ECU: it never writes, codes or clears anything.

> **Read-only & safe:** the app uses only diagnostic *read* services (OBD mode 01 and UDS 0x22 ReadDataByIdentifier). It cannot change, clear or program anything on your car.

---

## Screenshots

<p align="center">
  <img width="30%" alt="DPF / Regeneration" src="https://github.com/user-attachments/assets/51993a64-67f9-4bc7-828c-71f1577fdcc1" />
  &nbsp;&nbsp;
  <img width="30%" alt="Regeneration progress" src="https://github.com/user-attachments/assets/f42622d4-f014-4c1e-8fbc-bcd0889eab3c" />
  &nbsp;&nbsp;
  <img width="30%" alt="Injector balance" src="https://github.com/user-attachments/assets/82395000-53e6-4b07-b0c9-27af4dc7bde0" />
</p>

## Features

- **Dual round gauges** — DPF/Regeneration fixed on top, plus up to 2 more gauges you choose (EGR, Turbo, Injectors, Power, Engine, Drive, Faults, Regen+, Engine+, AdBlue).
- **DPF / Regeneration health** — soot mass, distance since last regen, FAP in/out temperatures, regeneration status, success/failure counts.
- **Power vs stock** — compares current power against the factory figure (handy after a remap).
- **Injector / cylinder balance** — spot a weak or leaking injector.
- **Live engine data** — RPM (to 5000), boost, coolant, intake air, load, speed, battery.
- **Fault codes (DTC)** — read trouble codes with a one-tap online search.
- **Android Auto** — view your gauges on the car screen (approved templates).
- **Tabbed settings**, voice alerts, trip tracking, light footprint.
- **Automatic update check** — once a day the app checks this repo and shows an in-app banner when a newer version is out.

## Supported vehicles

Renault, Dacia and Nissan models with the **1.5 dCi (K9K)** engine (e.g. Clio, Captur, Megane, Kangoo, Duster, Sandero, Juke, Micra, and related vans). Best validated on the Bosch **EDC17C42** ECU (2015+).

## Requirements

- An **ELM327** adapter — Bluetooth (classic or BLE) **or** WiFi. Low-power **BLE** adapters can stay plugged in.
- Android phone or tablet.

## Install

1. Download the latest **K9K-Monitor-vX.Y.Z.apk** from the [Releases](../../releases/latest) page.
2. On your phone, allow installing apps from unknown sources (your browser or file manager will prompt you).
3. Open the app, connect your ELM327 (Bluetooth or WiFi), turn the ignition on, and you are set.

## Support the project

If K9K Monitor helps you, you can support its development via the **Sponsor** button at the top of this page, or directly here: **https://revolut.me/jnt1980** — thank you!

## Disclaimer

This app is a diagnostic/monitoring aid, provided as-is, with no warranty. All values are the ECU's own estimates. Use at your own risk; it is not a substitute for professional diagnosis. It does **not** disable, delete or defeat any emissions system (DPF/EGR/AdBlue) — that is illegal for road use in the EU.

---

*Not affiliated with Renault, Dacia or Nissan. "dCi" and "K9K" are used only to describe engine compatibility.*
