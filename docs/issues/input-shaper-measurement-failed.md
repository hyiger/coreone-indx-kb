---
title:        Input shaper calibration stops with "Measurement failed"
confidence:   provisional
updated:      2026-12-28
author:       hyiger
printer:      Core One / Core One+ with INDX; early reports mostly Founders Edition, several later ones Core One+ Gen 2
toolhead:     INDX (one report is an 8-tool head; the rest do not say)
hotend:       unknown
nozzle:       unknown
firmware:     6.9.0 and 6.9.1-beta; one report also on 6.6.3, and an update from another reporter on 6.9.2, 6.9.1 and 6.6.3; two reports on 9.1.0, one saying 7.0.1 and 8.0.x worked; calibration and accelerometer code unchanged from 6.9.2 through 8.0.0 (source-checked); 9.1.0 accelerometer-axis fix from Prusa's notes, source not read; later reports on 9.1.0 and 9.2.0; 9.2.1-alpha fix from Prusa's notes, source not read
sources:
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5436
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.6.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.6.3
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.0...v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/factory_reset/factory_reset.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/factory_reset/factory_reset.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/gui/screen/screen_factory_reset.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/persistent_stores/store_instances/config_store/store_definition.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/persistent_stores/store_instances/config_store/store_definition.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/printer_variant/coreone.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/gui/MItem_hardware.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.6.3/src/persistent_stores/store_instances/config_store/store_definition.hpp
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/coreone-with-mmu-upgrade-to-indx/
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v7.0.0...v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/AddMarlin.cmake
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/accelerometer_remote.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/a738685d8ddafbe135315874988ef5dcbf047e81
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.1-alpha
superseded_by:
---

# Input shaper calibration stops with "Measurement failed"

!!! warning "Prusa has a fix in an alpha release, not yet in a stable one"
    Prusa's notes for
    [9.2.1-alpha](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.1-alpha),
    a pre-release published on 18 December 2026, blame the test the firmware applies to
    the recorded data: it was strict enough to throw out sound readings, which ended the
    run with "Measurement failed.", above all on XL and INDX machines. They say it is
    fixed. The check now only confirms that the accelerometer moved with the measured
    axis. The same release raises the highest resonance frequency the calibration
    accepts, saying some INDX units resonate above the old limit, and stops strong
    vibrations being cut off in the measurement. The stable
    [9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0) notes
    do not list any of this.

    Because Prusa says the result can now differ from an earlier run's, anyone relying
    on old results may want to calibrate again. Every owner report here still comes from
    a single GitHub issue, so the page stays `provisional`.

!!! note "Firmware 9.1.0 corrects the accelerometer's axes, and the failure is still reported on it"
    Prusa's [9.1.0 notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0),
    released on 3 December 2026, list a fix for the Input Shaper and Phase Stepping
    calibrations measuring along the wrong axes. The accelerometer in the INDX head
    is mounted differently from the Nextruder's, the notes say, and the firmware had
    read it as if it were a Nextruder's, so both calibrations measured along the wrong
    directions. Prusa asks owners to run both calibrations again after updating,
    because the earlier results came from the wrong axes. The notes do not mention
    "Measurement failed" or #5436, so they do not say that this was the cause of the
    failure described here.

    Two owners have since reported the failure on 9.1.0 in #5436. One has a Gen 2 INDX
    with the **1.5GT Belts** setting on and a gantry squareness check that passes; their
    calibration sometimes stops after measuring X and sometimes near the end of Y, it
    worked once after they adjusted the belts, and they attached a log. The other has
    no Gen 2 upgrade and the setting off, and says the calibration had worked again on
    7.0.1 and 8.0.x and stopped working on 9.1.0. That second account is the first
    report of any kind from 7.0.1 or 8.0.x, and it disagrees with the reading below
    that nothing changed for the INDX in those releases; the page records both and
    does not pick one. Both owners are in the same issue as every earlier report, so
    the tier stays `provisional`. This page has not read the 9.1.0 source.

    Two more Core One+ Gen 2 owners with 8-tool heads have since reported the failure
    on 9.1.0 in the same issue, both near the end of a measurement.

