# MS43 430069 – gentle start + response + efficiency (v1)

Calibration-only tune for the Siemens MS43, software **430069**, M54B25, **manual gearbox**.
Patch file: `MS43_430069_GentleStart_Response_v1.xdf` (six independent patches, 17 entries, 401 bytes,
all inside the calibration area `0x70000–0x7FFFF`). No program code is changed.

**Status: not tested on a car.** The patched image has valid checksums after correction and boots to the
main loop in ms43-emu exactly like stock. The behaviour of the changed maps themselves was not exercised.

## Goals

1. Smoother pull-away in 1st and reverse (less stalling, less rev dip, gentler pedal).
2. More direct pedal in 3rd–5th and after shifts.
3. A little less fuel on overrun.

There is no power change. The stock RON98 ignition map already equals the firmware's own optimum-torque
reference across the cruise and load range, so the only "power" lever is fuel: run 98 RON so the ECU
stays on that map (the RON91 map is 4–10° retarded at mid and high load).

## How to apply

1. Start from a **stock 430069** 512 KB image. The patch does not fit older software such as
   430066 (its maps are shifted by a few bytes), so update the ECU to 430069 first.
2. In PROBE → Tune (https://probe.bimmerz.app), open the image and this XDF. Each patch shows *virgin* on a
   stock image. Apply the ones you want; each can be reverted on its own.
3. Flash with checksum correction (only the calibration CRC at `0x73FE0` changes; PROBE shows the
   before → after value and refuses to write if it can't make every checksum valid):
   - Web: Tune → **Flash this image** → *Direct DS2*, keep **Correct the checksums first** ticked. In Flash
     itself, an image dropped into the Write step is checked too, with **Correct the checksums before
     writing** on by default.
   - CLI, first time (ECU on older software, so the program changes too):
     `probe nfs directmode write -i tuned.bin -m full --calculate-checksum`
   - CLI, later tune revisions (ECU already on 430069): `-m calibration` instead of `-m full`.
   To fix the file itself instead: `probe nfs checksum -f tuned.bin --rewrite`.
4. Drive one patch group at a time if you want to judge each change.

## The six patches

### 1. Gentle start – drive-off support (main fix for pulling away)

| Item | Address | Stock | New |
|---|---|---|---|
| `ip_n_sp_add_cs__toil` idle bump with clutch pressed, by oil temp 65/70/80/90/120/140 °C | `0x7B620` | 0 / 0 / 15 / 25 / 40 / 50 rpm | 80 / 80 / 80 / 90 / 100 / 100 rpm |
| `c_n_sp_inc_cs` ramp rate of that bump | `0x70C23` | 0.375 rpm/10 ms | 1.5 rpm/10 ms |
| `ip_iga_cs_is__toil` ignition torque reserve, two coldest points | `0x76E19` | 0 / −2.25° | −3 / −3.75° |
| `ip_isapwm_pvs_add_low_n` anti-stall idle valve, 120 rpm under target | `0x7A75C` | 2 % | 5 % |
| `ip_tps_sp_pvs_add_low_n` anti-stall throttle, 120 rpm under target | `0x7E5FC` | 1.75° | 4° |

Effect: more torque in hand at the bite point, cold or warm, and the rev dip is caught earlier.
Cost: idle is 80–100 rpm higher whenever the clutch pedal is down. Depends on a working clutch switch.

### 2. Pedal factor – gentle 1st/reverse, direct in higher gears

`ip_pvs_fac_gen_mt` @ `0x77E0F`. Rows are vehicle speed, columns are rpm per km/h (120 ≈ 1st and
reverse, 66 ≈ 2nd, 46 ≈ 3rd, 32 ≈ 4th/5th). The factor scales the pedal below 25° and blends to 1.0 by
50°, so full-throttle behaviour is unchanged (confirmed in the disassembly, function `0x0BC5BA`).

| km/h | Stock (32 / 46 / 66 / 120) | New (32 / 46 / 66 / 120) |
|---|---|---|
| 10 | 0.83 / 0.80 / 0.74 / 0.74 | 0.86 / 0.82 / 0.72 / 0.64 |
| 20 | 0.83 / 0.80 / 0.75 / 0.75 | 0.87 / 0.83 / 0.73 / 0.65 |
| 100 | 0.88 / 0.84 / 0.79 / 0.77 | 0.95 / 0.93 / 0.88 / 0.80 |
| 140 | 0.90 / 0.86 / 0.80 / 0.79 | 0.97 / 0.95 / 0.90 / 0.80 |

Cost: slightly more pedal travel needed when reversing uphill. If 1st feels dead, raise the 120 column
toward 0.70.

### 3. Shifts

| Item | Address | Stock | New |
|---|---|---|---|
| `ip_pvs_fac_shift` post-shift pedal factor, 100 km/h row | `0x77E2F` | 0.80 / 0.80 / 0.90 / 1.0 | 0.90 / 0.90 / 0.95 / 1.0 |
| same, 140 km/h row | | 0.90 / 0.90 / 0.95 / 1.0 | 0.95 / 0.95 / 0.97 / 1.0 |
| `lc_dhp_ltc` disable throttle dashpot with clutch pressed in overrun | `0x70E00` | 0 | 1 |

Low-speed rows are left stock so town shifts stay soft. `lc_dhp_ltc` should reduce rev hang between
gears; its meaning comes from the XDF description, not from the code.

### 4. Tip-in ramp

Pedal slew limit on gentle pedal applications between about 6° and 30° pedal
(`ip_pvs_cor_rpl_lgrd_1..5` @ `0x7B8BE`, `0x7B906`, `0x7B94E`, `0x7B996`, `0x7B9DE`).

- 1st gear, 700–2100 rpm: 0.32 / 0.40 / 0.55 → 0.24 / 0.30 / 0.45 °PVS per 10 ms (slower, smoother).
- Gears 2–5, 2100 rpm and up: every cell × 1.5, capped at 3.0 (quicker response).

A fast stab on the pedal bypasses this limiter in stock and still does.

### 5. EXPERIMENTAL – anti-jerk in 1st gear

`id_t_dly_iga_aj_mt` @ `0x75E33`, gear 1: 2000 ms → 120 ms (the automatic's value). On the manual the
stock value looks like it disables ignition anti-jerk in 1st. This is inferred from the table name only.
Apply it last and revert it if 1st feels flat on tip-in.

### 6. Efficiency – earlier overrun fuel cut in 3rd–5th

`ip_t_puc_deacc_3..5` @ `0x7C460`, `0x7C490`, `0x7C4C0`: delay before fuel cut halved with a 0.35 s
floor (0.64–1.3 s → 0.35–0.65 s). Gears 1–2 stay stock to keep lift-off smooth. Expect a small saving,
low single-digit percent at best, and engine braking that starts a touch sooner.

## Deliberately left alone

- Ignition, VANOS, full-load enrichment, catalyst-protection maps: already optimal or protective.
- Thermostat map: already 102 °C at part load. Make sure the thermostat hardware reaches it.
- Catalyst heating and secondary air: emissions functions.
- Monitoring maps (`*_mon`, `*_mon2`): untouched. Pedal factors stay at or below 1.0, which the ECU
  itself applies above 50° pedal, so no monitoring fault is expected, but this was not verified.

## Revert

Revert any patch in PROBE → Tune (each entry carries the stock bytes), or reflash the stock 430069 image.

---

Designed and built in Poland by [Michał Jaskólski](https://emdzej.pl)
