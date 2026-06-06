# Galvo Power Module — power supply and control for a galvo scanner on a single board

> **RPi 5 HAT+** the size of a credit card (65 × 56.5 mm) that turns a Raspberry Pi 5 into a ready-to-use controller for a two-axis galvanometer scanner. A single USB-C cable — and the whole system is powered.

![Galvo Power Module](RPi_galvo.png)

---

## What it is

A compact HAT module that takes care of all the "dirty" analog and power hardware around a galvo scanner, leaving you with a clean digital interface. Plug in USB-C, mount the board on the RPi 5 — and control the scanner's two axes and the laser directly from your code.

- **Power — a single USB-C PD connector** (20 V / 60 W). No separate power supplies, batteries, or "bricks".
- **Powers the Raspberry Pi 5 itself** via +5 V through the GPIO — no separate power supply for the Pi is needed.
- **Two ±5 V differential signal channels** for the galvo's X and Y axes directly from SPI.
- **Ready-to-use laser control output** (buffered PWM).
- All of this on a **HAT+ form-factor board** that simply snaps on top of the RPi 5.

---

## Key features

| Feature | What it gives you |
|---|---|
| **USB-C Power Delivery, 60 W** | The only power source. Automatic 20 V / 3 A request without a microcontroller. |
| **On-board Raspberry Pi 5 power** | The board itself delivers +5 V / 4 A to the Pi — enough for a Pi 5 + Hailo-8 + camera. |
| **Three clean power rails** | +5 V / 4 A, +15 V, and −15 V — everything needed for logic and the analog path. |
| **2 axes, 12-bit DAC** | Precision positioning in X and Y, ~2.4 mV step, ±5 V differential output. |
| **Scanning up to 25 Kpps / 400 Hz** | Suitable for laser shows, engraving, scanning systems. |
| **Multi-stage power filtering** | The analog path "doesn't hear" the switching converters: ripple at the op-amps < 0.01 mV. |
| **Output and interface protection** | TVS/ESD on USB-C and on all galvo outputs, RC filters, a Schmitt buffer on the laser. |
| **Laser control** | A dedicated protected PWM output (GPIO13) to the connector with damping. |

---

## Technical specifications (brief)

| Parameter | Value |
|---|---|
| Form factor | RPi 5 HAT+, 65 × 56.5 mm, 4-layer board |
| Power input | USB-C PD 3.0, 20 V / 3 A (60 W) |
| Output rails | +5 V / 4 A · +15 V / 0.55 A · −15 V / 0.55 A |
| Peak power | ~40.8 W (32 % PD margin) |
| Scanner axes | 2 (X, Y), ±5 V differential signal |
| DAC | 12-bit, 2 channels, SPI, LSB ≈ 2.44 mV |
| Scanning speed | up to 25 Kpps, full sweep up to 400 Hz |
| Laser output | buffered PWM (3.3 V), separate connector |

---

## Interfaces and connectors

| Connector | Purpose | Pinout |
|---|---|---|
| **USB-C** | USB-C PD power input | — (20 V / 60 W) |
| **P4** — Power 20V | Alternative power input | VCC · GND |
| **RPi** | Docking with the Raspberry Pi 5 (GPIO) | 40-pin HAT+ |
| **P3** — Galvo Power | Galvo scanner power | +15 V · GND · −15 V |
| **P2X** — X axis | X-axis differential signal | − · GND · + |
| **P4Y** — Y axis | Y-axis differential signal | − · GND · + |
| **P2** — Power Laser | Laser control and power | PWM · GND · +12 V |

---
