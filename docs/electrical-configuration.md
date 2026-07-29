# Electrical Configuration & Wiring Rules

## Pool Car / Pull Rig — Electrical Systems Specifications

**Branch:** `feature/electrical-configuration`  
**Parent Document:** [Letter of Intent](letter-of-intent.md)

---

## Overview

This document defines the electrical architecture, wiring isolation rules, and power distribution strategy for the Class 8 Heavy Prime Mover / Custom Road-to-Rail Pull Rig. All electrical systems are designed to support high-security, air-gapped, and off-grid operational requirements while maintaining full compatibility with connected modular data center car units.

---

## Wiring & Isolation Rules

### Zero-Trust Hardwired Lines
All core control, sensor, and brake signaling pathways use heavy-shielded, twisted-pair cabling to prevent RF signal leakage or external wireless interference. Cable routing is physically separated from high-voltage power runs using dedicated conduit trays with continuous metallic shield bonding to chassis ground.

### Faraday & Transient Protection
Heavy transient voltage surge suppression (TVSS) installed between the primary alternator/generator output and the auxiliary electronics bus. Protection specifications:

- **Suppressor Type:** Multi-stage MOV + gas discharge tube hybrid TVSS modules.
- **Clamping Voltage:** Selected to protect sensitive electronics rated at 24 VDC and 48 VDC bus levels.
- **Faraday Shield Enclosures:** All telemetry and communications sub-assemblies housed in continuous welded steel enclosures bonded to vehicle chassis ground plane.

---

## Dedicated Power Distribution Unit (PDU)

Separates vehicle operational power from clean instrument power across two isolated buses:

| Bus | Load Type | Typical Loads |
|-----|-----------|---------------|
| **Vehicle Operational Bus** | Lights, creep drive, hydraulics | Headlights, tail lights, hydraulic pump motors, creep drive controllers |
| **Clean Instrument Bus** | Telemetry, sensor arrays, communication nodes | GPS/IMU modules, brake sensor arrays, Scarab/Beetle mesh nodes, Scare diagnostic sensors |

- **Bus Isolation Method:** Galvanically isolated DC-DC converters with common-mode choke filtering on the clean instrument bus input.
- **Overcurrent Protection:** Individual branch circuit breakers on both buses with remote-trip capability from the operator console.

---

## Air-Gapped Telemetry Channel

Physical disconnection switches installed on diagnostic ports to lock down memory and state persistence logs when operating in off-grid or high-security zones:

- **Switch Type:** Keyed rotary disconnect switches accessible from the operator cab and from an external maintenance panel.
- **Isolated Ports:** All OBD/CAN diagnostic ports, telemetry uplink ports, and sensor data bus interfaces are routed through the disconnect switch array before reaching external connectors.
- **State at Rest:** Default position is disconnected (open circuit) to enforce air-gap when the vehicle is unattended or in secure mode.
- **Log Persistence:** When disconnected, all onboard logs are written only to local encrypted storage with no outbound path until the operator re-engages the telemetry switch.

---

## Related Branch Documentation

| Topic | Branch |
|-------|--------|
| Letter of Intent & Executive Summary | `copilot/pool-car-pull-rig-docs-specs` |
| Physical Layout & Structural Parameters | `feature/physical-layout-specs` |