## Summary

On INDX printers running firmware 6.9.0 or the 6.9.1 beta, the Input Shaper
calibration can stop at its first measurement with "Measurement failed." even though the
accelerometer has just calibrated without complaint. Prusa's fix is in the 9.2.1 alpha
described above, and the issue was still open on 28 December 2026. Before that, nothing
in the 6.9.1 release notes addressed it, 6.9.2, released on
7 October 2026, changes only the printer's filament presets, and the notes for
[7.0.0](https://help.prusa3d.com/downloads/core-one-indx), published on 15 October 2026,
do not mention input shaping or the accelerometer, and neither do those for 7.0.1. The
detailed GitHub notes for
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0), which
reached Prusa's downloads page on 22 October, do list a fix for an accelerometer that
stops working until a restart, which made the Input Shaper calibration fail, but tag it for the MK4 family and the
Core One models without the INDX, and the source bears that out: the fix is in
code the INDX firmware does not build, see below. The source of 7.0.0 and 8.0.0, now
public, leaves the INDX's calibration and accelerometer code as it was in 6.9.2. The
only report since 6.9.2 came out is an update from an owner who had reported on the
beta: since they flashed 6.9.2 the calibration fails one step earlier, at the
accelerometer, and it still did after going back to 6.9.1. Several owners now report the
failure on 9.1.0, the release whose notes list an accelerometer fix for the INDX; see
the note above, which also covers later reports. A Prusa developer's
first check was the **1.5GT Belts** setting, which must match the belts actually on the
printer. Going back to firmware 6.6.3 got the calibration working for two owners, though
one of them now finds it failing there too. A
third saw it fail on 6.6.3 as well, and only got it through after also resetting
"Common Misconfigurations".

## Detail

### What owners see

The sequence is the same in each detailed report: the accelerometer calibration
completes, then the first axis measurement — X, where the axis is named — fails with
"Measurement failed." Phase stepping calibration still works on the one printer where
it was mentioned. One owner's later update describes a change: on 6.9.2, and after
going back to 6.9.1, the accelerometer calibration itself fails, and on 6.6.3 the
accelerometer calibrates again but the calibration still fails after the X axis
measurement.

