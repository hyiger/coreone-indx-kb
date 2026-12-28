---
title:        Annotated start, layer and toolchange G-code
confidence:   measured
updated:      2026-12-28
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       unknown
nozzle:       unknown
firmware:     7.0.1+16905
sources:
  - https://github.com/prusa3d/Prusa-Firmware-Buddy
  - https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112
  - https://reprap.org/wiki/G-code
  - https://docs.duet3d.com/User_manual/Reference/Gcodes
  - https://blog.prusa3d.com/better-prints-easier-use-prusa-xl-core-one-l-and-core-one-gen-2-our-big-product-update_137539/
  - https://github.com/SimplyPrint/slicer-profiles-db
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5508
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/GCode/GCodeProcessor.cpp
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/PlaceholderParser.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/config/M200-M205.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/G750.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/control/T.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/libslic3r/PrintConfig.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE.h
  - https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-printer-coreone-indx.yaml
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/temperature/M104_M109.cpp
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/Extruder.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5676
superseded_by:
---

# Annotated start, layer and toolchange G-code

!!! info "This is the stock profile, reproduced verbatim"
    Everything below is Prusa's own PrusaSlicer profile for the Core One INDX, as shipped
    in profile bundle 2.5.20 — not a customization. If your slicer has that bundle, this
    is what you already have, before you change anything.

    That is the reason to read it. The values are the shipped defaults rather than
    anyone's tuning, so understanding what each block does tells you what your machine
    is actually doing on every print, and gives you a baseline to diff your own changes
    against.

    The command behavior is verified against the Prusa firmware source. The profile
    itself changes between bundles, so check the bundle in your slicer against the one
    named here.

!!! warning "Bundle 2.5.20, which declares firmware 7.0.1"
    The blocks on this page are those of Prusa's profile bundle 2.5.20, committed on
    16 December 2026
    ([file](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini),
    [changelog](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx)).
    Its `M115` line declares firmware 7.0.1. If the profile in your slicer differs from
    what is shown here, yours is the current one.

    The command annotations were checked against the public firmware source up to 8.0.0.
    Prusa has released later firmware,
    [9.1.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0) and
    [9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0) among
    it, and the annotations have not been re-checked against anything after 8.0.0.

    The same bundle carries a second copy of these blocks for the Core One L INDX, not
    identical to this one; this page covers the Core One's. The PrusaSlicer 3.0 alphas
    carry a copy of the INDX profile of their own
    ([printer file](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-printer-coreone-indx.yaml)),
    which this page does not follow.

## What this is

Five blocks, covering the whole print lifecycle:

| Block | Runs | Does |
|---|---|---|
| Start | Once, before the print | Preflight checks, homing, tool calibration, heat soak, mesh bed leveling, clean and prime |
| Before layer change | Every layer | Resets the extruder, tapers acceleration with height |
| After layer change | Every layer | Dock fan control, on layers 1 and 3 only |
| Tool change | Every tool change | Park, swap, purge or wipe, resume |
| End | Once, at the end | Cool down, park, disable |

They are not independent. The start block sets globals the other four read, and one
line at the very end of the start block silently changes what the *first* tool change
does. That coupling is called out where it happens.

The blocks also read settings kept elsewhere in the bundle. An INDX filament preset can
carry a retraction length and an extra restart length of its own for a tool change, and
the start and tool change blocks use both. Those are settings, and this page does not
reproduce them.

The INDX printer profile also sets `used_filament_compensation`, a multiplier on the
filament use the slicer reports, as length, volume, weight and cost, that leaves the
extrusion moves alone
([PrusaSlicer 2.9.7 source](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/libslic3r/PrintConfig.cpp)).
The firmware source accounts for it. There the INDX extruder's default steps per
millimeter are set on purpose below the figure at which it feeds exactly the length it
is told to, a "normalised flow", in the source's own words, that the firmware corrects
for in its own service moves
([configuration source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE.h)).
The multiplier is the ratio of those two figures, rounded, so it brings the slicer's
tally into line with what the extruder actually feeds. That is read from the bundle and
the source, not weighed off a spool, and the value is not reproduced here.

## Start G-code

### Globals and the probe temperature

```gcode
{
global retract_toolchange = 8;
global tool_init = (0,0,0,0,0,0,0,0);
global used_tools = 0 ;
global low_temp_types = "PLA|PVA|BVOH|FLEX|TPU|TPE|PVB";
}

; number of used tools
{if is_extruder_used[0]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[1]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[2]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[3]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[4]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[5]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[6]}{used_tools = used_tools + 1}{endif}
{if is_extruder_used[7]}{used_tools = used_tools + 1}{endif}

{local probe_temp = "" + ((filament_notes[initial_tool]=~/.*MBL160.*/) ? 160 : (filament_notes[initial_tool]=~/.*HT_MBL10.*/) ? (first_layer_temperature[initial_tool] - 10) : (filament_type[initial_tool] == "PC" or filament_type[initial_tool] == "PA") ? (first_layer_temperature[initial_tool] - 55) : (filament_type[initial_tool] == "FLEX") ? 170 : (filament_type[initial_tool]=~/.*PET.*/) ? 170 : 170) + "";}
```

None of this emits G-code. It runs in the slicer and sets up state the rest of the
profile reads.

**The four globals** persist across every block in the print, which is the only reason
the layer and toolchange blocks can see them:

- `retract_toolchange` — extra retraction used when parking a tool, referenced later by
  `G27 R` and by the deretract length on the way back in.
- `tool_init` — an eight-slot array, one per tool, all starting at zero. A tool's slot
  flips to `1` the first time it has been cleaned and primed. The tool change block
  branches on this; see the coupling note at the end of the start block.
- `used_tools` — a count, built by the eight lines that follow. The after-layer-change
  block gates its whole dock-fan section on `used_tools > 1`, so a single-tool print
  skips it entirely.
- `low_temp_types` — a regex alternation of the materials treated as low-temperature.
  Defined here, used only in the after-layer-change block. **If you remove this line,
  that block breaks** with an undefined variable, which is not obvious from reading
  either block on its own.

**The probe temperature** is a chain of conditionals picking the nozzle temperature the
machine will hold while probing the bed. It reads, in order: a filament-note override,
a second note-based override relative to first-layer temperature, a lower temperature
for PC and PA, a fixed value for FLEX, a fixed value for anything PET-ish, and finally a
default. The `"" + ... + ""` wrapper coerces the result to a string so it can be
substituted into `M109` later.

