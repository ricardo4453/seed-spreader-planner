# Seed Spreader Planner

A browser simulation of phase 1 software for an autonomous seed-spreading cart: lawn boundary, coverage passes, RTK GPS, VESC wheel drive and safety stops, shown in 3D.

**Live demo:** https://ricardo4453.github.io/seed-spreader-planner/

## What it shows

- **Any lawn:** three sample lawns, or record your own boundary by clicking its corners. Add trees and flower beds as keep-out zones.
- **Coverage planning:** parallel passes clipped to the boundary and around obstacles. You set spread width, overlap, direction and seed rate; "Best" picks the direction with the fewest turns.
- **Run estimates:** area (m² and ft²), passes, path length, run time, seed needed, hopper refills.
- **Driving:** pivot turns at the end of each pass, spinner only on while spreading, seed trail painted on the lawn.
- **Safety:** e-stop latch, sonar stop for unmapped obstacles ("Person walks by"), half speed on RTK float near trees, park when the hopper is empty.
- **RC manual mode:** stands in for the FlySky SWA switch. Drive with arrow keys or WASD; back in auto, the cart returns to where it left the plan.
- **Telemetry:** RTK status, 48 V battery, left and right VESC rpm and current, three sonar distances, hopper level.
- **Waypoints:** "Copy waypoints" exports the plan as JSON for the ESP32.

## Target hardware (phase 1)

ESP32-S3 SIM7670G (4G for NTRIP corrections) · u-blox ZED-F9P RTK GPS · VESC per wheel, 48 V BLDC · FlySky FS-i6X + FS-iA6B (iBUS) · 3× JSN-SR04T ultrasonic · buzzer, status light, hardware e-stop. RPLIDAR C1 and a camera come in phase 2.

## Run locally

It's a single file, `index.html`. Open it in a browser. Three.js loads from jsDelivr.