[GitHub #5436](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5436) was opened
by a Founders Edition owner on 6.9.0 who said the failure began with the new firmware
and that reflashing 6.6.3 made it go away. Others followed:

- one owner with no further detail;
- an owner on 6.9.1-beta, with the printer set to Core One+ and the 1.5GT Belts option
  off, for whom going back to 6.6.3 also fixed it at first. Their update after flashing
  6.9.2 is the one described above. They suspect the INDX toolhead firmware, because
  the new failure stayed when they went back to 6.9.1;
- a Founders Edition owner for whom it failed on 6.6.3, 6.9.0 and 6.9.1-beta alike,
  although 6.6.3 had calibrated fine a month earlier. They had unloaded filament, let
  the printer cool, retensioned the belts, checked that the gantry was square, and ruled
  out vibration from outside;
- most recently among new reporters, an owner of an 8-tool Founders Edition with the
  Gen 2 upgrade and its 1.5GT belts.

### Where the reports disagree

The opener and the owner on 6.9.1-beta both said reflashing 6.6.3 cured it, but the
owner on 6.9.1-beta has since found the calibration failing after the X axis
measurement on 6.6.3 as well. The
owner who retensioned the belts, whose printer had calibrated on 6.6.3 a month before,
says it failed on 6.6.3 too. That owner later got it working by flashing 6.6.3 again
**and** resetting "Common Misconfigurations", so for them it is not known which of the
two did it. Two owners have now seen a printer that once calibrated on 6.6.3 stop doing
so there. This page records every account and does not pick one.

Between the 6.9.1 and 6.9.2 tags the only code changes on the INDX are the filament
presets, so if that printer ran the stable 6.9.1 before 6.9.2, 6.9.2 brought no change
that a return to 6.9.1 could have kept. The owner's earlier report was on the beta,
though, and the stable 6.9.1 is the beta plus
[15 further commits](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1),
among them changes to the toolchanger code, to homing and to the calibration results
the printer stores. Which firmware the printer ran between the two reports, and what
changed on it, is not known.

"Common Misconfigurations" is one of the items on the printer's **Factory Reset**
screen (`Settings > System > Factory Reset`), and the "Fix Common Misconfigurations"
preset there resets that item and keeps every other one, the hardware configuration
included, so the belt setting survives it. The firmware source describes what the
preset clears as experimental settings and similar tweaks that may cause trouble. In
practice it clears stored overrides such as the X/Y steps per millimeter, motor currents
and microstepping, and it also returns homing sensitivity and the PID values to their
defaults. Whether that reset alone clears the failure on 6.9.x, without a downgrade, has
not been reported.

### What Prusa has said

A Prusa developer pointed out that 6.9 is the first firmware with support for 1.5GT
belts. If that option is switched on for a printer that does not have those belts, the
motion is scaled for the wrong belt, which they said could spoil the measurement. The
two owners who answered had it switched off, and neither said they had 1.5GT belts, so
that does not explain their failures. The developer then asked for a log: turn on
`Settings > System > Save Logs To File`, run the calibration until it fails, and turn
logging off again before removing the USB drive, so the file is written out completely.
Two owners attached logs, and Prusa said it is tracking the problem internally.

In mid-December the developer said on #5436 that a possible fix had been found and would
reach a beta release rather than the next stable one, and two days later linked
9.2.1-alpha and asked for logs, whether the calibration passes or fails. They also said
that after the accelerometer is connected the printer sometimes needs the calibration
restarted, or a full power cycle, and that this is a known bug or possibly a hardware
problem.

Neither the 6.9.1 release notes nor the titles of the commits between 6.9.0 and 6.9.1
mention input shaping or the accelerometer. The only input shaper source file that
changed between the two tags is a small refactor of how filter names are looked up.
On the INDX, 6.9.2 changes nothing but the PVA and BVOH filament presets, which the
6.9.1 notes had announced and which that release left out. 6.9.2 touches no input
shaper or accelerometer code. The notes for 7.0.0 and 7.0.1 do not mention input
shaping or the accelerometer either.

The detailed GitHub notes for
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0) do. They
list a fix for an accelerometer that, after a communication error under heavy load,
stayed unusable until a restart, so that the Input Shaper and Phase Stepping
calibrations failed. That matches the symptom here, but the notes tag it for the MK4
family and the Core One models without the INDX, and the source agrees. The
[firmware's build options](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake)
give those printers an accelerometer wired straight to the main board, while the INDX
printers read theirs through the INDX head board. The
[commits behind the fix](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/a738685d8ddafbe135315874988ef5dcbf047e81)
rework the driver for the directly wired accelerometer, which the INDX firmware
[does not build](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/AddMarlin.cmake);
one of them also adjusts interrupt priorities on the main board that the INDX shares,
for the sake of that same accelerometer. So the fix as described does not reach the
INDX. On the INDX side, the calibration itself, the
[code that reads the accelerometer through the head board](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/accelerometer_remote.cpp)
and the head board's own accelerometer handling are unchanged from 6.9.2 in
[7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v7.0.0), 7.0.1
and [8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v7.0.0...v8.0.0),
apart from a code cleanup in the input shaper menu. Other parts of the main board's
communication with the head board did change, and this page has not traced whether any
of them touches the accelerometer's data on its way.

Earlier, Prusa's notes for 6.6.0, the first INDX firmware, listed occasional errors in
the Input Shaper and Phase Stepping calibrations as a known issue, which a restart and
a second attempt would usually clear. The notes for 6.6.3, 6.9.0 and 6.9.1 do not
repeat it, and nobody in #5436 says whether they tried a restart.

### Reports on 9.2.0 and the alpha

These are individual accounts in the same issue, and they do not all agree.

- One Core One+ Gen 2 owner still got the failure after updating to stable 9.2.0, and
  says going back to 8.0.3 let the calibration complete.
- Another, who had reported the failure on 9.1.0, writes that it passed after updating
  to 9.2.0 and that this solved it. The 9.2.0 notes list no input shaper change, and
  this page cannot say why the two differ.
- A third installed the alpha on a Core One+ Gen 2 and the calibration went through.
  Hours later, with the accelerometer reconnected and logging on, it failed with
  "Measurement failed" once; after that came one "accelerometer not connected" error
  following a power-off, then a normal pass. Prusa took the result as the alpha having
  helped.

## What to do

**Consider the 9.2.1 alpha.** It is the release Prusa says fixes the failure, but it is a
pre-release: the fix has one owner test reported above, and it was not clean. If you use
it, attach a log to #5436, which Prusa asked for.

**Restart after connecting the accelerometer.** Prusa says the printer sometimes needs
the calibration restarted, or a full power cycle, before it sees the accelerometer.

**Check the belt setting.** The **1.5GT Belts** item in the printer's hardware
settings has to match the belts on the machine: on for 1.5GT belts, off for the
original ones. Looking costs nothing, and it is the one check Prusa has named.

Do not assume it is right. Two owners, in separate forum threads, found that after
flashing the INDX firmware the printer had assumed the Gen 2 belts were fitted. For
[one](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/coreone-with-mmu-upgrade-to-indx/)
that was correct. The
[other](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/)
had not yet fitted the Gen 2 parts, and dock calibration then failed; see
[dock calibration rejects some or all docks](dock-calibration-rejects-docks.md) and the
[assembly notes](../reference/assembly-notes.md). This issue's opener, who had come
from 6.6.3, found the option off. Prusa's firmware source fits both: the stored default
is off, but a first run, or a factory reset that clears the hardware configuration,
applies the Gen 2 variant and switches it on. That flashing the INDX firmware counts as
a first run is inferred, not confirmed. By the same reading, a printer updated in place
from 6.6.3, which had no belt setting at all, keeps it off even if Gen 2 belts have been
fitted since. That too is an inference from the source; the Gen 2 owner, who has
those belts, did not say how theirs is set.

Change the setting only once you know which belts are fitted; the
[dock calibration](dock-calibration-rejects-docks.md) page describes telling them apart
by counting teeth. The printer warns when you change it, and Prusa's source shows that
the change resets the homing, belt-tuning, gantry-squareness and X/Y self-test results.
So restart if asked, and rerun the calibrations from the start before trying input
shaper again. If it was already right, leave it.

**Restart and try again.** It costs nothing, and it was Prusa's advice for the input
shaper errors listed as a known issue in 6.6.0. `provisional` — nobody has reported
whether it helps with this failure on 6.9.x.

**Capture a log and add it to #5436** rather than opening a new issue, following the
logging steps above. Say which belts you have and which printer the firmware thinks it
is.

**If you try the Common Misconfigurations reset**, use only the Fix Common
Misconfigurations preset and leave every other item on Keep. It cannot be undone, and it
discards the overrides and tuned values listed above. Do not use Full Reset, the hard
reset at the bottom of the list, or any selection that resets HW Configuration: those
bring back the first-run Gen 2 default, belt setting included, which on a printer with
the original belts creates the mismatch the developer warned about. From 6.9.0 on,
resetting HW Configuration also clears the stored calibrations, so all of them have to
be run again.
The 7.0.0 notes list that as a fix first shipped in 6.9.0, and the 6.9.1 source pairs
the two. Check the 1.5GT Belts item again after any reset.

**Weigh a downgrade carefully.** Going back to 6.6.3 worked for two owners with the
1.5GT option off, though one of them later found it failing there too, and not for a
third until they also reset Common Misconfigurations. One owner on 9.2.0 reports that
8.0.3 worked for them.
Going back to 6.6.3 also gives up what came later, including the 6.9.1 homing fix and gantry squareness
wizard. On a Gen 2 printer, or any printer with 1.5GT belts, it is likely no option at
all: Prusa released 6.6.3 for the Core One INDX and the Core One+ INDX, and support for
the Gen 2 hardware and the 1.5GT belts begins with 6.9.0. So 6.6.3 would run those
belts at the original belts' steps per millimeter: the same kind of mismatch the
developer warned about, in the other direction. That is an inference from the release
notes and the firmware source; nobody has reported trying it.

## Verification

`provisional` — one GitHub issue, plus Prusa's own account of a cause in the 9.2.1-alpha
notes. That is the vendor's statement about a pre-release; its source was not read and no
test was run for this page. Rechecked on 28 December 2026: the issue was open, with the
reports on 9.1.0, 9.2.0 and the alpha described above.

On the earlier evidence: several owners describe the same failure in that one issue, but
reports gathered in one place are not independent confirmation. One of the five adds
nothing beyond agreeing, and two (the opener and the Gen 2 owner) give little detail;
the Gen 2 owner does not say how their 1.5GT Belts setting is set. The disagreement over
whether 6.6.3 alone fixes it is unresolved, and one of the two owners it fixed has since
reported it failing there. That owner's update is the only report on 6.9.2 or on a
return to 6.9.1, and it describes the failure moving to the accelerometer calibration.
Nobody has reported a failure on 7.0.0, 7.0.1 or 8.0.0, and one owner on 9.1.0 says the
calibration worked on 7.0.1 and 8.0.x.

The two reports about the belt setting in the assembly notes concern the setting and
dock calibration; neither reported this failure. The two forum threads in the sources
are cited only for those belt-setting reports. No forum thread among those collected
for this site reports the failure.

**First-party.** The Factory Reset presets, what the Common Misconfigurations item
covers, the belt setting's stored default, the Gen 2 variant applied on a first run and
after a hardware-configuration reset, and what changing the belt setting resets all come
from Prusa's firmware source at the 6.9.1 tag, and are unchanged for the INDX at the
8.0.0 tag apart from how the reset screen is drawn; that 6.6.3 has no belt setting comes
from the source at that tag. That 6.9.2 changes only the filament presets comes from
[comparing its tag with 6.9.1's](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2),
and what the stable 6.9.1 adds to the beta from comparing those two tags.
That a hardware-configuration reset also clears the calibrations is in the
[7.0.0 notes](https://help.prusa3d.com/downloads/core-one-indx), marked as first shipped
in 6.9.0, and in the 6.9.1 source. The warning shown when the belt setting changes is
the printer's own. The known issue
with input shaper calibration errors is from Prusa's 6.6.0 release notes. The 8.0.0
accelerometer fix and its tags are from the detailed 8.0.0 notes; that it does not
reach the INDX, and that the INDX's calibration and accelerometer code is unchanged
from 6.9.2 through 8.0.0, come from the build options and from comparing the tags. That
is what the code says, not a test on a printer. The 9.1.0 axis fix is from Prusa's
9.1.0 notes alone; its source was not read for this page.

What would move this forward: the fix reaching a stable release, more owner results from
it, or a report in a separate thread or issue.

## Related

- [Dock calibration rejects some or all docks](dock-calibration-rejects-docks.md) — the
  same belt setting; how to tell which belts you have and what changing it resets
- [Who to contact](support-and-warranty-path.md) — if a downgrade is not an option and
  the issue stays open
- [Assembly notes](../reference/assembly-notes.md) — the hardware configuration screen
  after the first flash, including the belt setting
