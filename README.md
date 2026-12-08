# Dual Battery Isolator Calculator

Size dual-battery isolators, wire gauges and dual fuses for 12V and 24V systems using SAE J1127 and ABYC E-11 voltage-drop and ampacity rules.

Free tool: https://theyieldgrid.com/dual-battery-isolator-calculator/

## 1. 120 A alternator, 15 ft run, dedicated cable

Rules from the tool: isolator tier = alternator × 1.25 (tiers 80, 100, 120, 140, 160, 200, 250, 500 A); circuit length = 2 × one-way run for a dedicated negative cable; voltage drop = I × (length / 1000) × r; target ≤ 3% (ABYC/SAE).

- Isolator: 120 × 1.25 = 150 A → 160 A tier.
- Circuit length: 2 × 15 = 30 ft.
- 2/0 AWG (r = 0.0967 Ω/1000 ft, cabin ampacity 330 A): drop = 120 × (30 / 1000) × 0.0967 = 0.35 V → 2.90% ✓ (1/0 AWG gives 3.66% — fails the 3% limit).
- Dual fuses: 120 × 1.25 = 150 A → 150 A × 2.

Result: 160 A isolator, 2/0 AWG wire, 150 A dual fuses, 0.35 V drop (2.90%).

## 2. 100 A alternator, 10 ft run, chassis ground, engine bay

- Isolator: 100 × 1.25 = 125 A → 140 A tier.
- Circuit length: 10 + 1.5 = 11.5 ft (chassis ground adds 1.5 ft).
- 4 AWG (r = 0.308 Ω/1000 ft, engine-bay ampacity 131.2 A after the 0.82 derating): drop = 100 × (11.5 / 1000) × 0.308 = 0.35 V → 2.95% ✓ (6 AWG fails: 4.70% drop and only 98.4 A engine-bay ampacity).
- Dual fuses: 100 × 1.25 = 125 A → 125 A × 2.

Result: 140 A isolator, 4 AWG wire, 125 A dual fuses, 0.35 V drop (2.95%).

## Try it

Run your own alternator, distance and routing through the calculator for the exact figure:

https://theyieldgrid.com/dual-battery-isolator-calculator/
