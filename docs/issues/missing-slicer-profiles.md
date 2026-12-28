---
title:        Slicer profiles are missing for some nozzle sizes and materials
confidence:   reported
updated:      2026-12-28
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       CHT high-flow
nozzle:       HF0.4, 0.25, HF0.6 and HF0.8 are the variants offered
firmware:     unknown
sources:
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48
  - https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha11
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/firmware-and-slicer-update-to-use-other-nozzles-than-0-4hf/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/prusa-slicer-does-not-load-other-filaments/
  - https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/3d-fuel-pctg-pro-profile-for-indx/
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/slic3r/GUI/MainFrame.cpp
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha12/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml
  - https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0-alpha/resources/profiles/Prusa/machine
  - https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.5.0-alpha/docs/HLSD/prusa-indx-profiles.md
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/where-are-all-the-print-profiles/
  - https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nylon-with-indx/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/set-colormix-colors-in-prusaslicer/
  - https://github.com/Zsoldier/PrusaSlicer-OpenPrintTagImport
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/flex-filament-stuck-and-cannot-dock-tool/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-review/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/
  - https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha13
  - https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml
  - https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0/resources/profiles/Prusa/machine
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/filament_presets.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/how-tu-print-tpu/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/a-mixed-nozzle-profile-for-the-indx/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-have-created-a-multi-size-custom-vendor-profil/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-nozzles/
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini
  - https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.8
  - https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha15/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml
  - https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.3/resources/profiles/Prusa/machine
superseded_by:
---

# Slicer profiles are missing for some nozzle sizes and materials

## Summary

Prusa's profile bundle for PrusaSlicer offers the Core One INDX four nozzle variants:
high-flow 0.4mm, 0.25mm, high-flow 0.6mm and high-flow 0.8mm. That is the state of the
current bundle, 2.5.20 of 16 December 2026, on both the four-tool and the eight-tool
model, and each variant has printer, print and filament presets of its own. The bundle
reaches PrusaSlicer 2.9.6 and newer as a configuration update; 2.9.8 is the current stable
release.

What is still missing:

- **Sizes.** There is no variant for a 0.5mm or 1.0mm nozzle, and none for a
  standard-flow 0.4mm, which the vendor is reported to ship.
- **Materials away from the high-flow 0.4mm.** That variant has twenty-two filament
  presets. The 0.25mm and the high-flow 0.6mm have nine each, covering PLA, PETG, ASA and
  PC Blend, and the high-flow 0.8mm has six, PLA and PETG only. Flexible filament, BVOH,
  PVA and nylon have presets for the high-flow 0.4mm alone, and HIPS has none at any size.
- **Other brands.** All but two of the live INDX filament presets are Prusament or
  generic. Entries for other brands are in the file, switched off.
- **Other slicers.** The PrusaSlicer 3.0 alphas carry an INDX profile of their own,
  and in alpha 15 of 24 November, the newest this page has read, it has live named print
  presets for the high-flow 0.4mm nozzle only. 3.0.0-beta1 followed on 16 December and has
  not been read for this page. OrcaSlicer's INDX printer profiles, the same in its
  2.5.3 of 28 November as in its 2.5.0 of 7 November, likewise cover only that nozzle.

All of this is read from the published files. Nobody in this page's sources has yet
reported printing with the 0.25mm, 0.6mm or 0.8mm presets. Two requests for more sizes
and materials are still open upstream, the first since July 2026, and neither has had a
reply from Prusa.

Printer-side PVA and BVOH presets, announced for firmware 6.9.1 but left out of
it, arrived with 6.9.2 on 7 October and carry over into 7.0.0 and, going by the source
Prusa has since published, into 8.0.0; those are the printer's own presets, not slicer
profiles.

Variable nozzle sizes across tools was a headline capability for this toolchanger, so
it is worth checking a size against that list before you buy nozzles, and particularly
before you take store credit as nozzle compensation.

## Detail

### What is in the bundle

This is checkable rather than a matter of report. Prusa publishes its profile bundle,
and in the current release
([2.5.20](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini),
committed on 16 December 2026 and read on 28 December) both INDX printer models — the
four-tool and the eight-tool — declare the same four variants:

```ini
variants = HF0.4; 0.25; HF0.6; HF0.8
```