The interesting part is *why* it exists: probing wants the nozzle hot enough not to be
dimensionally odd, but cool enough not to ooze onto the sheet while the loadcell is
trying to read contact. Oozing during probing is a known failure mode — see
[oozing spoils bed probing](../issues/oozing-during-probing-and-calibration.md). In
November one owner printing a soft TPU reported lowering the FLEX probing temperature in
their own copy of this line, because blobs were making bed probing slow or making it fail
([forum thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/)).
That is one owner's change, so provisional, and their value is not reproduced here.

### Preflight checks

```gcode
M862.3 P "COREONEINDX" ; printer model check
M862.5 P2 ; g-code level check
M862.6 P"Input shaper" ; FW feature check
M862.6 P"INDX lock" ; FW feature check
M115 U7.0.1+16905

M591 S0 ; disable stuck detection

M555 X{(min(print_bed_max[0], first_layer_print_min[0] + 32) - 32)} Y{(max(0, first_layer_print_min[1]) - 4)} W{((min(print_bed_max[0], max(first_layer_print_min[0] + 32, first_layer_print_max[0])))) - ((min(print_bed_max[0], first_layer_print_min[0] + 32) - 32))} H{((first_layer_print_max[1])) - ((max(0, first_layer_print_min[1]) - 4))}

; inform about nozzle diameter
{if (is_extruder_used[0])}M862.1 T0 P{nozzle_diameter[0]} A{(filament_abrasive[0] ? 1 : 0)} F{(nozzle_high_flow[0] ? 1 : 0)}{endif}
{if (is_extruder_used[1])}M862.1 T1 P{nozzle_diameter[1]} A{(filament_abrasive[1] ? 1 : 0)} F{(nozzle_high_flow[1] ? 1 : 0)}{endif}
{if (is_extruder_used[2])}M862.1 T2 P{nozzle_diameter[2]} A{(filament_abrasive[2] ? 1 : 0)} F{(nozzle_high_flow[2] ? 1 : 0)}{endif}
{if (is_extruder_used[3])}M862.1 T3 P{nozzle_diameter[3]} A{(filament_abrasive[3] ? 1 : 0)} F{(nozzle_high_flow[3] ? 1 : 0)}{endif}
{if (is_extruder_used[4])}M862.1 T4 P{nozzle_diameter[4]} A{(filament_abrasive[4] ? 1 : 0)} F{(nozzle_high_flow[4] ? 1 : 0)}{endif}
{if (is_extruder_used[5])}M862.1 T5 P{nozzle_diameter[5]} A{(filament_abrasive[5] ? 1 : 0)} F{(nozzle_high_flow[5] ? 1 : 0)}{endif}
{if (is_extruder_used[6])}M862.1 T6 P{nozzle_diameter[6]} A{(filament_abrasive[6] ? 1 : 0)} F{(nozzle_high_flow[6] ? 1 : 0)}{endif}
{if (is_extruder_used[7])}M862.1 T7 P{nozzle_diameter[7]} A{(filament_abrasive[7] ? 1 : 0)} F{(nozzle_high_flow[7] ? 1 : 0)}{endif}

G90 ; use absolute coordinates
M83 ; extruder relative mode
```

The `M862.x` family are compatibility gates. They compare what the file expects against
what the machine actually is, and stop the print rather than let it fail expensively
later:

- `M862.3 P"COREONEINDX"` — printer model. Sliced for the wrong machine, this is where
  it stops.
- `M862.5 P2` — G-code dialect level.
- `M862.6 P"<feature>"` — a named firmware feature must be present. Two are required
  here: input shaping, and the INDX lock.
- `M862.1` — per-tool nozzle declaration, repeated once per used tool: `T` the tool,
  `P` its diameter, `A` whether the assigned filament is abrasive, `F` whether the
  nozzle is high-flow. This is what lets the firmware object when an abrasive filament
  is about to be run through a nozzle not marked as suitable for it — see
  [nozzle hardness](../issues/nozzle-hardness.md) for why that flag matters on this
  machine.

`M115 U…` declares the firmware version the file was generated for, here 7.0.1.

`M591 S0` disables the filament stuck-detection feature for the print. That detection
works by reading extrusion back-pressure through the load cell — the same sensor Prusa
has said will calibrate pressure advance in a future firmware. Why the INDX profile
switches it off at print start is not established.

`M555` declares the print area, derived from the first layer's bounding box with margin.
The firmware uses it to know which part of the bed matters — most visibly, it is what
mesh bed leveling probes rather than probing the whole sheet.

`G90` / `M83` set absolute positioning for motion and relative for the extruder. Every
`E` value after this point is a delta, not a target.

### Homing, tool preparation and calibration

```gcode
M140 S{first_layer_bed_temperature[initial_tool]} ; set bed temp

{if chamber_minimal_temperature[initial_tool] == 0}
  M141 S{chamber_temperature[initial_tool]} ; set nominal chamber temp
{endif}

; Home XY
G28 XY

; Pick tool for Z homing
{if is_extruder_used[0]}T0 S1 L2 D0
{elsif is_extruder_used[1]}T1 S1 L2 D0
{elsif is_extruder_used[2]}T2 S1 L2 D0
{elsif is_extruder_used[3]}T3 S1 L2 D0
{elsif is_extruder_used[4]}T4 S1 L2 D0
{elsif is_extruder_used[5]}T5 S1 L2 D0
{elsif is_extruder_used[6]}T6 S1 L2 D0
{elsif is_extruder_used[7]}T7 S1 L2 D0
{endif}

M104 S120

; Home Z
G28 Z

G0 Z40 F10000
M190 R{first_layer_bed_temperature[initial_tool]} ; wait for bed temp
; try picking tools used in print
G1 F10000
```

Bed and chamber setpoints go out first so heating overlaps everything that follows.
`M140` and `M141` set targets without waiting; `M190` later is the one that blocks.

The chamber line is conditional. If the filament declares a *minimum* chamber
temperature it is skipped here, because a dedicated chamber-soak section further down
handles that case instead.

`G28 XY` homes the two axes that do not need a tool fitted. Z homing does, because Z is
found by touching the nozzle to the bed — so a tool is picked first. The `elsif` chain
picks the lowest-numbered used tool, whichever that is.

`M104 S120` sets a modest nozzle target before Z homing. Warm enough that any residue on
the tip is soft rather than a hard lump under the probe, cool enough not to ooze while
the machine works.

After homing, `G0 Z40` drops the bed clear and `M190 R…` waits for the bed to reach
temperature. This is the longest single wait in the whole startup.

