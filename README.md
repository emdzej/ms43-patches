# MS43 patches

Calibration patches for the Siemens MS43 engine ECU (BMW M54), packaged as TunerPro XDF files with
XDFPATCH entries. Each patch stores both the stock and the new bytes, so it can be applied to and reverted
from a stock image one group at a time.

This repository contains **no firmware images**. Bring your own stock image of the matching software
version.

## Patches

| Software | Patch | Gearbox | What it does | Status |
|---|---|---|---|---|
| 430069 | [Gentle start + response + efficiency v1](430069/MS43_430069_GentleStart_Response_v1.md) | Manual | Smoother pull-away in 1st/reverse, more direct pedal in 3rd–5th and after shifts, earlier overrun fuel cut | Not tested on a car |

## How to use

1. Read the ECU and keep the backup somewhere safe. Check its software version: a patch only fits the
   version in its folder name.
2. Open the stock image and the patch's `.xdf` in [PROBE](https://probe.bimmerz.app) → Tune (or
   TunerPro). Apply the patch groups you want.
3. Flash with checksum correction on. In PROBE: Tune → **Flash this image**, keep **Correct the
   checksums first** ticked. From the command line:
   `probe nfs directmode write -i tuned.bin -m calibration --calculate-checksum`.

Each patch's own page lists the exact addresses, stock and new values, and how to revert.

## Disclaimer

These patches change how the engine is controlled. They are provided as-is, without warranty. Flashing an
ECU can leave the car undrivable, and changes to engine calibration may affect emissions compliance and
roadworthiness where you live. You flash at your own risk.

## License

The patches and documentation in this repository are licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [LICENSE](LICENSE)): you may share and
adapt them, including commercially, as long as you credit the author and release adapted versions under
the same licence.

Each XDF also stores the stock calibration bytes it replaces, so a patch can be reverted. Those stock
values belong to their original rights holders (Siemens/BMW) and are not covered by this licence.

---

Designed and built in Poland by [Michał Jaskólski](https://emdzej.pl)
