# Physical Layout & Structural Parameters

## Pool Car / Pull Rig — Chassis & Structural Specifications

**Branch:** `feature/physical-layout-specs`  
**Parent Document:** [Letter of Intent](docs/letter-of-intent.md)

---

## Overview

This document details the physical layout, chassis design, and structural parameters for the Class 8 Heavy Prime Mover / Custom Road-to-Rail Pull Rig. All specifications are optimized for high-torsion rail loads, off-grid terrain operation, and the integration of sensitive electrical and edge-computing hardware enclosures.

---

## Chassis Reinforcement

Extended heavy-duty frame rails reinforced for high-torsion rail loads and off-grid terrain. Frame rail extensions are constructed from high-strength steel alloy with continuous weld seams at all stress concentration points. Cross-member bracing is added at front and rear bogie attachment zones to distribute lateral forces during rail curve negotiation.

---

## Thermal Barrier Coating

Aerogel thermal insulation lining applied across the following zones:

- **Driver Cab:** Full interior lining to maintain operator comfort across ambient temperature extremes.
- **Engine Compartment Bay:** Aerogel blanket wrap around exhaust headers, turbocharger housings, and firewall panel to reduce thermal soak into adjacent electrical vaults.
- **Auxiliary Electrical Vaults:** Thermal barrier panels installed on all six faces of each enclosure to prevent heat-induced derating of sensitive electronics.

---

## Multi-Axis Kinetic Dampening

Vibration isolation mounts installed beneath all sensitive electrical cabinets to buffer against rail harmonic vibrations. Dampening system specifications:

- **Mount Type:** Multi-axis elastomeric isolators rated for vertical, lateral, and longitudinal load vectors.
- **Isolation Frequency Target:** Attenuate rail harmonic frequency range (5–50 Hz) by a minimum of 20 dB.
- **Cabinet Retention:** Secondary mechanical retainers installed above each isolator stack to prevent cabinet displacement during emergency braking or coupling impact events.

---

## Hardware Enclosure Portals

Dedicated weather-sealed mounting locations for local mesh nodes and diagnostic sensors:

- **IP Rating:** IP68-rated penetration seals on all external cable entry points and hardware portal doors.
- **Portal Placement:** Accessible from ground level on both driver and passenger sides of the vehicle for maintenance access without elevated platforms.
- **Scarab/Beetle Mesh Node Mounts:** Pre-drilled and tapped mounting plates with grounding straps inside each portal for local mesh radio nodes.
- **Scare Diagnostic Sensor Ports:** Sealed conduit pathways routed from each portal to the central PDU and telemetry bus inside the main electrical vault.

---

## Related Branch Documentation

| Topic | Branch |
|-------|--------|
| Letter of Intent & Executive Summary | `copilot/pool-car-pull-rig-docs-specs` |
| Electrical Configuration & Wiring Rules | `feature/electrical-configuration` |