```gcode
{local perimeter_flow_rate = 1.0 * (external_perimeter_speed > 0 ? external_perimeter_speed : (perimeter_speed > 0 ? perimeter_speed : 100)) * (layer_height * (external_perimeter_extrusion_width - layer_height) + 3.14159 * (layer_height/2) * (layer_height/2))}

{if (is_extruder_used[0] and filament_type[0] != "FLEX")}M574 S0 V35 T{temperature[0]} F{ (filament_max_volumetric_speed[0] > 0 ? min(perimeter_flow_rate, filament_max_volumetric_speed[0]) : perimeter_flow_rate ) / (3.14159 / 4 * filament_diameter[0] * filament_diameter[0]) }{endif}
```

*(repeated once per tool, `S0` through `S7` — only the first is shown here)*

`perimeter_flow_rate` is computed once and reused by all eight lines. It is the
volumetric flow implied by the external perimeter settings: speed multiplied by the
cross-sectional area of an extrusion, modeled as a rectangle with semicircular ends.
The fallback chain means it degrades to perimeter speed, then to a constant, rather
than producing zero if a speed is unset.

Each `M574` line then converts that volumetric figure into a linear filament feedrate by
dividing by the filament's cross-sectional area, capped by the material's maximum
volumetric speed where one is set. FLEX is excluded.

Note the unit. Every input above is in mm per second, so `F` is emitted in mm per second
of filament. A Marlin `F` is always mm per minute. Whatever consumes this is not using
the standard feedrate convention, which is further sign that `M574` is a custom command
carrying its own.

