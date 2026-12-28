---
title:        Für einige Düsengrößen und Materialien fehlen Slicer-Profile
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
source_sha:   07e8230fd9a3df327b69e6e6934c262991f0e23cca25ddeb38ba4082a17bb2cd
---
# Für einige Düsengrößen und Materialien fehlen Slicer-Profile

## Zusammenfassung

Prusas Profil-Bundle für PrusaSlicer bietet für den Core One INDX vier Düsenvarianten
an: High-Flow 0.4mm, 0.25mm, High-Flow 0.6mm und High-Flow 0.8mm. Das ist der Stand des
aktuellen Bundles, 2.5.20 vom 16. Dezember 2026, sowohl beim Modell mit vier als auch bei
dem mit acht Werkzeugen, und jede Variante hat eigene Drucker-, Druck- und
Filament-Presets. Das Bundle erreicht PrusaSlicer 2.9.6 und neuer als
Konfigurations-Update; aktuelle stabile Version ist 2.9.8.

Was weiterhin fehlt:

- **Größen.** Es gibt keine Variante für eine Düse mit 0.5mm oder 1.0mm und keine für
  eine Standard-Flow-Düse mit 0.4mm, die der Hersteller Berichten zufolge liefert.
- **Materialien abseits der High-Flow-Düse mit 0.4mm.** Diese Variante hat
  zweiundzwanzig Filament-Presets. Die 0.25mm und die High-Flow 0.6mm haben je neun, für
  PLA, PETG, ASA und PC Blend, und die High-Flow 0.8mm hat sechs, nur PLA und PETG.
  Flexibles Filament, BVOH, PVA und Nylon haben Presets allein für die High-Flow-Düse mit
  0.4mm, und HIPS hat bei keiner Größe eines.
- **Andere Marken.** Bis auf zwei sind alle aktiven INDX-Filament-Presets von Prusament
  oder generisch. Einträge für andere Marken stehen in der Datei, sind aber abgeschaltet.
- **Andere Slicer.** Die 3.0-Alphas von PrusaSlicer bringen ein eigenes INDX-Profil mit,
  und in Alpha 15 vom 24. November, der neuesten, die diese Seite gelesen hat, hat es
  aktive benannte Druck-Presets nur für die High-Flow-Düse mit 0.4mm. 3.0.0-beta1 folgte
  am 16. Dezember und wurde für diese Seite nicht gelesen. Die INDX-Druckerprofile von
  OrcaSlicer, in dessen Version 2.5.3 vom 28. November dieselben wie in 2.5.0 vom
  7. November, decken ebenfalls nur diese Düse ab.

All das ist aus den veröffentlichten Dateien gelesen. Niemand in den Quellen dieser
Seite hat bislang berichtet, mit den Presets für 0.25mm, 0.6mm oder 0.8mm gedruckt zu
haben. Zwei Anfragen nach weiteren Größen und Materialien sind upstream weiterhin offen,
die erste seit Juli 2026, und keine hat eine Antwort von Prusa erhalten.

Druckerseitige PVA- und BVOH-Presets, für
Firmware 6.9.1 angekündigt, aber darin nicht enthalten, kamen am 7. Oktober mit 6.9.2
und bleiben in 7.0.0 und, nach dem inzwischen veröffentlichten Quellcode, auch in 8.0.0
erhalten; das sind die eigenen Presets des Druckers, keine Slicer-Profile.

Unterschiedliche Düsengrößen über die Werkzeuge hinweg waren ein beworbenes
Hauptmerkmal dieses Werkzeugwechslers; es lohnt sich also, eine Größe mit dieser Liste
abzugleichen, bevor man Düsen kauft, und erst recht, bevor man Shop-Guthaben als
Entschädigung für Düsen annimmt.

## Details

### Was im Bundle enthalten ist

Das ist überprüfbar und keine Frage von Berichten. Prusa veröffentlicht sein
Profil-Bundle, und in der aktuellen Ausgabe
([2.5.20](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.20.ini),
am 16. Dezember 2026 eingecheckt und am 28. Dezember gelesen) deklarieren beide
INDX-Druckermodelle — das mit vier und das mit acht Werkzeugen — dieselben vier
Varianten:

```ini
variants = HF0.4; 0.25; HF0.6; HF0.8
```

Eine Variante ist das, was PrusaSlicer beim Hinzufügen des Druckers zur Auswahl stellt.
Hinter jeder der vier enthält die Datei ein aktives Drucker-Preset je Modell sowie aktive
Druck- und Filament-Presets, deren Kompatibilitätsbedingungen dazu passen:

| Variante | Düse | Druck-Presets | Filament-Presets | Materialtypen |
|---|---|---|---|---|
| `HF0.4` | 0.4mm, High-Flow | 4 | 22 | PLA, PETG, ASA, ABS, PC, PVB, PA, flexibel, BVOH, PVA |
| `0.25` | 0.25mm, Standard-Flow | 3 | 9 | PLA, PETG, ASA, PC |
| `HF0.6` | 0.6mm, High-Flow | 4 | 9 | PLA, PETG, ASA, PC |
| `HF0.8` | 0.8mm, High-Flow | 2 | 6 | PLA, PETG |

Die Zahlen sind für das Modell mit vier und das mit acht Werkzeugen gleich. Sie ergeben
sich daraus, die Vererbung jedes Presets aufzulösen und seine Kompatibilitätsbedingung
gegen jedes INDX-Drucker-Preset zu prüfen, nicht aus den Preset-Namen. Von den
sechsundvierzig Filament-Presets sind alle bis auf zwei von Prusament oder generisch; die
zwei sind BVOH-Presets von Drittanbietern. Die 0.25mm ist die einzige
Standard-Flow-Variante: Ihre Drucker-Presets kennzeichnen jedes Werkzeug als nicht
High-Flow, die der drei anderen jedes Werkzeug als High-Flow.

