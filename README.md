<div align="center">

# ⚡ Piezoelectric Footstep Power Generation

**Harvesting small amounts of energy from everyday footsteps**

[![Project](https://img.shields.io/badge/Project-Renewable%20Energy-2ea44f?style=for-the-badge)](#)
[![Technology](https://img.shields.io/badge/Technology-Piezoelectric-blue?style=for-the-badge)](#)

</div>

> A prototype concept that converts pressure from footsteps into electrical energy, then conditions and stores that energy for a small load such as an LED or low-power sensor.

## 📑 Table of Contents

- [Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Objectives](#-project-objectives)
- [Abstract](#-abstract)
- [Working Principle](#-working-principle)
- [Hardware Components](#-hardware-components-used)
- [System Architecture](#-system-architecture-and-block-diagram)
- [Energy Conversion](#-energy-conversion-process)
- [Applications](#-applications)
- [Advantages and Limitations](#-advantages-and-limitations)
- [Future Improvements](#-future-improvements)
- [SDGs](#-sustainable-development-goals-sdgs)
- [Team](#-project-team-members)
- [Institution](#-institution-details)
- [Documentation](#-project-documentation-pdf)

## 🌱 Project Overview

Piezoelectric Footstep Power Generation explores how mechanical pressure from a person's steps can be converted into electrical energy. Piezoelectric discs produce an electrical output when they are mechanically stressed. Because their output is intermittent and can vary with each step, the circuit rectifies and stores the harvested energy before supplying it to a suitable low-power load.

The project demonstrates energy harvesting for educational and small-scale applications. It is not intended to replace conventional power generation or to claim a guaranteed energy output; actual performance depends on the piezo elements, mechanical design, foot traffic, and conditioning circuit.

<!-- Add project photos when available, for example:
![Prototype overview](docs/images/prototype-overview.jpg)
![Piezoelectric floor tile](docs/images/piezoelectric-tile.jpg)
-->

## ⚠️ Problem Statement

Footsteps are a widely available source of mechanical movement, but the energy in each step is normally dissipated as heat, sound, and deformation. At the same time, many small electronic devices need modest amounts of power. This project investigates whether some of that otherwise-unused mechanical energy can be captured and used locally, while recognizing that a practical system must address low, irregular output and energy losses.

## 🎯 Project Objectives

- Demonstrate conversion of footstep pressure into an electrical signal using piezoelectric discs.
- Rectify the generated output so it can be stored and used with a DC load.
- Store harvested energy and regulate it where required by the selected load.
- Demonstrate the output using an LED or another suitable low-power device.
- Explore the opportunities and practical limits of small-scale energy harvesting.

## 📝 Abstract

This project presents a small-scale footstep energy harvesting system based on the piezoelectric effect. When a person steps on a mechanically supported surface, the resulting pressure stresses piezoelectric discs and produces an electrical output. A rectifier converts the varying output into a usable polarity, a capacitor or other suitable storage element accumulates energy, and a regulator can condition the supply for a low-power load. The prototype provides a hands-on demonstration of renewable energy conversion and smart-infrastructure concepts. Its output is intermittent and depends on the mechanical structure and circuit design, so it is best suited to demonstration and low-power uses rather than continuous or high-power supply.

## ⚙️ Working Principle

Certain materials generate an electrical potential when mechanical stress changes their internal polarization. In this prototype, a step applies force to piezoelectric discs mounted beneath or within a supporting surface. The discs generate voltage pulses as they are compressed and released. Since these pulses can change polarity and are not steady, the circuit uses rectification and energy storage before connecting a load.

## 🧰 Hardware Components Used

The existing project overview identifies piezoelectric discs, a rectifier, a capacitor, a regulator, and an LED or low-power sensor as the core system. Exact component models, ratings, and quantities should be added from the final build and report; they are not specified here.

| Component | Role in the system | Selection / build note |
|---|---|---|
| Piezoelectric discs | Convert mechanical stress into electrical pulses | Number, size, and wiring arrangement depend on the prototype |
| Mechanical support / footstep plate | Transfers and distributes a step's force to the discs | Design to protect discs and avoid excessive bending or impact |
| Rectifier (diode bridge or equivalent) | Converts alternating-polarity pulses to a single-polarity output | Choose parts appropriate to the source voltage and current |
| Storage capacitor | Temporarily stores rectified energy | Select capacitance and voltage rating for the measured output |
| Voltage regulator / conditioning circuit | Provides a more suitable output for the chosen load | Use only if needed; match its input and output to the load |
| LED or low-power sensor | Demonstrates or uses the harvested energy | Select a load compatible with the available stored energy |
| Connecting wires and prototyping board | Connect the transducer, conditioning circuit, storage, and load | Secure wiring and insulate exposed conductors |

## 🧩 System Architecture and Block Diagram

The system follows a simple flow from mechanical input to electrical output:

```mermaid
flowchart LR
    A[Footstep pressure] --> B[Mechanical support plate]
    B --> C[Piezoelectric discs]
    C --> D[Rectifier]
    D --> E[Energy storage capacitor]
    E --> F[Voltage regulator / conditioning]
    F --> G[LED or low-power sensor]
```

<!-- Add a project-specific circuit or block diagram image when available:
![System block diagram](docs/images/system-block-diagram.png)
-->

## 🔋 Energy Conversion Process

1. **Mechanical input:** A person steps on the supported surface.
2. **Transduction:** Pressure deforms the piezoelectric discs, producing electrical pulses.
3. **Rectification:** A rectifier converts the changing-polarity output into a consistent polarity.
4. **Storage:** A capacitor accumulates some of the rectified energy between steps.
5. **Conditioning:** A regulator or other conditioning stage adapts the stored output when required by the load.
6. **Use:** The available energy powers a suitable low-power load, such as an LED or sensor.

Each conversion stage has losses, and the energy available depends on the input force, disc arrangement, mechanical coupling, circuit, and number of steps. Measure the actual prototype before reporting voltage, current, power, or efficiency figures.

## 🏙️ Applications

- Demonstrations and laboratory activities on the piezoelectric effect and energy conversion.
- Small, intermittent indicators such as an LED demonstration.
- Experimental powering of low-power sensors, subject to measured output and storage capacity.
- Research and prototypes for energy-aware flooring in areas with regular foot traffic.
- Educational exhibits about renewable energy and smart infrastructure.

## ✅ Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Uses mechanical energy that would otherwise be dissipated | Output from each step is small and intermittent |
| Produces electricity at the point where pressure is applied | Output varies with the person, step, mounting, and circuit |
| Compact prototype can illustrate the piezoelectric effect | Rectification, storage, and regulation reduce usable energy |
| Can be explored in floors, walkways, or demonstrations | Mechanical durability and user comfort need careful design |
| Encourages local, low-power energy-harvesting experiments | Not a substitute for grid power or a reliable source for high-power loads |

## 🚀 Future Improvements

- Measure and document output voltage, current, stored energy, and load runtime under repeatable test conditions.
- Compare series and parallel disc arrangements and optimize the mechanical force-transfer structure.
- Evaluate a suitable low-loss rectifier and energy-harvesting power-management circuit.
- Add safe over-voltage protection and a clearly specified storage element.
- Test durability over repeated steps and improve the enclosure, wiring, and user safety.
- Add a small display or data logger to record step count and electrical measurements.
- Include verified prototype photographs, a labeled circuit diagram, and a bill of materials with component ratings.

## 🌍 Sustainable Development Goals (SDGs)

This educational prototype connects most directly to the following UN Sustainable Development Goal themes. It is a small-scale demonstration and should not be interpreted as a measured contribution to the goals.

- **SDG 7 – Affordable and Clean Energy:** explores localized energy harvesting and clean-energy awareness.
- **SDG 9 – Industry, Innovation and Infrastructure:** encourages experimentation with energy-aware infrastructure concepts.
- **SDG 11 – Sustainable Cities and Communities:** considers how public spaces might support small energy-harvesting demonstrations.
- **SDG 12 – Responsible Consumption and Production:** promotes investigation of energy otherwise dissipated during everyday activity.
- **SDG 13 – Climate Action:** supports learning and awareness about energy efficiency and renewable technologies.

## 👥 Project Team Members

Team member names and roles were not available in the repository overview. Replace the placeholders with the verified project details.

| Name | Role / contribution |
|---|---|
| *Add team member name* | *Add role or contribution* |
| *Add team member name* | *Add role or contribution* |
| *Add team member name* | *Add role or contribution* |

## 🏫 Institution Details

Institution information was not available in the repository overview. Fill in the verified details before publication.

- **Institution:** *Add institution name*
- **Department / program:** *Add department or program*
- **Course / academic year:** *Add course and year, if applicable*
- **Location:** *Add city and country, if applicable*

## 📄 Project Documentation PDF

The repository includes the elaborated project report:

[📥 View or download the project documentation (PDF)](./Footstep%20Power%20Generation%20Report%20Elaborated%20v2.docx.pdf)

---

<div align="center">

**A small step toward understanding how everyday movement can be converted into useful energy.**

</div>
