# Battery and runtime

**Audience:** user. You want to know how long the device lasts, and what to turn down.

## The pack

Two 18650 cells in parallel (1S2P) through an AXP221 PMIC. The kernel exposes the usual
`current_now`, `voltage_now`, `capacity` and `status`, so the draw can be measured rather than
estimated.

Baseline: **about 340 mA at 3.88 V (1.32 W)**, idle, on battery, screen at the lowest readable
brightness. The die cases dominate everything else.

## Per-state draw

Measured in one sweep, one sample per second per phase, with the mean absolute current taken for
each phase (the gauge reports discharge as a negative current — a parser that ignores the sign will
read this table backwards):

| state | current | what it is |
|---|---|---|
| `screen-bright5` | **530 mA** | backlight at 5/5 |
| `screen-bright3` | **398 mA** | backlight 3/5 |
| `screen-bright1` | **348 mA** | backlight 1/5 |
| `screen-off` | **344 mA** | panel blanked — effectively the same as brightness 1 |
| `load-1008` | **374 mA** | one core pegged, `performance` governor at 1.008 GHz |
| `load-408` | **355 mA** | one core pegged, userspace at 408 MHz |
| `idle` | **340 mA** | the baseline above |
| `wifi-off` | **324 mA** | `wlan0` down |

What that says, as deltas against the 340 mA floor:

- **The backlight is the only lever that matters.** Brightness 5 costs about **190 mA (0.74 W)** more
  than brightness 1. Brightness 1 is already ~348 mA, so anything above 3 roughly halves the runtime.
- **Pegging a core** at full clock costs about **34 mA (0.13 W)** — the CPU is not the problem.
- **Wi-Fi** costs about **16 mA (0.06 W)**.
- **The 4G modem was on for the 340 mA floor** and was not cycled off to measure
  it separately. Treat its ~300 mA while powered as coming out of the same budget when it is on.

## Runtime, from the numbers

At 3.88 V:

| pack | capacity | at brightness 3 (398 mA) | at brightness 1 (348 mA) |
|---|---|---|---|
| 2 × 2600 mAh | 5.2 Ah / 20.7 Wh | **13.4 h** | **15.4 h** |
| 2 × 3500 mAh | 7.0 Ah / 25.9 Wh | **16.8 h** | **19.2 h** |

At brightness 5, subtract roughly 35 %.

## The fuel gauge lies

`capacity` went from **81 % to 68 %** during the six-minute sweep — about 2 %/min, which would imply
a 50-minute pack and flatly contradicts 340 mA. The AXP221's gauge is a coulomb counter with a fixed
battery model, and it needs a full cycle to learn the actual pack. Until then, trust the current
measurement and the arithmetic, not the percentage.

To calibrate it, let the device run to cutoff once while logging:

```sh
systemctl start uconsole-battery-log.timer     # not enabled by default
tail -f /var/log/battery-curve.log             # epoch, current, voltage, capacity, status
```

Integrating a full discharge gives the real capacity, which is what the percentage should have been
using. Nothing on the image does this for you.

## Charging

With the supply connected, the AXP221 reports `Charging` and pushes about **1.07 A** into a 3.9 V
pack; userspace only reports it, it does not control the charger. A transition was observed within
one boot: supply online → `Charging` at 4.1954 V; supply removed → `Discharging` at 4.1327 V and
−596 mA; and later, still on the same boot, supply back → `Charging`, 99 %, +719 mA.

## Evidence

- Baseline and the per-state table: one sweep on the lab card on battery, 2026-11-21. Each state
  was held while the gauge was sampled once a second, and the table is the mean of the absolute
  current per state. The deltas and the runtime table are arithmetic on those means (lab notes,
  not published).
- The gauge anomaly: `capacity` read 81 % at the start of that sweep and 68 % at its end, six and
  a half minutes later (lab notes, not published).
- Charge and discharge transitions, with the voltages and currents quoted: a log of one boot on
  the lab card, 2026-11-20, with the supply removed and reconnected by the operator (lab notes,
  not published).
- 1.07 A charging: read from the same gauge with the supply connected, 2026-11-21 (lab notes, not
  published).
- The battery logger and its log format: `uconsole-battery-log.timer` and the script it runs, in
  the overlay the image is built from. It is installed and disabled; the image builder's
  `parts/units.sh` lists it among the units that must stay off.

## Not verified

- **True pack capacity.** No full discharge has been logged, so the percentage is uncalibrated and
  the runtime table is arithmetic from measured current, not an endurance test.
- Runtime at brightness 3 and 1 has not been measured end-to-end; only the current has.
- Cell health, low-battery cutoff behaviour, and whether the device shuts down cleanly at cutoff.
- Charger behaviour with a weak supply, and temperature effects. No thermal measurements exist.