A variant is what PrusaSlicer offers you when you add the printer. Behind each of the
four, the file has a live printer preset for each model, and live print and filament
presets whose compatibility conditions match it:

| Variant | Nozzle | Print presets | Filament presets | Material types |
|---|---|---|---|---|
| `HF0.4` | 0.4mm, high-flow | 4 | 22 | PLA, PETG, ASA, ABS, PC, PVB, PA, flexible, BVOH, PVA |
| `0.25` | 0.25mm, standard-flow | 3 | 9 | PLA, PETG, ASA, PC |
| `HF0.6` | 0.6mm, high-flow | 4 | 9 | PLA, PETG, ASA, PC |
| `HF0.8` | 0.8mm, high-flow | 2 | 6 | PLA, PETG |

The counts are the same for the four-tool and the eight-tool model. They come from
resolving each preset's inheritance and testing its compatibility condition against each
INDX printer preset, not from the preset names. Of the forty-six filament presets, all
but two are Prusament or generic; the two are third-party BVOH presets. The 0.25mm is the
only standard-flow variant: its printer presets mark every tool as not high-flow, and
those of the other three mark every tool as high-flow.

The presets ship in the profile bundle, not with the slicer. The
[changelog](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx)
sets PrusaSlicer 2.9.6 as the oldest version the bundle series that carries them will
load in, and each new bundle reaches the slicer as a configuration update rather than a
new slicer version. The current stable release is
[2.9.8](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.8) of 10 December,
a maintenance release.

The bundle also declares a Core One L INDX, in four-tool and eight-tool models with the
same four variants. That is a different printer, and this page does not cover it.

### What is still missing

**Sizes outside the four.** The file has no INDX printer preset, live or commented out,
for a 0.5mm or 1.0mm nozzle, or for a standard-flow 0.4mm, 0.6mm or 0.8mm one. Without a
variant, PrusaSlicer has nothing to offer for those nozzles. How much groundwork there is
differs by size:

- **High-flow 0.5mm** has print presets and filament entries in the file, all of them
  commented out, so PrusaSlicer never loads them.
- **Standard-flow 0.6mm and 0.8mm** have commented-out filament entries.
- **Standard-flow 0.4mm** has nothing named for it. Only the two flexible presets would
  match such a nozzle, because their conditions check the nozzle diameter and not the
  flow, and no print preset would.
- **1.0mm** has nothing at all, live or commented out.

In all, over a thousand INDX filament entries sit in the file commented out: base
entries with no nozzle in their names, other materials and brands at the high-flow
sizes, and the copies for high-flow 0.5mm and standard-flow 0.6mm and 0.8mm. For a size
outside the four, what is missing first is the printer-side variant; without it,
switching those entries on would still leave nothing to select them with.

**A mix of sizes.** Each INDX printer preset sets every one of its tools to the same
nozzle, and the conditions on the print and filament presets test the first tool's
nozzle only. So the bundle offers one size per printer preset, not a mix of sizes across
tools. What PrusaSlicer does when you change one tool's nozzle by hand is not checked
here.

**Who this still reaches.** One owner in the
[original forum thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/)
bought 0.5mm and 1.0mm nozzles before finding there was nothing to select for them, and
the [second upstream request](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48)
lists both sizes. The standard-flow 0.4mm matters because the vendor is reported to ship
one. In September, in a
[separate thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/firmware-and-slicer-update-to-use-other-nozzles-than-0-4hf/),
an owner reported that the vendor now ships standard nozzles in 0.4mm and 0.25mm and
asked when firmware and PrusaSlicer would support them. The 0.25mm has its variant; the
0.4mm does not. That the vendor sells a standard 0.4mm nozzle rests mainly on that
opening report. In the original thread, one owner said in August they planned to spend
vendor store credit on standard (non-CHT) 0.4mm nozzles, and another there in October
holds one but does not say where it came from. A second account came in mid-October
from a commenter on the
[first upstream request](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45),
who says the vendor sent them standard 0.25mm and 0.4mm nozzles some weeks before;
nothing in the sources ties them to either forum thread.

Several other owners in those two threads, and one more in a
[third thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/where-are-all-the-print-profiles/),
reported nozzles of 0.25mm, 0.6mm or 0.8mm with no profile to select. The 0.25mm has a
variant now, and so do the 0.6mm and 0.8mm in their high-flow form; this page has no
report from any of those owners since.

### The 3.0 alphas and OrcaSlicer