Die Presets werden mit dem Profil-Bundle ausgeliefert, nicht mit dem Slicer. Das
[Änderungsprotokoll](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx)
legt PrusaSlicer 2.9.6 als älteste Version fest, in der die Bundle-Reihe, die sie
enthält, geladen wird, und jedes neue Bundle erreicht den Slicer als
Konfigurations-Update statt als neue Slicer-Version. Aktuelle stabile Version ist
[2.9.8](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.8) vom
10. Dezember, eine Wartungsversion.

Das Bundle deklariert außerdem einen Core One L INDX, als Modell mit vier und mit acht
Werkzeugen und mit denselben vier Varianten. Das ist ein anderer Drucker, den diese
Seite nicht behandelt.

### Was weiterhin fehlt

**Größen außerhalb der vier.** Die Datei enthält kein INDX-Drucker-Preset, weder aktiv
noch auskommentiert, für eine Düse mit 0.5mm oder 1.0mm oder für eine Standard-Flow-Düse
mit 0.4mm, 0.6mm oder 0.8mm. Ohne Variante hat PrusaSlicer für diese Düsen nichts
anzubieten. Wie viel Vorarbeit vorhanden ist, hängt von der Größe ab:

- **High-Flow 0.5mm** hat Druck-Presets und Filamenteinträge in der Datei, allesamt
  auskommentiert, sodass PrusaSlicer sie nie lädt.
- **Standard-Flow 0.6mm und 0.8mm** haben auskommentierte Filamenteinträge.
- **Standard-Flow 0.4mm** hat nichts, was danach benannt wäre. Nur die beiden Presets für
  flexible Filamente würden auf eine solche Düse passen, weil ihre Bedingungen den
  Düsendurchmesser prüfen und nicht den Durchfluss; ein Druck-Preset würde nicht passen.
- **1.0mm** hat überhaupt nichts, weder aktiv noch auskommentiert.

Insgesamt stehen über tausend INDX-Filamenteinträge auskommentiert in der Datei:
Basiseinträge ohne Düse im Namen, andere Materialien und Marken bei den
High-Flow-Größen sowie die Kopien für High-Flow 0.5mm und Standard-Flow 0.6mm und 0.8mm.
Für eine Größe außerhalb der vier fehlt zuerst die druckerseitige Variante; ohne sie
gäbe es selbst nach dem Einschalten dieser Einträge nichts, womit man sie auswählen
könnte.

**Gemischte Größen.** Jedes INDX-Drucker-Preset setzt alle seine Werkzeuge auf dieselbe
Düse, und die Bedingungen der Druck- und Filament-Presets prüfen nur die Düse des ersten
Werkzeugs. Das Bundle bietet also eine Größe je Drucker-Preset, keine Mischung von
Größen über die Werkzeuge hinweg. Was PrusaSlicer tut, wenn man die Düse eines Werkzeugs
von Hand ändert, ist hier nicht geprüft.

**Wen das noch trifft.** Ein Besitzer im
[ursprünglichen Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/)
kaufte Düsen mit 0.5mm und 1.0mm, bevor er feststellte, dass sich nichts dafür auswählen
ließ, und die
[zweite Upstream-Anfrage](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48)
nennt beide Größen. Die Standard-Flow-Düse mit 0.4mm ist von Belang, weil der Hersteller
Berichten zufolge eine liefert. Im September berichtete ein Besitzer in einem
[separaten Thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/firmware-and-slicer-update-to-use-other-nozzles-than-0-4hf/),
der Hersteller liefere nun Standard-Düsen in 0.4mm und 0.25mm, und fragte, wann Firmware
und PrusaSlicer sie unterstützen würden. Die 0.25mm hat ihre Variante, die 0.4mm nicht.
Dass der Hersteller eine Standard-Düse mit 0.4mm verkauft, stützt sich vor allem auf
diesen Eröffnungsbericht. Im ursprünglichen Thread schrieb ein Besitzer im August, er
wolle Shop-Guthaben des Herstellers für Standard-Düsen (ohne CHT) mit 0.4mm ausgeben, und
ein anderer dort besitzt im Oktober eine solche, sagt aber nicht, woher sie stammt. Eine
zweite Schilderung kam Mitte Oktober von jemandem, der die
[erste Upstream-Anfrage](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45)
kommentierte: Der Hersteller habe ihm einige Wochen zuvor Standard-Düsen mit 0.25mm und
0.4mm geschickt; nichts in den Quellen verbindet diese Person mit einem der Forumsthreads.

Mehrere andere Besitzer in diesen beiden Threads und ein weiterer in einem
[dritten Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/where-are-all-the-print-profiles/)
berichteten von Düsen mit 0.25mm, 0.6mm oder 0.8mm, für die sich kein Profil auswählen
ließ. Die 0.25mm hat inzwischen eine Variante, ebenso die 0.6mm und die 0.8mm in ihrer
High-Flow-Ausführung; von keinem dieser Besitzer liegt dieser Seite seither ein Bericht
vor.

### Die 3.0-Alphas und OrcaSlicer

