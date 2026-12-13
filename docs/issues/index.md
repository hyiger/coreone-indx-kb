---
title:        Issues
confidence:   unknown
updated:      2026-12-13
author:       hyiger
printer:      unknown
toolhead:     unknown
hotend:       unknown
nozzle:       unknown
firmware:     unknown
sources:      []
superseded_by:
---

# Issues

Known faults on the INDX, what causes them, and what has actually fixed them.

Pages here lead with the **mechanism** rather than the fix. That is deliberate:
several INDX faults look alike from the outside and have completely different
causes, and a reader who understands why a symptom happens can tell their fault
apart from the one that merely resembles it.

## How to read a page here

Check the `confidence` field before acting. A `provisional` page is one person's
experience written down so the next person recognizes it — not a procedure.

Where a page withholds a number behind a `TODO(verify)` marker, that is intentional.
Thresholds, temperatures, dimensions and deadlines are verified against hardware or
against the vendor before they are published here, because a wrong one costs the
reader a part, a print, or a warranty window.

## Start with the symptom

**The machine damages the print, or itself**

- [Toolhead collides with finished parts](complete-individual-objects-collision.md) —
  slicing with *Complete individual objects* with more than one tool in use can drive the
  head through parts it has already finished. Open and unfixed on Prusa's toolchangers
  since March 2025. Turn the feature off.

**The printer disagrees with reality about which tool is where**

- [Phantom tools, "tool not detected" and park failures](tool-detection-ringdown-decay.md)
  — a tool that isn't there is reported present, a tool that is there is reported
  missing, or a tool that parked correctly is reported still attached.
- [Tool unlocks or ejects from the head](tool-unlocks-or-ejects.md)
  — the tool physically comes loose, often on the retraction after a filament load;
  one owner traced it to a defective gear in the lock. Also covers the reverse, a tool
  that stays locked in the head at its dock.

**Probing or calibration fails**

- [Probing fails or nozzle never touches the bed](loadcell-emi-noise.md) —
  electrical interference in the loadcell signal makes the printer believe it has
  touched down while the nozzle is still well clear.
- [Tool offset calibration error codes](../codes.md) — which step of the
  calibration failed, for each code, and how to read it from the serial log: through
  firmware 7.0.1 every failure shows 36130, and 8.0.0 adds 36144, 36145 and 36146 for some
  of them. Start here for any tool offset calibration failure.
- [Tool offset calibration fails](offset-sensor-board-failure.md) — the contactless
  offset sensor returns no samples, so calibration has nothing to work with. Usually
  the sensor board.
- [Tool offset calibration fails with a clean nozzle and nothing loaded](tool-offset-bed-z-alignment.md)
  — the bed is out of alignment in Z and gives way under the nozzle during the Z
  touch. Run Z Alignment Calibration before suspecting the board. *Single source.*
- [Dock calibration rejects some or all docks](dock-calibration-rejects-docks.md)
  — the measured docks fall outside the window the firmware expects. Which docks fail,
  and in which direction, points to the cause; docks all off by the same amount in Y
  usually mean the belt-type setting does not match the belts.
- [Input shaper calibration stops with "Measurement failed"](input-shaper-measurement-failed.md)
  — the first axis measurement fails right after the accelerometer calibrates, mostly on
  6.9.x; for one owner the accelerometer calibration itself now fails. Check the belt-type
  setting; no cause found yet. *Single source.*
- [Oozing spoils bed probing and tool calibration](oozing-during-probing-and-calibration.md)
  — material where the machine is trying to take a measurement. Start by cleaning the
  offset sensor window.

**Defects appear on the printed part**

- [Blobs dragged into the print — nozzle wiper and purge](stringing-and-wiper-calibration.md)
  — material carried out of the purge area at tool changes. Largely addressed by
  firmware 6.9.0, which automated the wiper alignment that used to be done by hand.
- [Diagonal banding across print walls](diagonal-banding.md) — a regular pattern that
  reverses with perimeter direction. There is a two-print test that tells you whether
  it is the extruder or the motion system, before you open a support case.

