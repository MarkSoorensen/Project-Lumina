# Project Lumina

> **OEM Illuminated Volkswagen Emblem – Electrical Integration Guide for the Volkswagen ID.7**

![Status](https://img.shields.io/badge/Status-Completed-success)
![Vehicle](https://img.shields.io/badge/Vehicle-VW%20ID.7-blue)
![Platform](https://img.shields.io/badge/Platform-MEB-informational)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

Project Lumina documents the electrical integration of the OEM illuminated Volkswagen front emblem on the Volkswagen ID.7.

The original goal of this project was to create a complete OEM retrofit.

During development it became clear that the illuminated emblem used for testing is **not a direct mechanical replacement** for the factory emblem on my 2024 Volkswagen ID.7. Significant modifications to both the bumper and the emblem housing were required.

Because of this, the focus of this repository has changed.

Instead of documenting the mechanical retrofit as a universal procedure, this repository documents the **electrical solution**, allowing others to understand how the OEM emblem can be powered correctly while using the factory light bar as the trigger source.

Testing confirmed that the OEM illuminated emblem contains its own integrated fade controller. No external PWM generator or ESP32 is required to achieve the original Volkswagen fade-in and fade-out effect.

Community findings from a June 2024 ID.7 Tourer are now also documented separately. These findings include an alternative trigger pin configuration and a different mechanical mounting approach. They are contributor-reported and should not be assumed to apply to every ID.7.

---

# Project Goals

✔ Identify the factory PWM signal

✔ Verify the PWM signal using measurements

✔ Develop a safe electrical solution

✔ Keep the factory wiring unmodified whenever possible

✔ Document all findings

✔ Make the project open source

---

# Current Status

| Feature | Status |
|----------|--------|
| PWM trigger identified | ✅ |
| HW-517 tested | ✅ |
| Dedicated 12V supply | ✅ |
| Bench testing completed | ✅ |
| Vehicle installation verified | ✅ |
| OEM connector documented | ✅ |
| Community Tourer findings documented | ✅ |
| Mechanical retrofit | ⚠ Vehicle-dependent |

---

# Important Notice

## This is NOT a complete retrofit guide.

The electrical solution documented here has been tested successfully.

However, the illuminated OEM emblem tested during this project **does not directly fit** the front bumper on my 2024 Volkswagen ID.7 without significant modifications.

A community contributor has reported a different mechanical mounting approach on a June 2024 ID.7 Tourer. This is documented as a separate vehicle-specific experience and has not been independently tested on my vehicle.

This repository therefore focuses primarily on the electrical integration and clearly separates individual vehicle findings.

---

# Tested Vehicle

Vehicle:

Volkswagen ID.7 Pro Fastback

Model Year:

2024

Factory Equipment:

IQ.LIGHT

Platform:

MEB

## Community-reported vehicle

Volkswagen ID.7 Tourer Pro, manufactured June 2024, equipped with IQ.LIGHT.

Contributor: **Evgenij Repin**

---

# Tested Hardware

| Component | Status |
|-----------|--------|
| OEM Illuminated Emblem (14A 853 600) | ✅ |
| Factory Emblem (14A 853 601 B) | ✅ |
| HW-517 MOSFET Module | ✅ |
| Dedicated 12V Supply | ✅ |
| Inline Fuse | ✅ |

---

# Electrical Design

The factory LED light bar is **not** used to power the emblem.

Instead, it is only used as a PWM trigger.

The emblem receives its power directly from a dedicated fused 12V supply through a HW-517 MOSFET relay.

This ensures that the factory light bar is never loaded by the additional current required by the illuminated emblem.

Testing confirmed that the emblem performs its own OEM fade-in and fade-out sequence when power is applied and removed. The HW-517 only switches the power supply and does not generate the fade effect.

---

# Wiring Concept

The HW-517 receives its operating power from the vehicle's 12V supply and ground. The factory front LED strip cable (14A 971 014) provides the PWM trigger and its ground reference.

The trigger pin differs between the two documented vehicles:

- **2024 ID.7 Pro Fastback (Mark):** Pin 4 = PWM, Pin 1 = ground reference.
- **June 2024 ID.7 Tourer Pro (Evgenij Repin):** Pin 2 = trigger, Pin 1 = ground reference. Pin 4 was not used on his vehicle.

These are alternative, vehicle-specific findings. Do not connect both trigger pins. Verify the pin configuration for the individual vehicle before installation.

```text
                  Vehicle 12V System
                    │          │
                  +12V       Ground
                    │          │
                    ▼          ▼
                +-------------------+
                |     HW-517        |
                |  VIN+ / VIN-      |
                |                   |
                |  PWM / GND REF    |
                +-------------------+
                     ▲       ▲
                     │       │
           PWM trigger       Ground reference
                     │       │
              Front LED Strip Cable
                   14A 971 014
                     │
          ┌──────────┴───────────┐
          │                      │
       Pin 4                   Pin 2
   Mark's Fastback         Evgenij's Tourer
          │                      │
          └──── Vehicle-specific ┘
                     │
                     ▼
                HW-517 OUTPUT
                  12V + GND
                     │
                     ▼
             OEM Illuminated Emblem
```

---

# Bench Testing

The illuminated emblem was successfully tested before installation.

Bench test observations:

- Rated Voltage: 13.5V
- Rated Power: 12W
- Two separate 2-pin connectors
- Both connectors must receive power simultaneously

If only one connector is powered the emblem will not illuminate correctly.

---

# Mechanical Findings

Mechanical fitment is vehicle- and component-dependent.

The illuminated emblem tested in my project required significant modifications to fit my 2024 ID.7.

A separate community contribution documents an alternative installation on a June 2024 ID.7 Tourer, using the original emblem holder (14A 807 231 C) with minor clip removal and bumper trimming.

See [Community Contributions](docs/Community-Contributions.md) for the contributor's reported procedure and details.

---

# Parts Used

| Part | Description |
|------|-------------|
| 14A 853 600 | Illuminated VW emblem |
| 14A 853 601 B | Standard VW emblem |
| HW-517 | PWM MOSFET relay |
| Inline fuse holder | 1A recommended |
| Automotive wire | 0.75mm² |
| Waterproof junction box | Optional |

Community-reported Tourer parts and installation materials are listed separately in the [community contribution notes](docs/Community-Contributions.md).

---

# Repository Structure

```
Project-Lumina
│
├── README.md
│
├── docs
│   ├── Introduction.md
│   ├── Wiring.md
│   ├── Parts-List.md
│   ├── Bench-Test.md
│   ├── Installation.md
│   ├── Mechanical-Notes.md
│   ├── Troubleshooting.md
│   └── Community-Contributions.md
```

---

# Disclaimer

This project is provided for educational purposes only.

Vehicle wiring modifications are performed entirely at your own risk.

Always disconnect the 12V battery before performing electrical work.

Double-check all wiring before applying power.

Community-reported configurations are specific to the contributor's vehicle and are not a guarantee of compatibility with other vehicles.

---

# Contributing

Pull requests are welcome.

If you have:

- another emblem revision
- another model year
- additional measurements
- improved wiring solutions

please consider contributing to this project.

---

# Future Work

- Rear illuminated emblem
- OEM connector adapter
- Additional model year compatibility
- Wiring diagrams
- Installation photos

---

# Acknowledgements

Special thanks to **Evgenij Repin** for sharing his June 2024 ID.7 Tourer installation details, measurements and photos, and for allowing his findings to be included in Project Lumina.

Thanks to everyone in the Volkswagen community who has shared information, measurements and experiences.

Hopefully this repository makes the electrical side of the illuminated emblem retrofit easier for the next person.

---

## License

MIT License

---

**Project Lumina**

*OEM Illuminated Volkswagen Emblem Electrical Integration*
