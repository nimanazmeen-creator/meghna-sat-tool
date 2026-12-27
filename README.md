README.md
# Meghna-Sat 1: Night-Shift Collision Avoidance Decision-Support Tool

**Track A: Working Prototype** | Built for **3rd BSCF National Astronomy Camp**

## Overview
A lightweight, operator-focused decision-support web tool designed to help night-shift satellite operators quickly evaluate Conjunction Data Messages (CDMs) for **Meghna-Sat 1** and decide whether to execute an immediate avoidance burn or wait for updated radar tracking.

## Decision Logic
1. **Risk Assessment:** Evaluates Collision Probability (Pc), Miss Distance, and Position Uncertainty against safety thresholds (Pc > 0.0001).
2. **Timing & Resource Check:** Compares the **Next Radar Update** against the **Burn Upload Deadline**, while factoring in remaining fuel (18%) and upcoming critical tasks (e.g., coastal flood-mapping over Southern Bangladesh).
3. **Actionable Output:** Classifies risk (Low / Moderate / High) and outputs clear next checks rather than raw telemetry alone.

## Sample Case Tested: CDM-2026-884
- **Inputs:** Miss Distance = 420 m, Pc = 0.00085, Fuel = 18%, Next Radar Update = 300 min (5h), Burn Upload Deadline = 720–840 min (12–14h).
- **System Output:** MODERATE RISK: PREP & WAIT FOR FRESH RADAR — Advises calculating a standby burn trajectory and re-running the tool after the 5-hour radar update to avoid wasting scarce fuel before the scheduled flood-mapping pass.

## Key Assumptions & Limitations
- Assumes static orbital covariance between radar updates and simplified burn fuel cost (~2 months lifespan reduction per maneuver).
- Does not ingest live Space-Track.org TLE feeds; requires manual parameter entry by the operator.