Die 3.0-Alphas von PrusaSlicer führen ein eigenes INDX-Profil in einem anderen Format,
und es ist nicht so weit. Prusas
[Versionshinweise zu Alpha 11](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha11)
beschreiben für 3.0 einen anderen Mechanismus: Düsengröße und High-Flow-Status
werden je Werkzeug im Druckerprofil gewählt, statt als Druckervarianten deklariert zu
werden. Was den INDX dort begrenzt, ist also, für welche Düsenwerte sein 3.0-Profil
Presets mitbringt, nicht eine `variants =`-Zeile. In Alpha 12, veröffentlicht am
21. September, hat die Datei mit den
[Druck-Presets je Werkzeug](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha12/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml)
des INDX aktive benannte Druck-Presets nur für eine High-Flow-Düse mit 0.4mm; die für
High-Flow 0.5mm, 0.6mm und 0.8mm sowie für eine Standard-Düse mit 0.25mm stehen darin,
aber auskommentiert, auch wenn der gemeinsame Basisblock am Anfang der Datei bereits
Werte für Düsen von 0.25mm bis 0.8mm enthält. Die Alphas 13, 14 und 15 vom 2., 7. und
24. November lassen das, wie es war. Die Datei ist in allen dreien identisch
([Alpha 14](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml),
[Alpha 15](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha15/resources/presets/prusa-research-fff/PrusaResearch/preset-tool-coreone-indx.yaml)),
und Alpha 13 ändert daran nur, dass eine Einstellung aus dem Block entfällt, den die
aktiven Presets teilen, und dass einige Werte im auskommentierten 0.25mm-Abschnitt
überarbeitet sind.
[Die Versionshinweise zu Alpha 13](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha13)
beschreiben ein überarbeitetes Verfahren zum Hinzufügen eines Druckers, bei dem jeder
hinzugefügte Drucker seine eigene Düsenkonfiguration mitführt; das verlagert, wo die Düse
gewählt wird, nicht, für welche Düsen das INDX-Profil Presets hat. Die Filament-Presets
von 3.0 hat diese Seite nicht geprüft, und sie hat die Alpha auch nicht ausgeführt, um zu
sehen, was ihre Oberfläche anbietet.

Was Besitzer aus den Alphas berichten, deckt sich mit der Datei. Im ursprünglichen Thread
berichtete ein Besitzer im September, dass seine 0.25mm-Düse vom Hersteller angekommen
sei: Prusa Connect akzeptierte 0.25mm als Düsengröße des Werkzeugs, doch die ausprobierte
3.0-Alpha bot kein Preset dafür an, und ein anderer Besitzer dort fand in der Alpha
überhaupt keinen Weg, die Düsengröße zu ändern. Der Autor dieser Seite antwortete im
selben Thread, Standard-Flow-Profile für 0.4mm und 0.25mm beim INDX seien in einer
3.0-Alpha aufgetaucht und in der nächsten wieder verschwunden. Dass es diese Profile gab,
stützt sich auf den eigenen Bericht des Autors, nicht auf einen unabhängigen, und ist
hier nicht überprüft. Eines schränkt das ein: Der Autor verortete diese Profile in
Alpha 10, die er vor der öffentlichen Freigabe sah, und Prusas Versionshinweise vom
1. September nennen Alpha 11
[die erste öffentliche 3.0-Alpha](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha11);
kein Besitzer in den Quellen hat die Profile in einer öffentlichen Alpha gefunden.
Unabhängig davon bestätigte im Oktober ein weiterer Besitzer im Thread, der beide
Größen und dazu eine HF0.6 besitzt, dass die Profile wieder verschwunden sind, ohne zu
sagen, ob er sie selbst gesehen hatte. Im November schloss sich ein dritter Kommentator
der ersten Upstream-Anfrage dem Wunsch nach den übrigen Düsenprofilen an, notfalls
unausgereift, und schrieb, die 3.0-Alphas machten sie unverzichtbar.