**Nozzles and the filament path**

- [Nozzle hardness and abrasive filaments](nozzle-hardness.md) — the shipped nozzles
  are not hardened in the conventional sense. What that means for filled filaments,
  and the vendor's remediation offer.
- [Unload and eject failures](filament-guide-bore-unload-failure.md) — printing works
  but unloading fails. *Single source — read the caveat before acting.*
- [Slicer profiles are missing for some nozzle sizes and materials](missing-slicer-profiles.md) —
  the slicer offers the INDX four nozzle variants, so any other size cannot be selected
  at all, and most materials have presets for one of the four only. Worth knowing before
  buying nozzles, or taking store credit for them.

**Process**

- [Who to contact](support-and-warranty-path.md) — diagnosis and replacement parts
  come from two different companies, and sending your problem to the wrong one is the
  most common way owners lose weeks.

## Arrived here with an error code?

The `361xx` block is the toolchanger family. These are the codes that map onto a page:

| Code | On screen | Page |
|---|---|---|
| `36121` `36122` | Unknown nozzle | [Nozzle hardness](nozzle-hardness.md) |
| `36123` | Occupied dock | [Tool detection](tool-detection-ringdown-decay.md) |
| `36124` | Tool lost | [Tool detection](tool-detection-ringdown-decay.md) |
| `36125` | Tool pickup failed | [Tool detection](tool-detection-ringdown-decay.md) |
| `36127` | Tool park failed | [Tool detection](tool-detection-ringdown-decay.md) |
| `36128` | Retry tool park | [Tool detection](tool-detection-ringdown-decay.md) |
| `36130` | Tool offset failed | [Error codes](../codes.md#stock-firmware) to find which step failed, then [tool offset calibration](offset-sensor-board-failure.md), or [bed alignment](tool-offset-bed-z-alignment.md) with a clean nozzle and nothing loaded |
| `36144` `36145` `36146` | Sensor Not Found / Sensor Failure / Tool Not Picked Up (stock firmware 8.0.0 and later) | [Error codes](../codes.md#stock-800) |
| `36190` to `36197` | The step of tool offset calibration that failed | [Error codes](../codes.md) |
| `36135` | Toolchanger error | [Tool detection](tool-detection-ringdown-decay.md) |
| `36136` | Calibrate dock from menu | [Dock calibration](dock-calibration-rejects-docks.md) |
| `36202` | Hotend preheat error | [Tool detection](tool-detection-ringdown-decay.md) |
| `36526` `36527` `36528` | Loadcell measure failed / bad configuration / timeout | [Loadcell noise](loadcell-emi-noise.md) |

Prusa publishes an article for every code, linked from each page. Around 104 distinct
INDX codes exist; the ones above are those this knowledge base has something to add to.
For anything else, Prusa's own article is the better answer. The exception is 36190 to
36197: they exist only in the builds of hyiger/Prusa-Firmware-Buddy on Prusa's 6.9.2,
up to 6.9.2-hy.5, and the QR code on those screens links to this knowledge base. Later
builds of that fork, 9.1.0-hy.1 among them, show Prusa's own codes instead.

## Three faults that look alike

Probing and calibration failures are the ones people misdiagnose most, because three
unrelated causes present through the same two error paths. The quickest discriminators:

| What you see | Likely page |
|---|---|
| Probing stops with the nozzle **visibly** nowhere near the sheet | [Loadcell noise](loadcell-emi-noise.md) |
| Bed probing is fine, but **tool offset calibration** fails | [Offset sensor](offset-sensor-board-failure.md) |
| Tool offset calibration fails on a **clean, unloaded** machine, on a different tool each run | [Bed alignment](tool-offset-bed-z-alignment.md) |
| Material is building on the nozzle, deposits left on the sheet | [Oozing](oozing-during-probing-and-calibration.md) |
| Failures follow a **firmware update** rather than appearing gradually | [Tool detection](tool-detection-ringdown-decay.md) |

Chasing the wrong one of these costs days, which is why each page opens by saying how
to tell it apart from its neighbors.