!!! note "M574 has no handler in published firmware — and probably not finished"
    No Prusa firmware whose source is published, the INDX's up to 8.0.0 included, has a
    handler for `M574`. The printer logs `Unknown command:`, answers `ok`, and carries
    on: eight ignored lines per print, one per used non-FLEX tool. Nothing breaks. That
    is derived from the firmware source — no capture from a real machine appears to
    exist publicly, and Prusa develops privately, so it establishes that the firmware
    **you run** ignores it if that is 8.0.0 or earlier, not that no handler exists
    anywhere. None of the 7.0.0, 7.0.1 and 8.0.0 source trees mentions `M574` or `M573`
    anywhere, by a plain-text search of each tag in which `M572` turns up in many files.

    There is no commit to find either. The line ships out-of-band in Prusa's vendor
    profile bundle, first appearing in
    [PrusaResearch 2.5.0](https://files.prusa3d.com/?latest=slicer-profiles&lng=en) on
    26 June 2026. It is INDX-exclusive. A sibling
    `M573 R` — a literal bare flag, not an unrendered placeholder — sits directly beneath
    `M572` in the filament start G-code and is equally absent from the firmware.

    On 13 August 2026 Prusa
    [announced](https://blog.prusa3d.com/better-prints-easier-use-prusa-xl-core-one-l-and-core-one-gen-2-our-big-product-update_137539/)
    a flow-dependent pressure advance model whose parameters the **load cell measures
    before every print**, plus extrusion-aware acceleration limits. No release date, no
    firmware version, and **no G-code named**. `M574` carries per tool a temperature and
    the external-perimeter extrusion rate — not the print's peak — which is the shape of
    input that work would need, and the profiles predate the announcement by seven weeks.
    **No source connects the two**, and the payload fits the acceleration-limit half at
    least as well as the calibration half.

    Firmware 8.0.0 has a filament acceleration limit, enabled by default, but its
    [release notes](https://help.prusa3d.com/downloads/core-one-indx) give it as
    `M204 F`, not `M574`, and tie it neither to the announcement nor to `M574`. Its
    source goes further: the limit is one value for the whole machine, set only by
    `M204 F` and otherwise held at a compiled-in default, so it takes none of the
    per-tool values the `M574` lines carry (see the prime section below). It is the same
    kind of thing as the announcement's extrusion-aware acceleration limits, but neither
    its notes nor its source says it is that work. Bundle 2.5.20 carries the eight
    `M574` lines.

    One practical warning: `M574` means endstop configuration in RepRap and
    RepRapFirmware, so almost everything a search returns describes a Duet.

    TODO(verify): what `M574` and `M573 R` are for, and what `S`, `V`, `T` and `F` mean.
    `S` as a tool index and `T` as a temperature are inferred from the call site — hold
    that loosely, since Marlin's own convention is the reverse. The fixed `V35` has no
    established meaning and is deliberately not guessed at.

```gcode
G427 R2 P3 ; Calibrate all used and mapped tools

T{initial_tool} S1 L0 D0
```

`G427` runs the full tool offset calibration for every mapped tool: it works out which
physical tools the print needs, calibrates each in XYZ, and writes the results to
runtime variables and EEPROM. If the firmware has no record of which tools the print
uses, `G427` falls back to calibrating every enabled tool
([firmware source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp)).
One open feature request says this is the case for prints a
host such as OctoPrint sends over USB or serial, so even a print that uses one tool
calibrates them all
([#5508](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5508)). A later bug report
describes the same over OctoPrint on 9.1.0
([#5676](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5676)).

The [9.2.0 notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0)
also move the cleaning inside this step: at print start the main clean now comes before
the cool-down, and only a brief wipe follows it. That is from the notes, not from the
source.

Its two parameters are both about accuracy. `R` is millimeters of random jitter applied
to X and Y while Z-probing each tool, which stops every probe landing on exactly the
same spot. `P` is how many Z probes to take per point and average. So `R2 P3` means
jitter by two, average three.

When one tool's steps fail, the firmware repeats that tool only and does not restart the
whole pass. Three such failures get a screen of their own, a tool not picked (36146), a
sensor not found (36144) and a sensor failure (36145); the rest, cleaning and sheet-probe
failures among them, share the generic 36130 screen
([notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0),
[source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp),
[stock 8.0.0 screens](../codes.md#stock-800)).

This is the step that fails on machines with a bad offset sensor — see
[tool offset calibration fails](../issues/offset-sensor-board-failure.md).

`T{initial_tool} S1 L0 D0` then picks the tool the print actually starts with.

### Chamber soak, heat soak and mesh bed leveling

```gcode
{if chamber_minimal_temperature[initial_tool] != 0}
  ; Min chamber temp section
  M104 S0
  M140 S115 ; set bed temp for chamber heating
  G1 Z10 F720 ; set bed position
  G1 X242 Y0 F4800 ; set print head position
  M191 S{chamber_minimal_temperature[initial_tool]} ; wait for minimal chamber temp
  M141 S{chamber_temperature[initial_tool]} ; set nominal chamber temp
  M140 S{first_layer_bed_temperature[initial_tool]} ; set bed temp
{endif}

{if first_layer_bed_temperature[initial_tool] <= 60}M106 S70{endif}
G0 Z40 F10000
M104 S{if is_nil(idle_temperature[initial_tool])}100{else}{idle_temperature[initial_tool]}{endif}
M190 R{first_layer_bed_temperature[initial_tool]} ; wait for bed temp
M107

G29 G ; absorb heat

M109 R{probe_temp} ; wait for temp
```

The chamber section is the counterpart to the conditional near the top: it only runs for
filaments that declare a minimum chamber temperature. The technique is to drive the bed
hot and park the head low and to one side, using the bed as a chamber heater, then wait
on `M191` for the chamber to come up before restoring the real bed target.

Outside that, a cool bed target gets some part-cooling fan to help it settle, the nozzle
drops to an idle temperature while waiting, and `M107` turns the fan off before probing.

`G29 G` is a heat-soak step — it holds while the machine comes to thermal equilibrium,
which matters because probing a cold frame and printing on a hot one gives different
answers.

`M109 R{probe_temp}` then brings the nozzle to the probing temperature worked out at the
very top of the file, and waits for it in either direction. With `S` the firmware waits
only while the nozzle is heating; with `R` it also waits for a nozzle that is hotter
than the target to cool down to it
([`M109` source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/temperature/M104_M109.cpp)).

```gcode
;
; MBL
;
M84 E ; turn off E motor
G29 P1 ; invalidate mbl & probe print area
;G29 P1 X150 Y0 W100 H20 C ; probe near purge place
G29 P3.2 ; interpolate mbl probes
G29 P3.13 ; extrapolate mbl outside probe area
G29 A ; activate mbl

G0 Z1 ; add Z clearance

M569 S0 E ; set spreadcycle mode for extruder
G92 E0 ; reset extruder position
```

Mesh bed leveling, in stages. `M84 E` de-energizes the extruder motor first so it
cannot creep and disturb a reading. `G29 P1` throws away any existing mesh and probes
the print area — the area declared by `M555` earlier. `P3.2` interpolates between the
probed points, `P3.13` extrapolates the mesh outward past the probed region so travel
outside the print area still has a defined Z, and `G29 A` activates the result. If the
probing finds the bed too uneven, the firmware runs its Z-axis alignment once on its own
and probes again, and asks you only if that fails
([`G29` source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp)),
so `G29 P1` can include a Z alignment.

The commented-out line is an alternative that probes near the purge area instead.

`M569 S0 E` puts the extruder driver into spreadcycle rather than stealthchop — less
quiet, more predictable torque, which is what you want for an extruder rather than a
gantry axis.

### Clean and prime the initial tool

```gcode
;-------Clean and prime initial tool------
{
local speed_tc = min(travel_speed, 350.0) * 60;
local deretract_length = 1.6;
local target_temp = first_layer_temperature[initial_tool];
local eject_temp = max(160,target_temp - 60);
local filament_area = 3.14 * filament_diameter[initial_tool] * filament_diameter[initial_tool] / 4.0;
local purge_mm = 12 / filament_area;
local purge_speed_fast = 60.0 * min(6,max(1.5,0.6*filament_max_volumetric_speed[initial_tool]/filament_area));
local purge_speed_slow = 60.0 * min(3,max(1.5,0.3*filament_max_volumetric_speed[initial_tool]/filament_area));
local tc_deretract_speed = 60.0 * min(20,max(5,deretract_speed[initial_tool]));
}

{if filament_flush_speed[initial_tool] > 0}
  {purge_speed_fast = 60.0 * min(10,max(1,filament_flush_speed[initial_tool]))}
  {purge_speed_slow = 60.0 * min(10,max(1,filament_flush_speed[initial_tool] / 2))}
{endif}

{if filament_type[initial_tool]=="FLEX"}
  {tc_deretract_speed = 60*10}
{endif}

M83
G1 F{speed_tc}
M204 S7000
M104 S{eject_temp+15}
G12 S90 ; enter cleaner
M109 C{eject_temp} ; Skip residency
M104 S{target_temp + 5}
G12 S30 ; eject poop
M106 S{255 / 100 * max_fan_speed[initial_tool]}
M906 P1 ; Set extruder current
M109 C{target_temp}
M104 S{target_temp}
G1 E{deretract_length} F{tc_deretract_speed}

G91 ; use relative coordinates
M83 ; extruder relative mode
M572 S0.0 ; Disable PressureAdvance

;FLUSH_START
G1 X-0.2 E{0.15 * purge_mm} F{0.20 / (0.15 * purge_mm) * purge_speed_slow}
G1 X0.40 E{0.30 * purge_mm} F{0.40 / (0.30 * purge_mm) * purge_speed_slow}
G1 Y-0.5 E{0.10 * purge_mm} F{0.50 / (0.10 * purge_mm) * purge_speed_slow}
G1 Y-0.5 E{0.10 * purge_mm} F{0.50 / (0.10 * purge_mm) * purge_speed_fast}
G1 X-0.4 E{0.20 * purge_mm} F{0.40 / (0.20 * purge_mm) * purge_speed_fast}
G1 Y1.00 E{0.18 * purge_mm} F{1.00 / (0.18 * purge_mm) * purge_speed_fast}
G1 X0.20 E{0.05 * purge_mm} F{0.20 / (0.05 * purge_mm) * purge_speed_fast}
G1 Y0.20 E{0.02 * purge_mm} F{0.20 / (0.02 * purge_mm) * purge_speed_slow}
;FLUSH_END

M400
M906 P0 ; Revert extruder current
G1 Y0 E-{retract_length[initial_tool]} F{retract_speed[initial_tool] * 60}
{e_retracted[initial_tool] = retract_length[initial_tool]}
{e_restart_extra[initial_tool] = retract_restart_extra_toolchange[initial_tool]}
G1 Y5 F{speed_tc}

{tool_init[initial_tool] = 1}
G90 ; use absolute coordinates
M83 ; extruder relative mode
G12 S91 ; Exit cleaning station
G0 Z1.2 ; Lift
G4 S0
M221 S100 ; set flow to 100%
```

This section deliberately mirrors the tool change block, so the first tool starts the
print in the same state a swapped-in tool would.

Two overrides follow the locals: a filament with a flush speed of its own replaces both
computed purge speeds, and FLEX gets a deretract speed of its own.

**The cleaning station** is driven by `G12` with a sub-code. `S90` enters it, `S30`
ejects the accumulated purge material, `S91` exits. Everything between `S90` and `S91`
happens with the head parked at the station rather than over the bed.

**The two-stage temperature approach** is the part worth copying, with one catch for
flexible filament, described under the tool change block. `eject_temp` is set
well below the print temperature. The nozzle is brought *down* to that before ejecting,
because material that has cooled somewhat detaches from the tip as a solid pellet rather
than stringing. Only after the eject does it come up to printing temperature.

`M109 C` rather than `M109 S` is what makes this practical. The `C` form waits for the
temperature to be reached but skips the residency period a normal `M109 S` enforces, so
each of these waits costs seconds rather than tens of seconds. The profile's own comment
says exactly that.

**`M906 P1` … `M906 P0`** raises the extruder motor current for the purge and puts it
back afterwards, because pushing a large volume quickly asks more of the motor than
printing does.

**The flush pattern** is eight short moves in X and Y, each extruding a stated fraction
of `purge_mm`. The feedrates are computed rather than fixed: each is *distance ÷ extrusion
÷ speed*, which keeps the head's linear speed matched to the extrusion so the purge lays
down consistently instead of stretching or bunching. The pattern alternates direction to
break the strand up.

`M572 S0.0` disables pressure advance for the purge — its whole purpose is to smooth
transitions, which is unwanted when you are deliberately pushing a fixed volume.

`M400` waits for the move queue to drain before the current is reverted, so the change
does not land mid-move.

After the flush the block retracts by the tool's retract length, and the two lines
after it tell the slicer where that leaves the filament. `e_retracted` and
`e_restart_extra` are variables PrusaSlicer reads back after a custom G-code block: the
first is the length now retracted, the second an extra length to push out with the next
deretract, here the filament's extra restart length for a tool change. The slicer's next
deretract pushes out their sum
([PrusaSlicer 2.9.8 source](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/Extruder.cpp)),
so the print's first deretract undoes this retract and adds that extra.

`M204 S7000` sets the acceleration for the section. The firmware has a second limit that
the profile never sets. `M204 F` caps how fast the filament feed may accelerate during
printing moves, those in which the extruder moves together with X and Y, so that pressure
advance is not asked for abrupt changes in extruder speed
([8.0.0 notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0),
[handler](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/config/M200-M205.cpp)).
Where a move would exceed it, the
[planner](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp)
lowers the acceleration of that whole move, and the cornering speed at junctions beside
extrusion, not the extruder's alone; travel without extrusion is untouched. It is a
single value for the whole machine, not one per tool, with a default compiled into the
firmware. `F0` turns it off, a bare `M204` reports it, and per the notes it returns to
the default at restart. The profile's own `M204` lines set only `S`, which leaves `F`
alone, and nothing in the bundle's INDX profiles issues `M204 F`, so on the stock profile
the firmware's default holds for the whole print. One owner has asked for a switch for
it in the printer's settings
([#5592](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592)): on a hand-made
large-nozzle profile, they say, it makes their prints substantially longer, and they
would rather not re-slice all their files to add an `M204 F` line.

TODO(verify): the default `M204 F` value on the INDX; the 8.0.0 GitHub notes and the
source both state it, and it is withheld here until checked on hardware.

!!! important "The last interesting line is `{tool_init[initial_tool] = 1}`"
    That marks the starting tool as already cleaned and primed. Nothing in this block
    uses it — the tool change block does, and it changes behavior in two ways.

    A tool whose `tool_init` is still `0` gets a fixed deretract length instead of the
    computed one, and is forced down the purge-station path **even if a wipe tower is
    configured**. That is deliberate: a tool that has never been primed needs a proper
    purge, and a wipe tower is not the place to do it.

    So this single assignment is the difference between the first tool change behaving
    like a normal one and behaving like a first-time initialization. If you rewrite this
    section, carry that line across.

## Before layer change

```gcode
;BEFORE_LAYER_CHANGE
G92 E0.0
;[layer_z]
{if layer_z > 150}
M201 X{interpolate_table(layer_z, (0,7000), (150,7000), (200,4500), (270,2000))} Y{interpolate_table(layer_z, (0,7000), (150,7000), (200,4500), (270,2000))}
{endif}
```

`G92 E0.0` resets the extruder's position counter each layer, keeping the numbers small.

The rest is the most interesting idea in the profile: **acceleration is reduced as the
print gets taller**. `interpolate_table` takes the current layer height and interpolates
between the given points, so X and Y acceleration stays flat up to a threshold and then
falls away steadily toward the top of the build volume.

The reasoning is mechanical. A tall part is a lever — the taller it gets, the more a
given acceleration deflects the top of it, and the more the machine's own frame flexes.
Reducing acceleration with height trades print time for accuracy exactly where the
trade is worth making, and leaves short prints untouched.

The `{if layer_z > 150}` guard means nothing is emitted at all below the flat region, so
a short print carries no extra G-code.

This connects to a wider community view that stock accelerations on this machine sit
high for its motors, and to
[diagonal banding](../issues/diagonal-banding.md), where extrusion and motion artifacts
have to be told apart.

## After layer change

```gcode
;AFTER_LAYER_CHANGE
;[layer_z]

; dock fan control
{if layer_num == 1 or layer_num == 3}
  M106 P6 S0 ; dock fan off (baseline)
  {if used_tools > 1}
    ;PET-family (PET/PETG/*-CF...)/CPE/PCTG - dock fan 100 from 3rd layer
    {if layer_num == 3 and ((is_extruder_used[0] and filament_type[0]=~/(PET|CPE|PCTG).*/) or ...)}
      M106 P6 S100
    {endif}

    ;low-temp materials - dock fan 100% (S255) from 1st layer (uses global low_temp_types)
    {if (is_extruder_used[0] and one_of(filament_type[0], ~low_temp_types)) or ...}
      M106 P6 S255
    {endif} ; PLA wins by order
  {endif}
{endif}
```

*(the per-tool conditions are elided — each expands to all eight tools)*

`M106 P6` addresses the **dock fan**, not the part-cooling fan. The `P` index selects a
fan, and index 6 is the dock fan, which exists only on INDX builds. A bare `M106 S…`
elsewhere in the profile is the part fan.

The logic only fires on layers 1 and 3, and only when more than one tool is in use — a
single-tool print has nothing docked to cool.

Tracing it through:

- **Layer 1** — baseline off, then the PET branch is skipped because it requires layer 3,
  so only the low-temperature branch can fire. Low-temperature materials get full dock
  fan from the very first layer.
- **Layer 3** — baseline off, then the PET branch may set partial dock fan, and the
  low-temperature branch may then overwrite it with full.

That ordering is intentional, and the profile's own comment records it: *PLA wins by
order*. Where a plate mixes both, the low-temperature setting is the one that survives.

**The `.*` at the end of the PET test is what lets PETG match.** PrusaSlicer's `=~`
succeeds only when the pattern matches the whole string, not part of it
([PrusaSlicer 2.9.6 source](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/PlaceholderParser.cpp)),
so `(PET|CPE|PCTG)` on its own would match a filament type of exactly PET, CPE or PCTG
and miss PETG. With the wildcard, any type that begins with one of the three matches.
This is read from the profile and the slicer source, not observed on a machine.

!!! note "`S100` is not 100 percent"
    `M106` takes a PWM value from 0 to 255, so `S255` is full and `S100` is about 39%.
    The comment on the PET branch reads "dock fan 100", meaning the raw value — it is
    easy to read that as a percentage and conclude the two branches do the same thing.
    They do not.

The reason low-temperature materials want dock cooling earliest is that they soften
nearest to ambient, so a tool sitting in its dock beside a heated chamber is most at
risk of the filament in it going soft.

## Tool change

The whole block sits inside a condition, which is not repeated in the excerpts below. In
bundle 2.5.20 it is:

```gcode
{if layer_num >= 0 or (has_single_extruder_multi_material_priming and previous_extruder >= 0)}
```

Bundle 2.5.19 skipped the block for any negative layer number. Read from the condition,
2.5.20 also runs it for a tool change made during the slicer's priming stage; that was not
tried on a printer. It is the only change to the INDX G-code between the two bundles.

```gcode
  ; Change Tool[previous_extruder] -> Tool[next_extruder] (layer [layer_num])
  M83

  {if retract_length_toolchange[current_extruder] == 0}
    G1 E-{retract_length[current_extruder]} F{retract_speed[current_extruder] * 60}
  {endif}

  G1 F{speed_tc}
  M204 S7000
  ;EXCLUDE_E_START
  G27 W3 Z{travel_max_lift[current_extruder]} P2 R{retract_toolchange} V{tc_retract_speed/60} A{travel_slope[current_extruder]}
  ;EXCLUDE_E_END
  P0 S1 L0 D0

  T{next_extruder} S1 L0 D0

  M104 S{eject_temp+15}
  G12 S90 ; enter cleaner
  G0 Z{layer_z + 0.8} ; Lift
  M109 C{eject_temp} ; Skip residency
  M104 S{target_temp + 5}
```

The setup block above this (elided for length) computes the same locals as the prime
section, plus a few branches: a zero configured purge falls back to a fixed volume, an
explicit flush volume or speed overrides the computed one, FLEX gets its own retract and
deretract speeds, a filament with a tool change retraction length of its own gets a
deretract length built from it, and — as described above — an uninitialized tool gets a
fixed deretract length and is forced down the purge-station path.

There is also a first-layer override: if the layer is at or below first-layer height, the
target temperature becomes the first-layer temperature rather than the normal one.

If the outgoing tool's configured tool change retraction is zero, the block first
retracts it by its ordinary retract length.

The `;EXCLUDE_E_START` and `;EXCLUDE_E_END` comment lines around the park keep its
retraction out of the slicer's filament-use tally: PrusaSlicer's G-code processor reads
those tags from comment lines and leaves the extruder moves between them out of the
tally
([PrusaSlicer 2.9.6 source](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/GCode/GCodeProcessor.cpp)).
The block fences four more moves the same way: the push that locks a primed tool, the
push before the cleaner moves on the wipe-tower path, and, on each path, the move that
puts back what `G27 R` retracted at park.

**`G27` is the park**, and its parameters are worth reading carefully:

| Parameter | Meaning |
|---|---|
| `W3` | Use the predefined **tool park** position (toolchangers only) |
| `Z…` | Z component of the park position |
| `P2` | Z action: **relative move by Z** |
| `R…` | Distance to retract during the parking moves |
| `V…` | Retraction feedrate, independent of the move feedrate |
| `A…` | Do the Z move *in parallel* with XY, at this angle, until target Z is reached |

The `A` parameter is a nice touch — instead of lifting and then traveling, the head
climbs on a slope while it moves, which is faster.

`P0 S1 L0 D0` then drops the current tool in its dock, and `T{next_extruder} S1 L0 D0`
picks up the new one.

```gcode
  {if ((wipe_tower == false) or (tool_init[next_extruder] == 0))}
  ;-------Purge Station specific Gcode Start-----

    {if tool_init[next_extruder] == 1}
      ;EXCLUDE_E_START
      G1 E1.6 F{20 * 60} ; Final lock tool
      ;EXCLUDE_E_END
    {endif}

    G12 S30 ; eject poop
    M106 S{255 / 100 * max_fan_speed[next_extruder]}
    M906 P1 ; Set extruder current
    M109 C{target_temp}
    M104 S{target_temp}

    {if tool_init[next_extruder] == 1}
      ;EXCLUDE_E_START
      G1 E{retract_toolchange} F{tc_deretract_speed} ; Restore filament retracted by G27 R on park
      ;EXCLUDE_E_END
      G1 E{deretract_length - retract_toolchange} F{tc_deretract_speed}
    {else}
      G1 E{deretract_length} F{tc_deretract_speed}
    {endif}

    G91 ; use relative coordinates
    M83 ; extruder relative mode
    M572 S0.0 ; Disable PressureAdvance

    ;FLUSH_START
  {if nozzle_diameter[next_extruder] != 0.8}
    {if nozzle_diameter[next_extruder] == 0.25}
    G1 Y0.2 F1200
    {elsif nozzle_diameter[next_extruder] == 0.6}
    G1 Y-0.1 F1200
    {else}
    {endif}
    G1 X-0.2  E0                  F1200
    G1 X0.40  E{0.15 * purge_mm}  F{0.40 / (0.15 * purge_mm) * purge_speed_slow}
    G1 Y-1.20 E{0.35 * purge_mm}  F{1.20 / (0.35 * purge_mm) * purge_speed_fast}
    G1 X-0.4  E{0.20 * purge_mm}  F{0.40 / (0.20 * purge_mm) * purge_speed_fast}
    G1 Y1.20  E{0.25 * purge_mm}  F{1.20 / (0.25 * purge_mm) * purge_speed_fast}
    G1 X0.20  E{0.05 * purge_mm}  F{0.20 / (0.05 * purge_mm) * purge_speed_fast}
  {else}
    G1 Y-0.3 F1200
    G1 X0  E0                  F1200
    G1 X0  E{0.25 * purge_mm}  F{0.40 / (0.15 * purge_mm) * purge_speed_slow}
    G1 Y-1.20 E{0.40 * purge_mm}  F{1.20 / (0.40 * purge_mm) * purge_speed_fast}
    G1 Y1.20  E{0.35 * purge_mm}  F{1.20 / (0.35 * purge_mm) * purge_speed_fast}
  {endif}
    ;FLUSH_END

    M400
    M906 P0 ; Revert extruder current

    ; RETRACT AFTER TOOLCHANGE START
    G1 Y0 E-{retract_length[next_extruder]} F{retract_speed[next_extruder] * 60}

    {e_retracted[next_extruder] = retract_length[next_extruder]}
    {e_restart_extra[next_extruder] = retract_restart_extra_toolchange[next_extruder]}

    ; RETRACT AFTER TOOLCHANGE END

    G1 Y5 F{speed_tc}
```

The purge-station path, taken when there is no wipe tower or when the incoming tool has
never been primed. It is the same shape as the prime sequence in the start block: eject
cold, fan on, current up, come to temperature, deretract, flush in a computed pattern,
retract, current back.

Three things differ from the start block. A tool that has been primed before gets its
lock push first, and its deretract comes in two parts: first the length `G27 R` took
back at park, fenced by the tags, then the rest. A tool not yet primed gets a single
deretract. The flush depends on the incoming tool's nozzle diameter: a 0.8 nozzle gets a
shorter pattern of its own, and the other sizes share one, with a short positioning move
ahead of it for 0.25 and for 0.6. And the retract afterwards reports to the slicer the
way the start block's does, through `e_retracted` and `e_restart_extra`.

One step of it matters for flexible filament. For a tool that has been primed before,
the push that locks it, just before `G12 S30`, runs straight after
the nozzle has cooled to `eject_temp` and before it is back at `target_temp`. In
November one owner on firmware 8.0.0 traced TPU tangling at the extruder, whenever a
print returned to its TPU tool, to that step: the push meets filament in the nozzle that
has not melted, and the soft strand buckles. Raising the eject temperature for FLEX, so
that the lock push meets softer filament, and pausing once the nozzle is back at print
temperature, after the eject and before the filament is pushed back down, fixed it for
them, together with several other FLEX-only changes to this block, among them a slower
lock push, that they did not test one at a time
([forum thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/)).
That the push comes at the cooled temperature is read from the profile; the diagnosis and
the fix are one owner's, in one thread, so provisional, and their values are not
reproduced here.

The firmware has a speed factor of its own for flexible filament, applied to
filament-dependent extruder moves it makes itself: loading and unloading, the extruder
moves around a pause and resume, automatic retraction, the retraction around emptying
the waste bin, and the purge in the cleaner's own sequences
([feedrate source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp)).
It does not reach this block. The INDX tool change runs its own extruder moves, which
open and close the tool lock, at fixed speeds
([INDX tool change source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)),
and none of the profile's lines is affected: the three `G12` sequences it calls move only
X and Y, its `G27` passes its own retraction speed, its `G750` moves do not ask for the
adjustment, and its flush moves are its own G-code.

The wipe-tower path skips the eject and the flush, since the wipe tower takes the purge,
but not the station: it runs between the same `G12 S90` and `G12 S91` as the
purge-station path. In place of the eject and the flush it pushes a little filament,
fenced by the tags, and issues six `G750` moves, which the
[firmware source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/G750.cpp)
defines as nozzle-cleaner moves, measured from the cleaner's calibrated origin and run in
machine coordinates, outside mesh leveling. With only `Y` given, they drag the nozzle to
and fro across the cleaner, much as the firmware's own cleaning sequences do. The path
then comes to temperature, deretracts in two parts as the other path does, and records
the tool's retract length in `e_retracted`, with no extra.

```gcode
  G90 ; use absolute coordinates
  M83 ; extruder relative mode
  G12 S91 ; Exit cleaning station
  G0 Z{layer_z + 1.0} ; Lift
  G4 S0
```

!!! danger "Both lifts in this block are layer-relative"
    `G0 Z{layer_z + 0.8}` on the way in and `G0 Z{layer_z + 1.0}` on the way out are both
    computed from the *current layer height*. Neither consults the height of anything
    already finished on the plate. The park itself uses `P2`, a relative Z move, rather
    than `P0`, which is the option documented as "raise to at least Z above print".

    On an ordinary print every object rises together, so the current layer is the tallest
    thing on the bed and this is fine. On a **sequential print** it is not: a finished
    object can stand far above the layer being printed elsewhere, and a travel computed
    from the current layer passes straight through it.

    That is the mechanism behind
    [toolhead collides with finished parts](../issues/complete-individual-objects-collision.md).
    Reading this block makes it concrete in a way the community bug report could not: the
    clearance-aware option exists in the firmware and this profile does not use it.

    The firmware source settles what "above print" means. `G27 P0` raises Z to at least
    the given distance above a high-water mark the planner keeps: the highest Z at which
    the print has extruded inside the print area declared by `M555`, since the print
    began or Z was last homed. A finished object taller than the current layer therefore
    counts
    ([parking source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp),
    [planner source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp)).
    The firmware's own lift during a tool change rises above the
    same mark, but `L0` on the profile's dock (`P0 S1 L0 D0`) and pick (`T`) lines turns
    that lift off
    ([`T` source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/control/T.cpp)).

    **This is still not a suggested fix.** That reading is of the code, not of a
    sequential print run with it, and the two `G0 Z{layer_z + …}` lifts would still be
    computed from the current layer. It is the first thing to investigate, not a change
    to make blind.

    TODO(verify): whether parking with `G27 P0`, or docking and picking with a lifting
    `L`, avoids the collision on a sequential print in practice, and whether the two
    `G0 Z{layer_z + …}` lifts can be made clearance-aware.

## End G-code

```gcode
{if layer_z < max_print_height}G1 Z{z_offset+min(max_layer_z+1, max_print_height)} F720 ; Move print head up{endif}

; turn off extruder heaters
{if is_extruder_used[0]}M104 T0 S0{endif}
{if is_extruder_used[1]}M104 T1 S0{endif}
{if is_extruder_used[2]}M104 T2 S0{endif}
{if is_extruder_used[3]}M104 T3 S0{endif}
{if is_extruder_used[4]}M104 T4 S0{endif}
{if is_extruder_used[5]}M104 T5 S0{endif}
{if is_extruder_used[6]}M104 T6 S0{endif}
{if is_extruder_used[7]}M104 T7 S0{endif}

M140 S0 ; turn off heatbed
M141 S0 ; disable chamber control
M107 ; turn off fan
M106 P6 S0 ; turn off dock fan

P0 S1 ; park tool

G1 X242 Y205 F10200 ; park
G4 ; wait
M572 S0 ; reset PA
M221 S100 ; reset flow percentage
M84 X Y E ; disable motors
M77 ; stop print timer
; max_layer_z = [max_layer_z]
```

The bed drops away first, guarded so it cannot try to exceed the machine's maximum.

Heaters are turned off per tool rather than globally — `M104 T<n> S0` addresses a
specific tool, and only tools actually used are touched. Then bed, chamber, part fan and
dock fan.

`P0 S1` returns the tool to its dock. Leaving a tool on the head at the end would mean
starting the next print with an unexpected state.

`G4` with no argument waits for the queue to drain. `M572 S0` and `M221 S100` reset
pressure advance and flow so a later print does not inherit them — worth doing because
both persist in firmware across prints.

`M84 X Y E` disables the X, Y and extruder motors but deliberately leaves Z energized, so
the bed holds its position rather than sagging.

## Command reference

Behavior verified against the Prusa firmware source, through 8.0.0, unless marked
otherwise.

| Command | What it does |
|---|---|
| `M862.1 T P A F` | Declare per-tool nozzle: tool, diameter, abrasive flag, high-flow flag |
| `M862.3 P"model"` | Printer model gate |
| `M862.5 P<n>` | G-code dialect level gate |
| `M862.6 P"feature"` | Required firmware feature gate |
| `M115 U<ver>` | Declare the firmware version the file targets |
| `M555 X Y W H` | Declare the print area |
| `M591 S<0\|1>` | Filament stuck detection off/on |
| `G28 XY` / `G28 Z` | Home the named axes |
| `T<n> S L D` | Select a tool; `L0` skips the firmware's own Z lift |
| `P0 S1 [L D]` | Park the current tool in its dock; `L` as for `T` |
| `G27 W Z P R V A` | Park the head; see the table above for parameters |
| `G427 R P` | Tool offset calibration; `R` jitter mm, `P` probes averaged |
| `G29 G` | Heat-soak / absorb heat |
| `G29 P1` | Invalidate the mesh and probe the print area |
| `G29 P3.2` | Interpolate between probed points |
| `G29 P3.13` | Extrapolate the mesh beyond the probed area |
| `G29 A` | Activate the mesh |
| `G12 S90` | Enter the cleaning station |
| `G12 S30` | Eject accumulated purge material |
| `G12 S91` | Exit the cleaning station |
| `G750 Y F A` | Nozzle-cleaner move, measured from the calibrated cleaner origin; `A` does not wait for it to finish |
| `M104 S` / `M104 T<n> S` | Set nozzle target, current tool or a named one, no wait |
| `M109 S` | Set nozzle target and wait, including residency |
| `M109 R` | Set nozzle target and wait, for cooling as well as heating |
| `M109 C` | Set nozzle target and wait, **skipping residency** |
| `M140 S` / `M190 R` | Bed target / wait for bed |
| `M141 S` / `M191 S` | Chamber target / wait for chamber |
| `M106 S` | Part-cooling fan, PWM 0–255 |
| `M106 P6 S` | **Dock fan**, PWM 0–255 |
| `M107` | Part-cooling fan off |
| `M204 S` | Set acceleration |
| `M204 F` | Filament acceleration limit for printing moves, on by default; one value for the machine, `F0` off; not issued by the profile |
| `M201 X Y` | Set per-axis maximum acceleration |
| `M221 S` | Flow percentage |
| `M572 S` | Pressure advance; `S0` disables |
| `M569 S0 E` | Extruder driver to spreadcycle |
| `M906 P<0\|1>` | Extruder current: raised for purging, reverted after |
| `M400` | Wait for the move queue to drain |
| `M84 [axes]` | Disable the named motors |
| `M77` | Stop the print timer |
| `M262 P B` | IO expander pin direction — `B0` output, `B1` input |
| `M264 P B` | IO expander pin level — `B0` low, non-zero high |
| `M574 S V T F` | **No handler** in published firmware source, through 8.0.0; logged as unknown and skipped |

## Verification

`measured` — this is Prusa's shipped profile, as bundle 2.5.20 carries it, reproduced
verbatim rather than reconstructed, and every command's behavior was checked against the
firmware handler that implements it rather than assumed from standard Marlin.

That provenance is what earns the tier. These are not one owner's settings that happened
to work; they are the vendor's defaults, which every INDX on this bundle starts with.
The values are therefore general in a way the rest of this site's numbers are not — which
is also why they appear here at all, when the site otherwise withholds print settings
until someone has verified them on hardware.

Where a command's meaning could not be established it is marked as such rather than
guessed. `M574` is the only one in that state, and the distinction matters: its *absence*
from the firmware is now established to the same standard as the other commands'
presence — checked against the v6.9.0 release tag and every object in the public
repository's history, with positive controls, and against the 7.0.0, 7.0.1 and 8.0.0
tags as well. What it was intended to do is still
unknown, and is flagged in place rather than reconstructed. Prusa's August 2026
announcement of load-cell pressure advance calibration is first-party and cited, but
nothing published connects it to this command; the page keeps the two apart deliberately.

`M262` and `M264` are not in this profile, but deserve a note. They are frequently
described as chamber-light commands. They are not: the
firmware implements them as generic I2C GPIO expander operations — configure a pin
direction, write a pin level. What a given pin controls is whatever the owner has wired
to it. Anything you read that treats them as a lighting command is describing a
convention, not the command.

What is *not* verified: whether these defaults are *good*. They are what Prusa ships,
which makes them authoritative as a description and says nothing about whether a given
value is optimal for your filament or your part. Several are actively disputed by
owners — stock temperatures and accelerations both come up on the forum as running high
for this toolhead. Reproducing a default is not endorsing it.

Nor is the profile static. Prusa changes it from one bundle to the next, on a schedule
of its own and not in step with firmware releases: bundle 2.5.20 declares 7.0.1, though
later firmware is out. If the bundle in your slicer is not the one named at the top,
expect differences.

## Related

- [Toolhead collides with finished parts](../issues/complete-individual-objects-collision.md)
  — the tool change block's layer-relative lifts, in context
- [Oozing spoils bed probing](../issues/oozing-during-probing-and-calibration.md) — why
  the probe temperature is computed the way it is
- [Tool offset calibration fails](../issues/offset-sensor-board-failure.md) — what
  happens when `G427` cannot complete
- [Blobs dragged into the print](../issues/stringing-and-wiper-calibration.md) — the
  purge and cleaning behavior these blocks drive