The PrusaSlicer 3.0 alphas hold an INDX profile of their own, in a different format, and
it is not as far along. Prusa's
[alpha 11 notes](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha11)
describe a different mechanism in 3.0: the nozzle size and high-flow status are chosen
per tool in the printer profile rather than declared as printer variants. What limits the
INDX there is therefore which nozzle values its 3.0 profile carries presets for, not a
`variants =` line. In alpha 12, published on 21 September, the file holding the INDX's
[per-tool print presets](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha12/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml)
has live named print presets for a high-flow 0.4mm nozzle only; those for high-flow
0.5mm, 0.6mm and 0.8mm and for a standard 0.25mm are there, commented out, though the
shared base block at the top of the file already carries values for nozzles from 0.25mm
to 0.8mm. Alphas 13, 14 and 15, of 2, 7 and 24 November, leave that as it was. The file
is identical in all three
([alpha 14](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml),
[alpha 15](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha15/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml)),
and alpha 13's only changes to it drop one setting from the block the live presets share
and revise some values in the commented-out 0.25mm section.
[Alpha 13's notes](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha13)
describe a reworked way of adding a printer, in which each printer you add carries its
own nozzle configuration; that moves where the nozzle is chosen, not which nozzles the
INDX profile has presets for. This page has not checked the 3.0 filament presets, or run
the alpha to see what its interface offers.

Owners' accounts of the alphas agree with the file. In the original thread, one owner
reported in September that their 0.25mm nozzle from the vendor had arrived: Prusa
Connect accepted 0.25mm as the tool's nozzle size, but the 3.0 alpha they tried offered
no preset for it, and another owner there found no way to change the nozzle size in the
alpha at all. This page's author replied in the same thread that standard-flow 0.4mm and
0.25mm INDX profiles appeared in one 3.0 alpha and were gone from the next. That the
profiles appeared rests on the author's own report, not an independent one, and is
unverified here. One thing narrows that report: the author placed those profiles in
alpha 10, seen before public release, and Prusa's notes for alpha 11 of 1 September call
it
[the first public 3.0 alpha](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha11);
no owner in the sources has found the profiles in a public alpha. Separately, in October
a further owner in the thread, who holds both of those sizes and an HF0.6, agreed that
the profiles are gone again, without saying whether they had seen them. In November a
third commenter on the first upstream request added their support for the other nozzle
profiles, unpolished if need be, and said the 3.0 alphas make them essential.

OrcaSlicer is no further along. Its
[2.5.0 alpha](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0-alpha/resources/profiles/Prusa/machine),
published on 16 October, adds four- and eight-tool INDX printers, each with a single
high-flow 0.4mm nozzle preset; OrcaSlicer's
[notes on them](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.5.0-alpha/docs/HLSD/prusa-indx-profiles.md)
say they are translated from Prusa's 2.5.10 bundle. The
[final 2.5.0](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0/resources/profiles/Prusa/machine)
of 7 November has the same two printers with that one preset each, and so does
[2.5.3](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.3/resources/profiles/Prusa/machine)
of 28 November, the newest release, whose INDX printer files are unchanged and whose
notes still name 2.5.10 as the source.

### Materials

The first upstream request also asks for materials. In bundle 2.5.19, per the
[file](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini),
the Core One INDX stands like this:

- **Flexibles** have two live INDX presets, Prusament TPU 95A and Generic FLEX, for the
  high-flow 0.4mm only. Their filament start G-code calls `M906 P2`, the FLEX
  extruder-current profile that firmware 6.9.0 added.
- **BVOH** has two, both for third-party spools (Verbatim and Fiberlogy) and both for
  the high-flow 0.4mm only. Their start G-code calls `M906 P2` too.
- **PVA** has one, Generic PVA, for the high-flow 0.4mm. It is built on the Verbatim
  BVOH INDX preset with some values of its own; its own filament start G-code also calls
  `M906 P2`. The INDX entries for a branded PVA are commented out.
- **Nylon** has one, Prusament PA11, for the high-flow 0.4mm. No other nylon, branded or
  generic, has a live INDX preset.
- **HIPS** has none. INDX entries for it exist, but only among the commented-out ones.
- **The other three variants** have PLA, PETG, ASA and Prusament PC Blend at 0.25mm and
  at high-flow 0.6mm, and PLA and PETG at high-flow 0.8mm. None of them has a flexible,
  soluble or nylon preset.

The default material list is the same for both INDX models and names presets for the
high-flow 0.4mm only: PLA, PETG, ASA, the PC Blends, Woodfill and TPU 95A. Neither
soluble material is on it, and nor is the PA11 preset. For the other three variants, each
printer preset names the Prusament PLA preset of its own size as its default filament.

**Printer-side PVA and BVOH presets are a different thing, and arrived with firmware
6.9.2.** The [6.9.1 release](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1)
of 25 September listed them as new, then struck the item because a process error had left
them out of the build. [6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2),
released on 7 October, adds them, and a
[comparison of the two release tags](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)
shows nothing else in it that reaches an INDX. Presets of that kind are the printer's own
filament entries, used when you load a spool at the machine, and do not add a print
profile to PrusaSlicer. BVOH and PVA are therefore each covered at both ends, at the
printer and, for the high-flow 0.4mm, in the slicer. Firmware 7.0.0 of 15
October keeps the presets, which its
[release notes](https://help.prusa3d.com/downloads/core-one-indx) mark as carried over
from 6.9.2. The notes for 7.0.1 and 8.0.0 do not mention them, but the source Prusa
published for all three on 3 November has both in 8.0.0's
[list of printer filament presets](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/filament_presets.cpp),
built without any model condition.

That matters beyond convenience: HIPS and the soluble materials are what you would reach
for to print support interfaces on a toolchanger, which is a large part of why someone
buys one. BVOH and PVA cover the soluble case at the high-flow 0.4mm and at no other
size; HIPS is not covered at all.

### Other brands' filament presets

The commented-out entries also explain why a filament installed through PrusaSlicer's
configuration wizard may not be offered for the INDX's tools. One owner installed
several third-party brands that way and found none of them offered for the INDX, though
they appeared elsewhere in the slicer; so far that is the only report for other brands.
Earlier in September, in a separate thread, another owner met the same wall with
flexible filaments: installed through the wizard, yet not selectable on the INDX.
Flexible filament has since gained the two INDX presets described above, though other
brands' flex entries remain switched off like the rest. The bundle bears both reports
out: its filament presets each carry a compatibility condition naming the printer
models and nozzle they apply to.
The ordinary Core One presets name Core One models, which the INDX does not match, and
the INDX copies that would match are the ones switched off.

The owner with other brands got going by saving the generic preset of the same
material under a new name and entering the filament maker's values into it. Loosening a
Core One preset's compatibility condition to take in the INDX is the other route, with
one catch visible in the file: the INDX presets are not the Core One presets relabeled.
They layer INDX-specific templates on top and replace the filament start G-code, so a
widened Core One preset brings its Core One G-code with it. Either way, the result is a
hand-made profile, not a tested one.

A third way around that catch came up in October, on one owner's report in a
[thread about nylon](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nylon-with-indx/),
a material that had no live INDX preset at the time. Rather than widen a Core One
preset, they wrote their
own INDX entry that lists a Core One nylon preset and then the bundle's INDX templates
for nylon as its parents, the same layering Prusa's INDX presets use, so the INDX start
G-code comes with it. Prusa's own Prusament PA11 preset for the INDX is built the same
way, on its Core One preset for that filament with the bundle's INDX nylon template on
top. The owner did not say how they loaded their entry into PrusaSlicer. Their first
print with it failed on a spool that jammed in its dry box, nothing to do with the
profile; the next, a day later, they called a success. That is one print by one owner,
and their settings are not reproduced here.

Two other routes came up in early October, each on one owner's report. The first is a
profile someone else has shared. In October one owner tried to load an INDX filament
profile shared in a [forum thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/3d-fuel-pctg-pro-profile-for-indx/)
through File > Import > Import Config, and got a project with nearly every field reading
default. The profile's author, who is this page's author, replied by pointing to Import
Config Bundle in the same menu instead; whether that worked for the asker was not
reported.
[PrusaSlicer's own menu](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/slic3r/GUI/MainFrame.cpp)
describes the two differently: Import Config loads a single exported configuration, and
Import Config Bundle loads a set of presets. The owner in the
[flexible-filament thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/)
had likewise failed to import an .ini found on the forum, without saying how. The second
route came from another owner in that thread in October: an OpenPrintTag importer for
PrusaSlicer, shared on Reddit, which they said works for them, PrusaSlicer 3 included.
The same line goes on to say they then could not find filaments, and the post does not
make clear in which slicer that was or what failed. They did not say which filaments they
used it for, or how its presets are matched to the INDX, and this page has not tried it.
Ten days later, in a
[thread about ColorMix colors](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/set-colormix-colors-in-prusaslicer/),
the same owner linked an OpenPrintTag importer's GitHub repository, presumably the same
tool, and recommended it again for PrusaSlicer 2 and 3; that is the same person, not a
second report. The
[README there](https://github.com/Zsoldier/PrusaSlicer-OpenPrintTagImport) answers the matching question: each imported preset
starts from a filament preset you choose for the target printer and keeps that preset's
printer compatibility and filament G-code, replacing only what OpenPrintTag supplies,
such as temperatures and color. On the INDX that means building on one of the bundle's
INDX presets, so it can add brands at the sizes the bundle covers but not nozzle sizes.
None of these routes gives you a profile Prusa has tested.

### Why this compounds the nozzle compensation

The vendor's remediation for the nozzle hardness issue offers store credit at a higher
rate than cash, and credit naturally suggests buying more nozzles. One owner deciding
between the two pointed out the circularity: they had never tried other nozzle sizes,
because there were no profiles for them at the time.

That circularity is gone for the 0.25mm nozzle and the high-flow 0.6mm and 0.8mm, which
have profiles to select. It still holds for a size outside the four: credit spent on a
0.5mm or 1.0mm nozzle, or on a standard-flow 0.4mm, buys hardware PrusaSlicer has no
profile for. Consider that when choosing. See [nozzle hardness](nozzle-hardness.md).

### What you can do

For the sizes and materials still missing, not much directly — this is upstream
configuration, not something a setting on your machine changes.

- **Check a size against the four before you buy.** High-flow 0.4mm, 0.25mm, high-flow
  0.6mm and high-flow 0.8mm have Prusa presets in PrusaSlicer 2.9.6 and newer; a 0.5mm or
  1.0mm nozzle and a standard-flow 0.4mm do not. In the 3.0 alphas and in OrcaSlicer,
  going by their preset files, only the high-flow 0.4mm does; this page has read those
  files but run neither slicer, and nobody in the sources reports trying another size in
  OrcaSlicer. If you are choosing compensation, a size outside the four is an argument
  for cash over credit unless you are content to hold the hardware.
- **Take bundle updates as they come.** The INDX presets ship in the profile bundle, not
  with the slicer, so a new bundle reaches PrusaSlicer 2.9.6 and newer as a configuration
  update rather than a new slicer version.
- **Add your voice to the open requests** if you need something that is still missing.
  The first is
  [issue 45 in Prusa's FFF settings repository](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45),
  open since 31 July 2026 for HIPS, flexible material and the other nozzle sizes. It has
  three comments, all from other users who want the same. The second,
  [issue 48](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48), was
  filed on 29 September by someone else and asks for the nozzle sizes alone, listing
  0.25, 0.5, 0.6, 0.8 and 1.0; its only comment is the first of those commenters
  repeating their question. Both were still open on 12 December, with no reply from
  Prusa, no label and no assignee. Their silence says little about progress either way:
  the nozzle variants, and the material presets added since the first was filed, arrived
  without Prusa answering either issue. Of what the two ask for, HIPS and the 0.5mm and
  1.0mm sizes are still outstanding.

TODO(verify): how a hand-made profile for a nozzle the bundle does not cover is best
built, and what breaks if you try. In October an owner with an eight-tool INDX built a
profile, apparently for the 0.8mm nozzle, and could not get it to show up for one of
their tools, without saying how they built it. In November an owner filing an unrelated
firmware request mentioned in passing that they run their INDX on a hand-made HF0.6mm
profile, and said nothing about how they built it or how it prints
([#5592](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592)). Prusa presets
for the high-flow 0.6mm and 0.8mm exist now. This page's author
has also shared a hand-made mixed-nozzle profile in a
[forum thread of their own](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/a-mixed-nozzle-profile-for-the-indx/).
Another owner posted a variant for the 3.0 alphas there, built on alpha 12, and says
mixed prints using its 0.4mm, HF0.4mm and HF0.6mm nozzle variants have run for them
without trouble, the 0.25mm variant untested; in November a moderator moved it into
[a thread of its own](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-have-created-a-multi-size-custom-vendor-profil/)
at that owner's request. A third owner, who names the author's thread as their starting
point, has published a set for a different nozzle layout, with presets for PrusaSlicer
2.9.x, the 3.0 alphas 13 and 14, and OrcaSlicer 2.5
(announced, with a link to it, in
[a thread on INDX nozzles](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-nozzles/)).
Because both grew out of the author's thread, they are listed here as pointers, not as
evidence: they are deliberately not weighed with the reports above, and none of the
three profiles is assessed.
Until someone reports more, this page will not speculate — the toolchanger's purge and
calibration behavior is tied to the profile in ways that are not obvious.

## Verification

`reported`, and the load-bearing part is stronger than that tier requires.

**What the bundle offers is read from the file, not reported.** That the Core One INDX
has four variants, and which printer, print and filament presets stand behind each,
comes from reading Prusa's own published profile bundle at 2.5.19 on 12 December 2026.
That is first-party published data, in the same class as a firmware release note — not
somebody's account of their machine. The preset counts were produced by resolving each
preset's inheritance and evaluating its compatibility condition against every INDX
printer preset; the material presets, the commented-out entries, the default material
list and the conditions described above were read from the same file on the same day.
Bundle 2.5.20 was compared with 2.5.19 on 28 December: the
INDX printer models and INDX filament presets are unchanged, the only change to the INDX
entries is to the tool change script, and its two new Würth flexibles are restricted to
printers without an INDX. It is a reading of a file and not a test: PrusaSlicer was not run to see the variants
offered, and nothing was printed with them. The 3.0 print-preset file was read at alphas
12 to 14 in October and November and at alpha 15 on 12 December, and OrcaSlicer's INDX
printer presets at its 2.5.0 in October and November and at 2.5.3 on 12 December, all in
their published source; neither slicer was run. The state of the two upstream requests
was read on 12 December.

**That owners hold nozzles the bundle does not cover is reported, thinly.** The 0.5mm
and 1.0mm sizes rest on one owner in the
[original forum thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/)
who bought both, and on the
[second upstream request](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48),
which lists them and comes from a different person; nothing in the sources ties it to
anyone in the forum threads. The standard-flow 0.4mm rests on the accounts set out
above: one owner's report, in a
[separate thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/firmware-and-slicer-update-to-use-other-nozzles-than-0-4hf/),
that the vendor ships it, one commenter on the
[first upstream request](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45)
who says they were sent one, and two owners in the original thread, one planning to buy
them and one holding one. That first request is a second venue for the original thread
but was filed by the person who started it, so it is a cross-post rather than
independent corroboration. Its three commenters, one of whom also commented on the
second request, are tied to the forum threads by nothing in the sources.

**The gap as first reported was wider, and several of those reports concern sizes that
now have variants.** Six owners in the original thread reported it, the separate thread
added two more, the one who asked and one still building their kit, and a
[third thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/where-are-all-the-print-profiles/),
opened on 18 October, added one who had bought other sizes and found nothing to select.
Several of them named 0.25mm, 0.6mm or 0.8mm nozzles. None of the owner reports on this
page describes the presets for those sizes in use.

**The symptom is reported; the other-brands case is provisional.** Two owners in two
threads found that filaments installed through the wizard could not be selected on the
INDX: one with
[other brands](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/prusa-slicer-does-not-load-other-filaments/),
and, earlier, one with
[flexible filaments](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/).
The second concerns a material that had no live INDX preset at the time and names no
brand, so it corroborates the symptom rather than the brand list. That third-party
brands specifically are affected rests on one owner. The mechanism behind both is read
from the bundle, not taken from either thread.

**The further routes are provisional.** The hand-written nylon entry rests on one owner
in [one thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nylon-with-indx/)
and one successful print; that the INDX templates it names exist is checked against the
bundle, and nothing else about it is. The failed import rests on one owner in
[one thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/3d-fuel-pctg-pro-profile-for-indx/),
and the suggested alternative came from this page's author, so it has no independent
confirmation and was never reported to work; whether the flexible-filament owner's
failed import had the same cause is unknown. The OpenPrintTag importer rests on one
owner's word that it works for them, PrusaSlicer 3 included, alongside an unclear remark
in the same post about then not finding filaments; their second recommendation, in
another thread, is the same owner again. What is checked here is how PrusaSlicer's own
menu describes the two import entries, and what the importer's README says it keeps
from the base preset; the importer itself has not been run.

**Where this is weaker than it looks.** Whether FLEX is genuinely usable is not
something the file can say: a selectable preset is not the same as a tested profile.
Treat the material findings above as a description of what is in the file rather than of
what works. Owners in several threads have reported printing flexible filament on the
INDX, with mixed results, and some of them name the INDX preset they used. In the
[flexible-filament thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/),
one owner printed a third-party TPU using the Prusament TPU 95A preset: the first attempt
clogged in the extruder, and after clearing the tool with PLA, a second attempt at a
different layer height, on a PLA base, worked. In a
[thread discussing a published review of the INDX](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-review/),
another owner said a run of multicolor prints in a third-party TPU on the stock CHT
nozzle had gone without trouble, using what they called the generic profiles, and a
day later repeated that TPU had worked for them; they did not say which flex preset
they chose. In a
[thread about a tool that would not dock](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/flex-filament-stuck-and-cannot-dock-tool/),
two owners had a tool stuck on the head with flexible filament jammed around its extruder
gears, one of them while using the Generic FLEX preset. On 24 October, in a
[thread about printing TPU on the INDX](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/),
a further owner said in passing that they have no trouble printing Prusament TPU 95A,
while asking how to print a softer TPU; the thread is about the INDX, but they named
neither the machine nor the preset. It had opened in August, before the INDX flex
presets existed, with another owner printing a third-party TPU on a standard 0.4 nozzle
the printer did not yet recognize, using a filament profile copied from their
single-tool Core One. In November a further owner answered the October question there: a
softer TPU works for them on the INDX, starting from the Generic FLEX preset with settings
of their own, once they feed each flexible filament down into the tool by hand before
loading, because an ordinary load tends to tangle.

Two more November threads add jams. In
[one](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/how-tu-print-tpu/),
an owner of a Core One Gen 2 fitted with the INDX could not print TPU at all: it would
load only by hand, then stuck a few dozen layers into the print; they named neither
preset nor firmware. In
[the other](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/),
an owner on firmware 8.0.0 and PrusaSlicer 2.9.6, printing a TPU on a filament profile of
their own alongside PLA with no wipe tower, had the TPU tangle at the extruder each time
the print came back to that tool, and traced it to one step of the tool change script;
the [annotated G-code page](../gcode/indx-profile-gcode.md) describes the step and their
fix, after which their prints ran.

None of the threads settles whether the presets are sound; they
show that flex on the INDX can work and can also jam. The successes with the presets
available come from four owners in four threads, one of them only after changing the
tool change script, enough to call it reported that flex can print on the INDX, and a
fifth owner implies one. Two of them name the INDX preset they started from, but not the
same one, and the second changed its settings, so anything about either preset as shipped
stays provisional. The jams come from five owners across four threads, counting the first
owner's first attempt; the loading tangles of the November owner who pre-feeds by hand
come on top. Firmware 8.0.0, released on 22 October, runs the firmware's own extruder
moves with flexible filament markedly faster than earlier releases did, and leaves the
print's own G-code moves alone, per its
[GitHub notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0) and
the [source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp).
The notes, written for every printer, count tool changes among those moves. On the INDX
the source applies the change to several moves, among them loading, unloading, pausing
and resuming, automatic retraction, the retraction around emptying the waste bin and the
purge at the cleaner, while the INDX tool change runs its own extruder moves, which open
and close the tool lock, at fixed speeds
([tool change source](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)).
Nor does the change reach the step of the tool change script the TPU owner above
changed, since that step is G-code. (Until November this page, going by the shorter
[downloads-page notes](https://help.prusa3d.com/downloads/core-one-indx), described that
change as touching only nozzle cleaning.) The reports up to mid-October predate it; of
the later ones, only the owner who changed the tool change script names their firmware,
and that was 8.0.0. Nobody in the sources reports printing BVOH or PVA with the INDX
presets yet, or using the PA11 preset.

This will date quickly. What is missing is configuration, which a profile release can
add in a single update, so check the current bundle before acting on this page.

## Related

- [Nozzle hardness](nozzle-hardness.md) — the compensation this interacts with
- [Annotated profile G-code](../gcode/indx-profile-gcode.md) — what a profile carries,
  and why the per-tool nozzle declaration matters