OrcaSlicer ist nicht weiter. Dessen
[Alpha 2.5.0](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0-alpha/resources/profiles/Prusa/machine),
veröffentlicht am 16. Oktober, fügt INDX-Drucker mit vier und mit acht Werkzeugen hinzu,
jeweils mit einem einzigen Preset für eine High-Flow-Düse mit 0.4mm; laut den
[Erläuterungen von OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer/blob/v2.5.0-alpha/docs/HLSD/prusa-indx-profiles.md)
sind sie aus Prusas Bundle 2.5.10 übertragen. Die
[endgültige Version 2.5.0](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.0/resources/profiles/Prusa/machine)
vom 7. November enthält dieselben beiden Drucker mit je diesem einen Preset, ebenso
[2.5.3](https://github.com/OrcaSlicer/OrcaSlicer/tree/v2.5.3/resources/profiles/Prusa/machine)
vom 28. November, die neueste Version, deren INDX-Druckerdateien unverändert sind und
deren Erläuterungen weiterhin 2.5.10 als Quelle nennen.

### Materialien

Die erste Upstream-Anfrage bittet auch um Materialien. In Bundle 2.5.19 sieht es laut der
[Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini)
für den Core One INDX so aus:

- **Flexible Filamente** haben zwei aktive INDX-Presets, Prusament TPU 95A und Generic
  FLEX, nur für die High-Flow-Düse mit 0.4mm. Ihr Filament-Start-G-Code ruft `M906 P2`
  auf, das Extruderstrom-Profil für FLEX, das Firmware 6.9.0 eingeführt hat.
- **BVOH** hat zwei, beide für Spulen von Drittanbietern (Verbatim und Fiberlogy) und
  beide nur für die High-Flow-Düse mit 0.4mm. Auch ihr Start-G-Code ruft `M906 P2` auf.
- **PVA** hat eines, Generic PVA, für die High-Flow-Düse mit 0.4mm. Es baut auf dem
  INDX-Preset Verbatim BVOH auf und setzt einige eigene Werte; sein eigener
  Filament-Start-G-Code ruft ebenfalls `M906 P2` auf. Die INDX-Einträge für ein
  Marken-PVA sind auskommentiert.
- **Nylon** hat eines, Prusament PA11, für die High-Flow-Düse mit 0.4mm. Kein anderes
  Nylon, ob Marke oder generisch, hat ein aktives INDX-Preset.
- **HIPS** hat keines. Es gibt INDX-Einträge dafür, aber nur unter den auskommentierten.
- **Die drei anderen Varianten** haben PLA, PETG, ASA und Prusament PC Blend bei 0.25mm
  und bei High-Flow 0.6mm sowie PLA und PETG bei High-Flow 0.8mm. Keine von ihnen hat ein
  Preset für flexibles oder lösliches Filament oder für Nylon.

Die Standard-Materialliste ist für beide INDX-Modelle dieselbe und nennt nur Presets für
die High-Flow-Düse mit 0.4mm: PLA, PETG, ASA, die PC Blends, Woodfill und TPU 95A. Keines
der löslichen Materialien steht darauf, ebenso wenig das PA11-Preset. Bei den drei
anderen Varianten nennt jedes Drucker-Preset das Prusament-PLA-Preset seiner eigenen
Größe als Standard-Filament.

**Druckerseitige PVA- und BVOH-Presets sind etwas anderes, und sie kamen mit Firmware
6.9.2.** Die [Version 6.9.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1)
vom 25. September führte sie als neu auf und strich den Punkt dann wieder, weil ein
Fehler im Ablauf sie aus dem Build herausgehalten hatte.
[6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2), erschienen
am 7. Oktober, fügt sie hinzu, und ein
[Vergleich der beiden Release-Tags](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)
zeigt darin nichts weiter, was einen INDX betrifft. Solche Presets sind die eigenen
Filamenteinträge des Druckers, die man beim Laden einer Spule an der Maschine verwendet,
und fügen PrusaSlicer kein Druckprofil hinzu. BVOH und PVA sind damit jeweils an beiden
Enden abgedeckt, am Drucker und, für die High-Flow-Düse mit 0.4mm, im Slicer. Firmware
7.0.0 vom 15. Oktober behält die Presets, die ihre
[Versionshinweise](https://help.prusa3d.com/downloads/core-one-indx) als aus 6.9.2
übernommen kennzeichnen. Die Hinweise zu 7.0.1 und 8.0.0 erwähnen sie nicht, doch der
Quellcode, den Prusa am 3. November für alle drei veröffentlicht hat, enthält beide auch
in der
[Liste der Filament-Presets des Druckers](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/filament_presets.cpp)
von 8.0.0, ohne Bedingung für ein bestimmtes Modell.

Das ist mehr als eine Frage der Bequemlichkeit: HIPS und die löslichen Materialien sind
das, wozu man greift, um auf einem Werkzeugwechsler Kontaktflächen von Stützstrukturen
zu drucken — und genau das ist zu einem großen Teil der Grund, warum man sich einen
anschafft. BVOH und PVA decken den löslichen Fall bei der High-Flow-Düse mit 0.4mm ab und
bei keiner anderen Größe; HIPS ist gar nicht abgedeckt.

### Filament-Presets anderer Marken

Die auskommentierten Einträge erklären auch, warum ein über den Konfigurationsassistenten
von PrusaSlicer installiertes Filament für die Werkzeuge des INDX womöglich nicht
angeboten wird. Ein Besitzer installierte auf diesem Weg mehrere Drittanbieter-Marken
und fand keine davon für den INDX angeboten, obwohl sie an anderer Stelle im Slicer
auftauchten; bislang ist das der einzige Bericht zu anderen Marken. Früher im September
stieß ein anderer Besitzer in einem separaten Thread mit flexiblen Filamenten auf
dieselbe Hürde: über den Assistenten installiert, am INDX aber nicht auswählbar.
Flexible Filamente haben inzwischen die beiden oben beschriebenen INDX-Presets erhalten,
die Flex-Einträge anderer Marken sind aber wie der Rest weiterhin
abgeschaltet. Das Bundle bestätigt beide Berichte: Seine Filament-Presets
tragen jeweils eine Kompatibilitätsbedingung, die die Druckermodelle und die Düse
nennt, für die sie gelten.
Die gewöhnlichen Core-One-Presets nennen Core-One-Modelle, zu denen der INDX nicht passt,
und die INDX-Kopien, die passen würden, sind genau die abgeschalteten.

Der Besitzer mit den anderen Marken kam weiter, indem er das generische Preset
desselben Materials unter neuem Namen speicherte und die Werte des Filamentherstellers
eintrug. Die
Kompatibilitätsbedingung eines Core-One-Presets so zu lockern, dass sie den INDX
einschließt, ist der andere Weg, mit einem Haken, der in der Datei sichtbar ist: Die
INDX-Presets sind keine umbenannten Core-One-Presets. Sie legen INDX-spezifische
Vorlagen darüber und ersetzen den Filament-Start-G-Code, sodass ein erweitertes
Core-One-Preset seinen Core-One-G-Code mitbringt. So oder so ist das Ergebnis ein
selbst gebautes Profil, kein getestetes.

Ein dritter Weg um diesen Haken herum kam im Oktober auf, gestützt auf den Bericht eines
Besitzers in einem
[Thread zu Nylon](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nylon-with-indx/),
einem Material, das damals kein aktives INDX-Preset hatte. Statt ein
Core-One-Preset zu erweitern, schrieb
er einen eigenen INDX-Eintrag, der ein Core-One-Nylon-Preset und danach die INDX-Vorlagen
des Bundles für Nylon als Eltern angibt — dieselbe Schichtung, die Prusas INDX-Presets
verwenden, sodass der INDX-Start-G-Code mitkommt. Prusas eigenes INDX-Preset für
Prusament PA11 ist genauso aufgebaut, auf dem Core-One-Preset für dieses Filament mit der
INDX-Nylon-Vorlage des Bundles darüber. Wie er seinen Eintrag in PrusaSlicer geladen hat,
sagte der Besitzer nicht. Sein erster Druck damit scheiterte an einer Spule, die sich in
ihrer Trockenbox verklemmte, was mit dem Profil nichts zu tun hatte; den nächsten, einen
Tag später, nannte er gelungen. Das ist ein Druck eines einzelnen Besitzers, und seine
Einstellungen werden hier nicht wiedergegeben.

Anfang Oktober tauchten zwei andere Wege auf, jeder gestützt auf den Bericht eines
einzelnen Besitzers. Der erste ist ein Profil, das jemand anderes geteilt hat. Im Oktober
versuchte ein Besitzer, ein in einem
[Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/3d-fuel-pctg-pro-profile-for-indx/)
geteiltes INDX-Filamentprofil über File > Import > Import Config zu laden, und erhielt ein
Projekt, in dem fast jedes Feld „default“ lautete. Der Autor des Profils, der zugleich
Autor dieser Seite ist, verwies stattdessen auf Import Config Bundle im selben Menü; ob
das beim Fragenden funktionierte, wurde nicht berichtet.
[PrusaSlicers eigenes Menü](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/slic3r/GUI/MainFrame.cpp)
beschreibt die beiden unterschiedlich: Import Config lädt eine einzelne exportierte
Konfiguration, Import Config Bundle einen Satz von Presets. Der Besitzer im
[Thread zu flexiblen Filamenten](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/)
war ebenfalls daran gescheitert, eine im Forum gefundene .ini zu importieren, ohne zu
sagen, auf welchem Weg. Der zweite Weg kam im Oktober von einem weiteren Besitzer in
diesem Thread: ein auf Reddit geteilter OpenPrintTag-Importer für PrusaSlicer, der nach
seinen Worten bei ihm funktioniert, PrusaSlicer 3 eingeschlossen. Im selben Satz heißt es
dann, er habe danach keine Filamente finden können, und aus dem Beitrag geht nicht hervor,
in welchem Slicer das war oder was nicht klappte. Er sagte nicht, für welche Filamente er
ihn nutzte oder wie dessen Presets dem INDX zugeordnet werden, und diese Seite hat ihn
nicht ausprobiert. Zehn Tage später verlinkte derselbe Besitzer in einem
[Thread zu ColorMix-Farben](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/set-colormix-colors-in-prusaslicer/)
das GitHub-Repository eines OpenPrintTag-Importers, vermutlich desselben Werkzeugs, und
empfahl ihn erneut für PrusaSlicer 2 und 3; das ist dieselbe Person, kein zweiter Bericht.
Die
[README dort](https://github.com/Zsoldier/PrusaSlicer-OpenPrintTagImport) beantwortet die Frage der Zuordnung: Jedes importierte Preset geht von
einem Filament-Preset aus, das man für den Zieldrucker wählt, und behält dessen
Druckerkompatibilität und Filament-G-Code; ersetzt wird nur, was OpenPrintTag liefert,
etwa Temperaturen und Farbe. Am INDX heißt das, auf einem der INDX-Presets des Bundles
aufzubauen; er kann also Marken bei den Größen hinzufügen, die das Bundle abdeckt, aber
keine Düsengrößen.
Keiner dieser Wege liefert ein von Prusa getestetes Profil.

### Warum das die Düsen-Entschädigung verschärft

Die Abhilfe des Herstellers für das Problem der Düsenhärte bietet Shop-Guthaben zu
einem höheren Satz als Bargeld, und Guthaben legt naturgemäß den Kauf weiterer Düsen
nahe. Ein Besitzer, der zwischen beidem abwog, wies auf den Zirkelschluss hin: Er hatte
nie andere Düsengrößen ausprobiert, weil es damals keine Profile dafür gab.

Dieser Zirkelschluss ist für die 0.25mm-Düse und die High-Flow-Düsen mit 0.6mm und 0.8mm
entfallen, für die sich Profile auswählen lassen. Für eine Größe außerhalb der vier gilt
er weiterhin: Guthaben, das für eine Düse mit 0.5mm oder 1.0mm oder für eine
Standard-Flow-Düse mit 0.4mm ausgegeben wird, kauft Hardware, für die PrusaSlicer kein
Profil hat. Beziehen Sie das in Ihre Entscheidung ein. Siehe
[Düsenhärte](nozzle-hardness.md).

### Was Sie tun können

Für die Größen und Materialien, die noch fehlen, direkt wenig — es handelt sich um
Upstream-Konfiguration und nicht um etwas, das eine Einstellung an Ihrer Maschine ändert.

- **Gleichen Sie eine Größe mit den vier ab, bevor Sie kaufen.** High-Flow 0.4mm, 0.25mm,
  High-Flow 0.6mm und High-Flow 0.8mm haben Prusa-Presets in PrusaSlicer 2.9.6 und neuer;
  eine Düse mit 0.5mm oder 1.0mm und eine Standard-Flow-Düse mit 0.4mm haben keine. In
  den 3.0-Alphas und in OrcaSlicer hat, nach deren Preset-Dateien zu urteilen, nur die
  High-Flow-Düse mit 0.4mm welche; diese Seite hat diese Dateien gelesen, aber keinen der
  beiden Slicer ausgeführt, und niemand in den Quellen berichtet, in OrcaSlicer eine
  andere Größe ausprobiert zu haben. Wenn Sie zwischen den Entschädigungsformen wählen,
  spricht eine Größe außerhalb der vier für Bargeld statt Guthaben, sofern es Sie nicht
  stört, die Hardware ungenutzt zu halten.
- **Nehmen Sie Bundle-Updates mit, wenn sie kommen.** Die INDX-Presets werden mit dem
  Profil-Bundle ausgeliefert, nicht mit dem Slicer; ein neues Bundle erreicht PrusaSlicer
  2.9.6 und neuer also als Konfigurations-Update statt als neue Slicer-Version.
- **Schließen Sie sich den offenen Anfragen an**, wenn Sie etwas brauchen, das noch
  fehlt. Die erste ist
  [Issue 45 in Prusas FFF-Settings-Repository](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45),
  offen seit dem 31. Juli 2026 für HIPS, flexibles Material und die übrigen Düsengrößen.
  Sie hat drei Kommentare, alle von anderen Nutzern, die dasselbe wollen. Die zweite,
  [Issue 48](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48), wurde
  am 29. September von jemand anderem eingereicht und bittet allein um die Düsengrößen,
  namentlich 0.25, 0.5, 0.6, 0.8 und 1.0; ihr einziger Kommentar ist der erste dieser
  Kommentatoren, der seine Frage wiederholt. Beide waren am 12. Dezember noch offen, ohne
  Antwort von Prusa, ohne Label und ohne zugewiesene Person. Ihr Schweigen sagt wenig
  über den Fortschritt, in die eine wie die andere Richtung: Die Düsenvarianten und die
  Material-Presets, die seit dem Einreichen der ersten hinzugekommen sind, kamen, ohne
  dass Prusa auf eines der beiden Issues antwortete. Von dem, was die beiden verlangen,
  stehen HIPS und die Größen 0.5mm und 1.0mm noch aus.

TODO(verify): wie sich ein selbst gebautes Profil für eine Düse, die das Bundle nicht
abdeckt, am besten aufbauen lässt und was dabei zerbricht. Im Oktober baute ein Besitzer
mit einem INDX mit acht Werkzeugen ein Profil, offenbar für die 0.8mm-Düse, und bekam es
für eines seiner Werkzeuge nicht angezeigt, ohne zu sagen, wie er es gebaut hatte. Im
November erwähnte ein Besitzer, der eine Funktionsanfrage zu einem anderen Firmware-Thema
stellte, beiläufig, dass er seinen INDX mit einem selbst gebauten Profil für HF0.6mm
betreibt, und sagte nichts dazu, wie er es gebaut hat oder wie es druckt
([#5592](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592)). Prusa-Presets
für die High-Flow-Düsen mit 0.6mm und 0.8mm gibt es inzwischen. Der
Autor dieser Seite hat außerdem ein selbst gebautes Profil für gemischte Düsen in einem
[eigenen Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/a-mixed-nozzle-profile-for-the-indx/)
geteilt. Ein anderer Besitzer stellte dort eine Variante für die 3.0-Alphas ein,
aufgebaut auf Alpha 12, und gibt an, gemischte Drucke mit deren Düsenvarianten 0.4mm,
HF0.4mm und HF0.6mm seien problemlos gelaufen, die 0.25mm-Variante ungetestet; im
November verschob ein Moderator sie auf Wunsch dieses Besitzers in
[einen eigenen Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-have-created-a-multi-size-custom-vendor-profil/).
Ein dritter Besitzer, der den Thread des Autors als Ausgangspunkt nennt, hat einen Satz
für eine andere Düsenbelegung veröffentlicht, mit Presets für PrusaSlicer 2.9.x, die
3.0-Alphas 13 und 14 und OrcaSlicer 2.5
(angekündigt, mit einem Link darauf, in
[einem Thread über INDX-Düsen](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-nozzles/)).
Da beide aus dem Thread des Autors hervorgegangen sind, stehen sie hier als Hinweise,
nicht als Belege: Sie werden absichtlich nicht zu den Berichten oben gezählt, und keines
der drei Profile ist bewertet. Bis jemand
mehr berichtet, spekuliert diese Seite nicht — das Spül- und Kalibrierverhalten des
Werkzeugwechslers hängt auf nicht offensichtliche Weise am Profil.

## Überprüfung

`reported` (mehrfach berichtet), und der tragende Teil ist stärker, als diese Stufe
verlangt.

**Was das Bundle anbietet, ist aus der Datei gelesen, nicht berichtet.** Dass der Core
One INDX vier Varianten hat und welche Drucker-, Druck- und Filament-Presets hinter jeder
stehen, ergibt sich aus dem Lesen von Prusas eigenem veröffentlichtem Profil-Bundle in
der Fassung 2.5.19 am 12. Dezember 2026. Das sind veröffentlichte Daten aus erster Hand,
in derselben Klasse wie eine Anmerkung zu einer Firmware-Veröffentlichung — und nicht die
Schilderung einer fremden Maschine. Die Preset-Zahlen ergaben sich daraus, die Vererbung
jedes Presets aufzulösen und seine Kompatibilitätsbedingung gegen jedes
INDX-Drucker-Preset auszuwerten; die Material-Presets, die auskommentierten Einträge, die
Standard-Materialliste und die oben beschriebenen Bedingungen wurden am selben Tag aus
derselben Datei gelesen. Paket 2.5.20 wurde am 28. Dezember mit 2.5.19
verglichen: Die INDX-Druckermodelle und INDX-Filament-Presets sind unverändert, die
einzige Änderung an den INDX-Einträgen betrifft das Werkzeugwechsel-Skript, und die
beiden neuen flexiblen Würth-Filamente sind auf Drucker ohne INDX beschränkt. Es ist das
Lesen einer Datei und kein Test: PrusaSlicer wurde
nicht ausgeführt, um zu sehen, ob die Varianten angeboten werden, und nichts wurde damit
gedruckt. Die Druck-Preset-Datei von 3.0 wurde im Oktober und November in den Alphas
12 bis 14 und am 12. Dezember in Alpha 15 gelesen, die INDX-Drucker-Presets von
OrcaSlicer im Oktober und November in dessen Version 2.5.0 und am 12. Dezember in 2.5.3,
jeweils im veröffentlichten Quellcode; keiner der beiden Slicer wurde ausgeführt. Der
Stand der beiden Upstream-Anfragen wurde am 12. Dezember gelesen.

**Dass Besitzer Düsen haben, die das Bundle nicht abdeckt, ist berichtet, aber dünn
belegt.** Die Größen 0.5mm und 1.0mm stützen sich auf einen Besitzer im
[ursprünglichen Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/),
der beide gekauft hat, und auf die
[zweite Upstream-Anfrage](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/48),
die sie nennt und von einer anderen Person stammt; nichts in den Quellen verbindet sie
mit jemandem aus den Forumsthreads. Die Standard-Flow-Düse mit 0.4mm stützt sich auf die
oben dargelegten Schilderungen: den Bericht eines Besitzers in einem
[separaten Thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/firmware-and-slicer-update-to-use-other-nozzles-than-0-4hf/),
dass der Hersteller sie liefert, einen Kommentator der
[ersten Upstream-Anfrage](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/45),
der schreibt, ihm sei eine geschickt worden, und zwei Besitzer im ursprünglichen Thread,
von denen einer sie kaufen wollte und einer eine besitzt. Diese erste Anfrage ist ein
zweiter Ort für den ursprünglichen Thread, wurde jedoch von der Person eingereicht, die
ihn eröffnet hat, und ist damit ein Cross-Post statt einer unabhängigen Bestätigung.
Ihre drei Kommentatoren, von denen einer auch die zweite Anfrage kommentiert hat,
verbindet nichts in den Quellen mit den Forumsthreads.

**Die Lücke, wie sie zuerst berichtet wurde, war größer, und mehrere dieser Berichte
betreffen Größen, die inzwischen Varianten haben.** Sechs Besitzer im ursprünglichen
Thread berichteten davon, der separate Thread fügte zwei hinzu, den, der fragte, und
einen, der sein Kit noch zusammenbaut, und ein
[dritter Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/where-are-all-the-print-profiles/),
eröffnet am 18. Oktober, einen weiteren, der andere Größen gekauft und nichts zur Auswahl
gefunden hatte. Mehrere von ihnen nannten Düsen mit 0.25mm, 0.6mm oder 0.8mm. Keiner der
Besitzerberichte auf dieser Seite beschreibt die Presets für diese Größen im Einsatz.

**Das Symptom ist berichtet, der Fall anderer Marken vorläufig.** Zwei Besitzer in zwei
Threads stellten fest, dass sich über den Assistenten installierte Filamente am INDX
nicht auswählen ließen: einer mit
[anderen Marken](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/prusa-slicer-does-not-load-other-filaments/)
und, schon früher, einer mit
[flexiblen Filamenten](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/).
Der zweite Bericht betrifft ein Material, das damals kein aktives INDX-Preset hatte, und
nennt keine Marke; er bestätigt also das Symptom, nicht die Markenliste. Dass gerade
Drittanbieter-Marken betroffen sind, stützt sich auf einen Besitzer. Der Mechanismus
hinter beiden ist aus dem Bundle gelesen, nicht aus einem der Threads übernommen.

**Die weiteren Wege sind vorläufig.** Der von Hand geschriebene Nylon-Eintrag stützt
sich auf einen Besitzer in
[einem Thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nylon-with-indx/)
und einen gelungenen Druck; dass die darin genannten INDX-Vorlagen existieren, ist gegen
das Bundle geprüft, sonst nichts daran. Der gescheiterte Import stützt sich auf
einen Besitzer in
[einem Thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/3d-fuel-pctg-pro-profile-for-indx/),
und die vorgeschlagene Alternative kam vom Autor dieser Seite; sie ist also nicht
unabhängig bestätigt und wurde nie als funktionierend gemeldet, und ob der gescheiterte
Import des Besitzers mit den flexiblen Filamenten dieselbe Ursache hatte, ist unbekannt.
Der OpenPrintTag-Importer stützt sich allein auf die Aussage eines Besitzers, dass der
Importer bei ihm funktioniert, PrusaSlicer 3 eingeschlossen; hinzu kommt eine unklare
Bemerkung im selben Beitrag, danach keine Filamente gefunden zu haben; seine zweite
Empfehlung, in einem anderen Thread, stammt wieder von demselben Besitzer. Hier geprüft
ist, wie PrusaSlicers eigenes Menü die beiden Import-Einträge beschreibt und was die
README des Importers dazu sagt, was er vom Basis-Preset behält; den Importer selbst hat
diese Seite nicht ausgeführt.

**Wo das schwächer ist, als es aussieht.** Ob FLEX wirklich nutzbar ist, kann die Datei
nicht sagen: Ein auswählbares Preset ist nicht dasselbe wie ein getestetes Profil.
Behandeln Sie die obigen Materialbefunde als Beschreibung dessen, was in der
Datei steht, und nicht dessen, was funktioniert. Besitzer in mehreren Threads haben
berichtet, am INDX flexibles Filament gedruckt zu haben, mit gemischtem Ergebnis, und
einige von ihnen nennen das verwendete INDX-Preset. Im
[Thread zu flexiblen Filamenten](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/printing-flex-material-on-indx-prusa-core-one-2-generation/)
druckte ein Besitzer ein TPU eines Drittanbieters mit dem Preset Prusament TPU 95A: Der
erste Versuch verstopfte im Extruder, und nachdem er das Werkzeug mit PLA freigespült
hatte, gelang ein zweiter Versuch mit einer anderen Schichthöhe auf einer PLA-Basis. In
einem
[Thread über einen veröffentlichten Testbericht zum INDX](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-review/)
schrieb ein weiterer Besitzer, eine Reihe mehrfarbiger Drucke in einem TPU eines
Drittanbieters sei auf der serienmäßigen CHT-Düse ohne Probleme gelaufen, mit den von
ihm so genannten generischen Profilen, und wiederholte einen Tag später, dass TPU bei ihm
funktioniert habe; welches Flex-Preset er wählte, sagte er nicht. In einem
[Thread zu einem Werkzeug, das sich nicht ablegen ließ](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/flex-filament-stuck-and-cannot-dock-tool/),
saß bei zwei Besitzern ein Werkzeug am Kopf fest, weil sich flexibles Filament um die
Extruderzahnräder verklemmt hatte, bei einem davon mit dem Preset Generic FLEX. Am
24. Oktober schrieb in einem
[Thread über TPU-Drucke am INDX](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/)
ein weiterer Besitzer beiläufig, Prusament TPU 95A bereite ihm keine Probleme, und
fragte dabei, wie sich ein weicheres TPU drucken lasse; der Thread handelt vom INDX,
doch er nannte weder die Maschine noch das Preset. Der Thread hatte im August begonnen,
bevor es die INDX-Presets für Flex gab: Ein anderer Besitzer druckte ein TPU eines
Drittanbieters auf einer Standard-Düse mit 0.4mm, die der Drucker noch nicht erkannte, mit
einem Filamentprofil, das er von seinem Core One mit einem Werkzeug kopiert hatte. Im
November beantwortete dort ein weiterer Besitzer die Frage vom Oktober: Ein weicheres TPU
funktioniert bei ihm am INDX, ausgehend vom Preset Generic FLEX mit eigenen
Einstellungen, sofern er jedes flexible Filament vor dem Laden von Hand bis in das
Werkzeug hinunterschiebt, weil sich ein gewöhnlicher Ladevorgang gern verheddert.

Zwei weitere Threads vom November bringen Verklemmungen hinzu. In
[einem](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/how-tu-print-tpu/)
konnte ein Besitzer eines Core One Gen 2 mit eingebautem INDX überhaupt kein TPU
drucken: Es ließ sich nur von Hand laden und blieb dann einige Dutzend Schichten in den
Druck hinein stecken; weder Preset noch Firmware nannte er. Im
[anderen](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/)
verhedderte sich bei einem Besitzer mit Firmware 8.0.0 und PrusaSlicer 2.9.6, der ein TPU
mit einem eigenen Filamentprofil zusammen mit PLA und ohne Wipe Tower druckte, das TPU
jedes Mal am Extruder, wenn der Druck zu diesem Werkzeug zurückkehrte; er führte das auf
einen Schritt im Werkzeugwechsel-Skript zurück. Die
[Seite zum kommentierten G-Code](../gcode/indx-profile-gcode.md) beschreibt den Schritt
und seine Abhilfe, nach der seine Drucke liefen.

Keiner der Threads klärt, ob die Presets taugen; sie zeigen, dass Flex am INDX
funktionieren, aber auch klemmen kann. Die Erfolge, seit es die Presets gibt, stammen
von vier Besitzern in vier Threads, bei einem davon erst nach einer Änderung am
Werkzeugwechsel-Skript; das genügt, um als mehrfach berichtet zu gelten, dass sich Flex
am INDX drucken lässt, und ein fünfter Besitzer deutet einen weiteren an. Zwei davon
nennen das INDX-Preset, von dem sie ausgingen, aber nicht dasselbe, und der zweite hat
dessen Einstellungen geändert; daher bleibt alles, was eines der beiden Presets im
Auslieferungszustand betrifft, vorläufig. Die Verklemmungen stammen von fünf Besitzern in
vier Threads, den ersten Versuch des ersten Besitzers mitgezählt; hinzu kommen die
Verhedderungen beim Laden, von denen der Besitzer vom November berichtet, der von Hand
vorschiebt. Firmware 8.0.0, erschienen am 22. Oktober, führt die eigenen
Extruderbewegungen der Firmware mit flexiblem Filament deutlich schneller aus als frühere
Versionen und lässt die eigenen G-Code-Bewegungen des Drucks unberührt, laut ihren
[GitHub-Versionshinweisen](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0)
und dem [Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp).
Die Hinweise, die für alle Drucker gelten, zählen Werkzeugwechsel zu diesen Bewegungen.
Am INDX wendet der Quellcode die Änderung auf mehrere Bewegungen an, darunter Laden,
Entladen, Pause und Fortsetzen, den automatischen Rückzug, den Rückzug rund um das Leeren
des Abfallbehälters und das Spülen am Reiniger, während der Werkzeugwechsel des INDX
seine eigenen Extruderbewegungen, die die Werkzeugverriegelung öffnen und schließen, mit
festen Geschwindigkeiten ausführt
([Quellcode des Werkzeugwechsels](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)).
Auch den Schritt im Werkzeugwechsel-Skript, den der TPU-Besitzer oben geändert hat,
erreicht die Änderung nicht, denn dieser Schritt ist G-Code. (Bis November beschrieb
diese Seite die Änderung nach den kürzeren
[Hinweisen auf der Download-Seite](https://help.prusa3d.com/downloads/core-one-indx) so,
als betreffe sie nur die Düsenreinigung.) Die Berichte bis Mitte Oktober sind älter; von
den späteren nennt nur der Besitzer, der das Werkzeugwechsel-Skript geändert hat, seine
Firmware, und das war 8.0.0. Niemand in den Quellen berichtet bislang, BVOH oder PVA mit
den INDX-Presets gedruckt oder das PA11-Preset verwendet zu haben.

Das veraltet schnell. Was fehlt, ist Konfiguration, die eine Profilveröffentlichung mit
einem einzigen Update ergänzen kann; prüfen Sie daher das aktuelle Bundle, bevor Sie
nach dieser Seite handeln.

## Verwandte Themen

- [Düsenhärte](nozzle-hardness.md) — die Entschädigung, mit der dies zusammenwirkt
- [Kommentierter Profil-G-Code](../gcode/indx-profile-gcode.md) — was ein Profil
  mitführt und warum die Düsendeklaration pro Werkzeug von Bedeutung ist
