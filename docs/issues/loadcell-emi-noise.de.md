---
title:        Probing schlägt fehl oder die Düse berührt das Bett nie — Rauschen im Wägezellensignal
confidence:   reported
updated:      2026-12-28
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       unknown
nozzle:       unknown
firmware:     6.6.0 to 8.0.0 in owners' reports; source read from 6.9.0 to 8.0.0; homing calibration change of 8.0.2-alpha, 8.0.3 and 9.1.0 as the vendor describes it; 9.2.0 homing fix from Prusa's notes, source not read
sources:
  - https://help.prusa3d.com/article/loadcell-measure-failed-31526-core-one-35526-core-one-l-36526-core-one-indx-26526-mk4s-13526-mk4-27526-mk3-9s-21526-mk3-9-36526-core-one-indx_405741
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-not-touching-bed-during-probing/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/a-summary-of-common-indx-problems/
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/tool-offset-calibration-failing/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5468
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1-beta
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/bed-leveling-issues-3/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/loadcell-noise-and-mesh-bed-levelling/
  - https://forum.prusa3d.com/forum/ceske-forum-obecna-diskuze-oznameni-a-novinky/core-one-indx-tool-offset-out-of-bounds-36130-loadcell-test-issue/
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/loadcell-test-tool-crash-on-calibration/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5518
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/probe.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/selftest/selftest_loadcell_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.0/src/common/selftest/selftest_loadcell_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/homing-shows-early-endstop-detected-message/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/homing_corexy.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5548
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5526
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/gantry-squaring-failing/
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.3-beta
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.3
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/probe.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/selftest/selftest_loadcell_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/feature/contactless_offset/contactless_offset.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE_adv.h
superseded_by:
source_sha:   a20bb2404848f7a84f926005c7013529c944c458b60c4b6bea046fbf41e76a4d
---
# Probing schlägt fehl oder die Düse berührt das Bett nie — Rauschen im Wägezellensignal

## Zusammenfassung

Wenn sich das Abtasten des Betts so verhält, als habe die Düse bereits aufgesetzt,
während sie sichtbar noch deutlich von der Druckplatte entfernt ist, liegt die Ursache
eher in elektrischen Störungen im Wägezellensignal als in etwas Mechanischem. Der
Hersteller hat Störeinkopplung vom Heizelement als Arbeitshypothese bestätigt. Die
Lösung aus der Community, die inzwischen auch der Herstellersupport empfiehlt, ist ein
aufklappbarer Ferritkern am Hauptkabel des Werkzeugkopfs, nahe der Stelle, an der es in
die Controllerplatine eintritt. Mehrere Besitzer berichten, dass der Fehler damit
vollständig behoben war. Besitzer haben seither weitere Quellen benannt. Das Ausschalten
der LED-Statusleiste hat bei mehreren von ihnen die Fehlschläge beendet, kostet nichts
und lässt sich leicht rückgängig machen; es lohnt sich daher als erster Versuch. Die
Verkabelung der Bettheizung und die Stromleitungen des Werkzeugkopfs sind schwächer
belegt. All das wird unten behandelt. Ein Selbsttest der Wägezelle, der direkt nach einem
Werkzeugwechsel Rauschen meldet (möglicherweise auch nach einem, den der Test selbst
vornimmt), kann eine andere Sache sein: Rauschen vom Extrudermotor, das ein Issue darauf
zurückführte, dass der Motor nach einem Werkzeugwechsel eingeschaltet bleibt, und das
ein zweites unter 7.0.0 gemessen hat. Lesen Sie dazu den Abschnitt unten, bevor Sie
dafür Hardware kaufen.

## Fehlercodes, die hierher führen

| Code | Anzeige am Drucker |
|---|---|
| [`36526`](https://help.prusa3d.com/article/loadcell-measure-failed-31526-core-one-35526-core-one-l-36526-core-one-indx-26526-mk4s-13526-mk4-27526-mk3-9s-21526-mk3-9-36526-core-one-indx_405741) | Loadcell measure failed |
| [`36527`](https://help.prusa3d.com/article/loadcell-bad-configuration-31527-core-one-35527-core-one-l-36527-core-one-indx-26527-mk4s-13527-mk4-27527-mk3-9s-21527-mk3-9_405749) | Loadcell bad configuration |
| [`36528`](https://help.prusa3d.com/article/loadcell-timeout-31528-core-one-35528-core-one-l-26528-mk4s-36528-core-one-indx-13528-mk4-27528-mk3-9s-21528-mk3-9_405757) | Loadcell timeout |

Alle drei sind Wägezellenfehler. Störungen zeigen sich eher als fehlgeschlagene
Messung oder als Zeitüberschreitung denn als Konfigurationsfehler.

## Details

Der INDX erfasst den Kontakt mit dem Druckbett über eine Wägezelle, und deren Signal
teilt sich einen Kabelbaum mit der Leistungsversorgung des Heizelements. In diesem
Kabelbaum ist das Leistungspaar verdrillt, was den größten Teil seiner abgestrahlten
Störungen aufhebt, das Signalpaar der Wägezelle jedoch nicht — es ist dem, was das
Heizelement tut, also vergleichsweise ungeschützt ausgesetzt. Ist diese Störung groß
genug, wertet die Firmware sie als Kontaktereignis.

Das verräterische Merkmal ist, *wie stark* das Verhalten danebenliegt. Ein mechanisches
oder ein Offset-Problem lässt die Düse etwas zu hoch oder etwas zu tief abtasten. Ein
störungsbedingter Fehlkontakt lässt sie anhalten, während die Düse offensichtlich nicht
einmal in die Nähe der Druckplatte gekommen ist — ein Abstand, den man quer durch den
Raum sieht, und keiner, den man mit Papier ausmisst. Wenn Sie einen Abtastvorgang
beobachten und denken „es ist ja nicht einmal nahe herangekommen“, dann ist
wahrscheinlich diese Seite Ihr Fehlerbild.

Berichtete Symptome dieser Gruppe:

- Das Abtasten wird abgeschlossen, während die Düse sichtbar von der Druckplatte
  entfernt ist
- Fehlschlagende Selbsttests der Wägezelle
- Z-Homing oder Abtasten, das **erst bei heißem Hotend** fehlschlägt — ein starker
  Hinweis, weil er auf das Heizelement als Störquelle deutet
- Falsche Z-Kollisionsfehler
- Eine Werkzeug-Offset-Kalibrierung, die beim Start eines Drucks fehlschlägt, aber
  besteht, wenn sie für sich allein aus dem Menü gestartet wird. Besitzer beschreiben
  sowohl die Heizungen als auch die LED-Statusleiste beim Lauf aus dem Menü als
  ausgeschaltet, daher passt dieses Muster zu mehr als einer Quelle; siehe den
  Abschnitt zu weiteren Quellen weiter unten
- Wiederholte Versuche beim Bed-Leveling und ungewöhnlich lange Mesh-Zeiten. Nicht
  dazu gehört: Seit 7.0.0 führt ein Mesh, das das Bett als zu uneben erkennt, die
  Ausrichtung der Z-Achse einmal von selbst aus und tastet, wenn das gelingt, das ganze
  Mesh erneut ab; nur wenn die Ausrichtung misslingt, fragt es nach
  ([Notes zu 7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0),
  [Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp)).
  Ein Mesh, das zweimal läuft, mit einer Z-Ausrichtung dazwischen, ist diese Funktion
  und für sich genommen kein Zeichen von Rauschen; wiederholtes Antippen derselben Stelle
  ist das hier beschriebene Muster
- Eine erste Schicht, die nicht haftet oder Filament zu einem Klumpen hochzieht, weil
  die Maschine das Bett höher wähnt, als es ist

### Ein verrauschter Selbsttest ist nicht immer eine Störung

In einem Bericht
([#5468](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5468)) gab der
Wägezellentest in der ersten Kalibrierung nach dem Umbau eines C1 zum C1+ (Gen 2) mit
INDX, unter 6.9.0, nie seine Pieptöne aus und wies das Drücken zurück, gemeldet entweder
als verfrühtes Drücken oder als verrauschtes Signal; nachdem der Besitzer den Assistenten
abgebrochen und neu gestartet hatte, bestand er sofort. Der Besitzer vermutete, dass der
in der Firmware vor INDX eingestellte Lautlos-Modus übernommen worden war. Prusa
antwortete, der Umbau setze den Drucker nach eigenem Kenntnisstand auf
Werkseinstellungen zurück, und der Fehler lasse sich nicht nachstellen. Ein zweiter
Besitzer, ebenfalls mit einem Gen-2-Umbau, beschreibt in
[einem Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/bed-leveling-issues-3/)
denselben Ausgang — erst Fehlschlag, dann Erfolg beim zweiten Versuch: Der Selbsttest
meldete immer wieder ein verrauschtes Signal, bis der Besitzer ihn abbrach, den Drucker
eine Referenzfahrt (Homing) ausführen ließ und ihn erneut startete; dann bestand er.
Gemeinsam ist den beiden nur dieser Ausgang. Der erste Bericht betraf nur den ersten Durchlauf nach dem Umbau, und
die Pieptöne fehlten; der Fehlschlag beim zweiten Besitzer war nicht an einen ersten
Durchlauf gebunden: Er trat sowohl im kompletten Kalibrierablauf auf als auch, wenn der
Test allein an der kalten Maschine gestartet wurde, und der Besitzer beschreibt ein
leises Brummen beim fehlschlagenden Versuch.
Zwei Berichte an verschiedenen Stellen machen diesen Ausgang beim zweiten Versuch zu
`reported`, aber keiner der beiden erklärt ihn. Ein zweiter Versuch kostet nichts:
Schlägt der Selbsttest fehl, brechen Sie ab und führen Sie ihn noch einmal aus, bevor
Sie von einer Störung ausgehen. Der zweite Besitzer ließ den Drucker vor dem zweiten
Versuch außerdem eine Referenzfahrt ausführen; dieser Schritt stammt allein aus seinem
Bericht, `provisional`, auch wenn der folgende Bericht einen Grund nennt, warum er eine
Rolle spielen könnte.

Ein späterer Bericht bietet eine Erklärung aus der Firmware an, die auf beide passen
würde. In [#5518](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5518) stellte ein
Besitzer mit einem Gen-2-Umbau und acht Werkzeugen unter 6.9.1 fest, dass der Selbsttest
nach jedem Werkzeugwechsel als verrauscht fehlschlug und nach einer Referenzfahrt wieder
bestand, mit jedem der vier ausprobierten Werkzeuge. Der Berichtende führte das auf den
Extrudermotor zurück, der beim INDX auch die Werkzeugverriegelung betätigt: Ein
Werkzeugwechsel lässt diesen Motor eingeschaltet, und solange er eingeschaltet ist, ist
das Wägezellensignal so verrauscht, dass der Test fehlschlägt. Nur diesen Motor
einzuschalten, ohne Werkzeugwechsel, machte das Signal verrauscht; ihn nach einem
Werkzeugwechsel auszuschalten, machte es ohne Referenzfahrt wieder sauber. Eine
Referenzfahrt behebt es, weil die Referenzfahrt in Z selbst ein Abtasten des Betts ist
und das Abtasten den Extrudermotor zuvor ausschaltet; eine Referenzfahrt nur in X und Y
ließ das Rauschen bestehen. Das Bewegen von Kabeln, das Schalten von Lüftern und
Heizungen und Temperaturänderungen lösten es weder aus, noch beseitigten sie es — genau
das unterscheidet es von der Störeinkopplung durch das Heizelement, um die es im Rest
dieser Seite geht. Ein weiterer Besitzer hörte im selben Issue während des
fehlschlagenden Tests etwas aus dem Inneren des Kopfes, stellte fest, dass das Abbrechen
des Tests den Motor ausschaltete, und bestand den zweiten Versuch. Der
Firmware-Quellcode passt zur Lesart des Berichtenden: In 6.9.1 schaltet der
[Abtastcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/probe.cpp)
den Extrudermotor vor dem Abtasten aus, mit einem Kommentar, dass dies das Rauschen am
Sensor verringert; der
[Wägezellen-Selbsttest des INDX](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/selftest/selftest_loadcell_indx.cpp)
tut das nicht; und der
[Werkzeugwechselcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)
stellt nach dem Betätigen der Verriegelung Motorstrom und Position des Motors wieder her,
nicht aber, ob er eingeschaltet war.

Das würde die beiden früheren Berichte erklären: ein Abbruch, der den Motor ausschaltet,
eine Referenzfahrt vor dem zweiten Versuch und das leise Brummen, das der zweite Besitzer
hörte. Keiner dieser beiden Besitzer hat das geprüft; die Verbindung ist also eine
Schlussfolgerung. Keiner der beiden sagt zudem, ob gerade ein Werkzeug gewechselt worden
war. In 6.9.1 nimmt der Selbsttest allerdings selbst ein Werkzeug auf, wenn keines
gehalten wird, und
[6.9.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.0/src/common/selftest/selftest_loadcell_indx.cpp),
unter dem der erste Bericht entstand, enthält denselben Schritt; diese Aufnahme würde den
Motor auf dieselbe Weise eingeschaltet lassen. Auch das ist eine Lesart des Codes, kein
erprobtes Ergebnis.

Ein getrenntes Issue, [#5548](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5548),
berichtet denselben Effekt unter 7.0.0, vom Besitzer einer weiteren Gen-2-Maschine mit
acht Werkzeugen. Nach einer gewöhnlichen Werkzeugaufnahme meldet der Selbsttest dort oft
Rauschen, ohne dass jemand die Düse berührt; ein erneuter Versuch kann minutenlang
verrauscht bleiben, während Abbrechen und ein frisch gestarteter Test ihn ruhig machen
können. Bei stillstehendem Kopf mit kaltem Werkzeug und ohne eingeschaltete Heizung
zeichnete der Besitzer die Wägezelle auf, während der Extrudermotor erst aus-, dann ein-
und dann wieder ausgeschaltet war: Bei eingeschaltetem Motor war das Rauschen etwa
dreimal so hoch.

Ob derselbe Motor auch das Abtasten beim Start eines Drucks stört, ist offen, und die
neuesten Berichte deuten teilweise in eine andere Richtung. Der Abtastcode schaltet den
Motor zuvor aus, und doch haben Besitzer in beiden Issues erlebt, dass das Abtasten beim
Druckstart direkt nach einer Werkzeugaufnahme fehlschlug. Der erste Berichtende sah die
Werkzeug-Offset-Kalibrierung fehlschlagen, wenn ihr ein Werkzeugwechsel vorausging, und
brachte Drucke in Gang, indem er vor dem Druck das Startwerkzeug auswählte und eine
Referenzfahrt ausführte. Beim Besitzer unter 7.0.0 brechen Drucke beim Abtasten des
Offset-Sensors mit der Wägezelle mit 36130 ab; der Motor war nach Abschluss der
Düsenreinigung aus, seinen Zustand während des fehlschlagenden Abtastens konnte der
Besitzer aber nicht aufzeichnen. Er hat das Makro für die Düsenreinigung durch eine
eigene Fassung auf dem USB-Stick ersetzt, die den Motor vor diesem Abtasten ausschaltet,
und dem Start-G-Code Zeilen hinzugefügt, die den Treiber danach wiederherstellen; er
berichtet von weit weniger fehlgeschlagenen Starts, wenn auch nicht von keinen mehr. Das
Makro schreibt die Konfiguration des Motortreibers direkt, niemand sonst hat es geprüft,
und es wird hier nicht wiedergegeben. Im Quellcode von 6.9.1, 7.0.0 und 8.0.0 durchläuft
das [Z-Abtasten des Offset-Sensors](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/feature/contactless_offset/contactless_offset.cpp)
denselben Abtastschritt, der den Motor ausschaltet; laut Code sollte der Motor bei diesem
Abtasten also bereits aus sein. Da das Makro zudem die Treiberkonfiguration neu schreibt,
zeigt sein Ergebnis nicht, welche Änderung geholfen hat; auch das ist eine Lesart des
Codes, keine Aufzeichnung. Ein dritter Besitzer in diesem Issue hat an seiner
Maschine mit acht Werkzeugen seit dem ersten Release Probleme mit der
Werkzeug-Offset-Kalibrierung; keine Firmware hat sie zuverlässig behoben, und sie traten
weiterhin bei fast jedem Druck auf. Er schaltete den Extrudermotor aus, ohne sonst etwas zu
ändern, und das Abtasten bestand nach mehreren Fehlschlägen beim ersten Versuch. Das ist
ein einzelner Versuch.

Der Besitzer, der den Kopf gehört hatte, kommt zu einem anderen Ergebnis. Ein
Ersatzkabel für den Kopf vom Prusa-Support änderte nichts. Sein Ablauf — das erste
Werkzeug über das Menü Steuerung (Control) aufnehmen, den Wägezellentest starten, ihn
nach dem Fehlschlag abbrechen und erst dann den Druck starten — funktionierte nur,
solange der Druck vor der Referenzfahrt kein anderes Werkzeug brauchte; sobald der
Drucker bei einem Druck zuerst ein zweites Werkzeug aufnahm, was bei ihm geschah, wenn
die Kammerlüftung geöffnet werden musste, schlug es wieder fehl. Den Extrudermotor im
Start-G-Code vor der Referenzfahrt in Z auszuschalten (`M84 E`), schien zunächst zu
helfen, doch die Referenzfahrt beim Druckstart schlug weiter fehl, auch mit zusätzlich
ausgeschalteter Düsenheizung und mit der Verkabelung auf der Rückseite in Folienband
gewickelt und von der Stromverkabelung des Betts ferngehalten. Der Prusa-Support riet
ihm daraufhin, den Kopf zu tauschen, weil die Wägezelle defekt zu sein schien. Vorher
schaltete er die LED-Statusleiste aus: Mit ausgeschalteter Leiste bestand die
Referenzfahrt bei vier Drucken hintereinander, ab dem zweiten davon mit wieder
entfernten Änderungen an Motor und Heizung, und das Mesh-Abtasten brauchte weit weniger
wiederholte Antastungen. Der Selbsttest meldet weiterhin Rauschen, solange der Motor
eingeschaltet ist; an dieser Maschine wirken die beiden also getrennt: Der Motor stört
den Selbsttest, während die Leiste das zu sein scheint, was das Abtasten beim Druckstart
gestört hat. Vier Drucke an einer Maschine sind ein kleiner Test, `provisional`. Der
Besitzer unter 7.0.0 schaltet die Leiste inzwischen ebenfalls im Start-G-Code mit `M150`
vor der Referenzfahrt aus und nach dem Abtasten wieder ein, zusätzlich zur Änderung am
Motor, und findet die Starts bisher sehr zuverlässig; das ändert zwei Dinge auf einmal
und trennt sie daher nicht. Keiner dieser Besitzer hat gezeigt, dass der Motor
Fehlschläge beim Druckstart verursacht, und der erste Berichtende sagt das auch selbst.

Der Effekt auf den Selbsttest stützt sich nun auf zwei getrennte Issues und ist damit
`reported`. Die Lesart des Codes dahinter stammt vom ersten Berichtenden und von dieser
Seite, nicht von Prusa, und die Verbindung zu Fehlschlägen beim Druckstart ist
`provisional`. Prusa hatte bis zum oben genannten Datum in keinem der beiden Issues
geantwortet. 6.9.2 ändert über Filament-Voreinstellungen hinaus nichts, was einen INDX
betrifft. Keine der Release Notes zu 7.0.0, 7.0.1 und 8.0.0, auf der
[Download-Seite](https://help.prusa3d.com/downloads/core-one-indx) vom 2026-10-15, vom
2026-10-19 und vom 2026-10-22 und ausführlicher auf GitHub vom 2026-11-03
([7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0),
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0)), nennt
eine Änderung am Wägezellen-Selbsttest oder am Extrudermotor nach einem Werkzeugwechsel,
und der am selben Tag veröffentlichte Quellcode bestätigt das. In 8.0.0 ist der
[Wägezellen-Selbsttest des INDX](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/selftest/selftest_loadcell_indx.cpp)
gegenüber 6.9.1 unverändert und nimmt weiterhin selbst ein Werkzeug auf, der
[Abtastcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/probe.cpp)
schaltet den Motor weiterhin zuerst aus, und der
[Werkzeugwechselcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)
stellt weiterhin nur Strom und Position des Motors wieder her
([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0)).
Das zweite Issue zeigt den Effekt unter 7.0.0; zu 8.0.0 hat bisher niemand darüber
berichtet, laut Code sollte es dort aber genauso sein, eine Schlussfolgerung.
In der Praxis: Meldet der
Selbsttest nach einem Werkzeugwechsel Rauschen, oder wenn der Test zuerst ein Werkzeug
aufnehmen musste, führen Sie eine Referenzfahrt aller Achsen aus, nicht nur in X und Y,
oder brechen Sie den Test ab, und starten Sie ihn erneut, bevor Sie eine Störung oder
die Wägezelle verdächtigen.

Ob ein verrauschter Selbsttest auch verrauschtes Abtasten bedeutet, ist nicht geklärt.
Der zweite Besitzer der beiden früheren Berichte und ein dritter, in
[einem eigenen Thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/loadcell-noise-and-mesh-bed-levelling/),
brachten beide die Rauschmeldungen des Selbsttests mit Problemen bei der ersten Schicht
in Verbindung und fragten, ob das eine das andere verursacht. Der zweite Besitzer hat
eine Stelle auf dem Bett, an der die erste Schicht durchgehend nicht haftet, und
verdächtigt die Wägezelle, ohne Diagnose. Im Thread dieses Besitzers schlug an zwei
anderen Maschinen das Abtasten an einer Stelle fehl, hinten rechts auf dem Bett. Ein
Besitzer sah dort Kabel unter dem Bett zusammengeschoben und stellte später fest, dass
das Kabel des Heizbetts dort, wo es hinter der Stange verläuft, falsch verlegt war; er
nannte allerdings auch weitere Fehler und war danach noch dabei, das Leveling in den
Griff zu bekommen. An der anderen Maschine war ein alter Abstandshalter des Betts
wieder eingebaut worden, und der richtige Abstandshalter behob es (siehe die
[Montagehinweise](../reference/assembly-notes.md)). Ein späterer Besitzer hat denselben
Fehlschlag bei Drucken, die das ganze Bett belegen, bisher ohne Diagnose. Jeder davon
ist ein einzelner Bericht, `provisional`. Ein Fehlschlag, der an eine Stelle gebunden
bleibt, ist eher mechanisch als elektrisch bedingt; prüfen Sie daher zuerst die
Mechanik. Das ist eine Schlussfolgerung. Der dritte, dessen Selbsttest häufig Rauschen
meldet, versuchte es zu prüfen: Er ließ dasselbe Mesh-Bed-Leveling zweimal
hintereinander laufen, änderte dazwischen nichts außer der Reinigung der Druckplatte
und las die abgetasteten Werte aus. Er fand die beiden Durchläufe an jedem Punkt nah
beieinander, hielt das für innerhalb der Toleranz und fragte, ob die Rauschmeldungen
damit kein Grund zur Sorge seien. TODO(verify): die Streuung zwischen den
beiden Durchläufen, wie im Thread zu Wägezellenrauschen und Mesh-Bed-Leveling
angegeben; ein Bereich, der eine gesunde Wiederholung von einer fehlerhaften trennt,
ist hier nicht ermittelt. Jeder dieser Punkte ist ein einzelner Bericht,
`provisional`, und keiner der drei Besitzer hat einen Ferrit angebracht; zur Abhilfe
weiter unten sagen sie also weder etwas dafür noch dagegen. Ein wiederholtes Mesh kann
trotzdem eine günstige Prüfung sein, bevor Sie Hardware kaufen, aber nur, wenn es so
läuft, wie ein Druck abtastet, also mit heißem Hotend, weil die Arbeitshypothese auf
dieser Seite eine Störung durch das Heizelement ist. Der Thread sagt nicht, ob die Düse bei diesen Durchläufen
heiß war. Zwei übereinstimmende Durchläufe mit kalter Düse schließen eine Störung nicht
aus. Das ist eine Schlussfolgerung, keine erprobte Regel. Trifft die Erklärung aus
#5518 zu, gibt es einen weiteren Grund, warum beides auseinanderfallen kann: Das
Abtasten schaltet den Extrudermotor aus, der Selbsttest nicht; ein Selbsttest, der aus
diesem Grund fehlschlägt, bedeutet also für sich genommen nicht, dass das Abtasten
verrauscht ist, auch wenn die Berichte zum Druckstart oben das offenlassen. Keiner der
beiden Besitzer hat geprüft, ob dies auf den eigenen Drucker zutraf.

### Was Sie versuchen können

1. **Schalten Sie die LED-Statusleiste als kostenlosen ersten Test aus.** Bei mehreren
   Besitzern hörten die Fehlschläge damit auf; die Einzelheiten und die Menüoption
   stehen unter der nächsten Überschrift. Es kostet nichts und lässt sich im selben Menü
   rückgängig machen; versuchen Sie es also, bevor Sie etwas kaufen oder anbringen.
2. **Setzen Sie einen aufklappbaren Ferritkern auf das Hauptkabel des Werkzeugkopfs**,
   nahe dem Ende an der Controllerplatine. Das ist die Abhilfe mit der meisten
   unabhängigen Bestätigung, und sie wird inzwischen auch vom Herstellersupport
   vorgeschlagen. Ein einfacher aufklappbarer Kern außen um das Kabel hat bei mehreren
   Maschinen genügt.
3. **Wenn ein einfacher Kern nicht ausreicht**, haben hartnäckige Fälle darauf
   angesprochen, das Kabel statt eines einzelnen Durchgangs mit mehreren Windungen durch
   einen höherwertigen Ringkern zu führen. TODO(verify): die konkrete
   Ferrit-Materialgüte und die Anzahl der Windungen. Berichtet im Summary-Thread zu
   häufigen Problemen; hier nicht unabhängig bestätigt.
4. **Kalibrieren Sie anschließend neu oder setzen Sie auf Werkseinstellungen zurück.**
   An mehreren Maschinen schien der Ferrit nichts zu bewirken, bis die gespeicherten
   Kalibrierdaten verworfen wurden — durch ein Zurücksetzen auf Werkseinstellungen oder
   eine vollständige Neukalibrierung —, weil der Drucker noch mit Werten arbeitete, die
   er bei verrauschtem Signal aufgenommen hatte. Wenn Sie einen Kern anbringen und sich
   nichts ändert, tun Sie dies, bevor Sie schließen, dass der Kern nicht geholfen hat.
5. **Achten Sie auf die Position.** Mindestens eine berichtete Position — am Stecker der
   Erweiterungsplatine des Controllers statt am Hauptkabel — hat das Problem
   verschlimmert. Wenn Ihre erste Position die Lage verschlechtert, versetzen Sie den
   Kern, statt den Ansatz aufzugeben.

### Weitere Quellen, die Besitzer gefunden haben

Ein Ferrit am Hauptkabel des Werkzeugkopfs behandelt einen Weg, auf dem die Störung
eindringt. Besitzer im
[Thread zur Werkzeug-Offset-Kalibrierung](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/tool-offset-calibration-failing/)
sowie in [#5526](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5526) und
[#5518](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5518) haben seither weitere
gefunden. Die Verkabelung der Bettheizung und die Stromleitungen des Werkzeugkopfs
stützen sich jeweils auf wenige Besitzer, von denen die meisten mehrere Dinge
gleichzeitig geändert haben; sie sind daher `provisional`. Für das Ausschalten der
Statusleiste gibt es inzwischen verschiedene Besitzer in beiden Issues und im
Forumsthread einen, der zugleich anderes änderte, sowie zwei weitere, die sonst nichts
änderten, `reported`.

- **Die Verkabelung der Bettheizung.** Ein Besitzer, dessen INDX schon beim allerersten
  Druck an der Werkzeug-Offset-Kalibrierung scheiterte, nahm die beiden Heizleitungen im
  Kabelkasten auf der Rückseite aus dem Hauptbündel heraus (nach der beschriebenen
  Führung offenbar die der Bettheizung), verdrillte sie miteinander und setzte
  Ferritdrosseln dort, wo sie an die Controllerplatine gehen, gleichzeitig mit Drosseln
  an den Kabeln von Werkzeugkopf und Offset-Sensor; seitdem funktioniert es. Ein anderer
  Besitzer, dessen Wägezellen-Selbsttest zeitweise Rauschen mit scharfen Spitzen im
  Balkendiagramm meldete, verdrillte die Leitungen der Bettheizung, setzte Drosseln an
  sie und an den Kabelbaum des Werkzeugkopfs und hielt die Kabel getrennt und frei von
  Schleifen; danach beruhigte sich der Test, und die Fehlschläge hörten auf.
- **Die Stromleitungen des Werkzeugkopfs.** Ein dritter Besitzer verdrillte die Plus- und
  Masseleitungen des INDX-Kabelbaums zum Werkzeugkopf auf der ganzen Länge paarweise,
  wofür die Kontakte am Stecker auf der Controllerseite einzeln gelöst werden mussten;
  das beseitigte die meisten seiner Kalibrierfehler. Ein Kontakt, der an der falschen
  Position wieder eingesetzt wird, kann die Elektronik beschädigen; das ist also kein
  erster Schritt. Der Abschnitt „Details“ oben sagt, das Leistungspaar im Kabelbaum sei
  verdrillt; dieser Besitzer verdrillte die Paare selbst, was nahelegt, dass sie bei ihm
  nicht verdrillt waren, während der zweite Besitzer oben seine als bereits verdrillt
  beschreibt; die Kabelbäume können sich also unterscheiden.
- **Die LED-Statusleiste.** In
  [#5526](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5526) führte ein
  Besitzer unter 6.9.1 Fehlschläge der Werkzeug-Offset-Kalibrierung während Drucken auf
  die RGB-Statusleiste zurück, den LED-Streifen, dessen Farbe dem Zustand des Druckers
  folgt; er nennt ihn die Bett-LED. Das Wägezellenrauschen stieg, sobald der Streifen
  leuchtete, und fiel wieder, wenn er dunkel wurde. In diesem Bericht schlug die
  Kalibrierung innerhalb eines Drucks fehl, wo der Streifen leuchtet, und bestand, wenn
  sie aus dem Menü gestartet wurde, wo er es nicht tut. Ein großer Teil der Tests dieses
  Besitzers lief auf einer selbst veränderten Firmware, auf die sich diese Seite nicht
  stützt. Der Besitzer, der die Stromleitungen des Werkzeugkopfs verdrillt hatte, hatte
  unter der unveränderten 6.9.2 danach noch gelegentlich einen Fehlschlag; das
  Ausschalten des Streifens (die Option RGB Status Bar, in den Einstellungen oder während
  eines Drucks unter Tune > Lights) beendete das, wie er sowohl im Forumsthread als auch
  in #5526 berichtete, und später setzte er Ferritperlen auf
  die Kabel sowohl der Bett-LED als auch der Kammerbeleuchtung und hat seitdem keine
  Probleme mehr. Inzwischen hat er ergänzt, dass er außerdem die Abtasttemperatur in
  seinem Start-G-Code gesenkt hat, gegen Oozing (siehe
  [Oozing beim Abtasten](oozing-during-probing-and-calibration.md)); sein Ergebnis
  vermischt also mehrere Änderungen. Ein weiterer Besitzer schaltete die LEDs aus und setzte
  gleichzeitig Ferrite auf jedes Kabel, das er erreichen konnte, und auch seine
  Fehlschläge hörten auf. Ein anderer Besitzer in #5526, bei dem Ferritperlen
  (Anbringungsort nicht angegeben) nicht halfen, stellt fest, dass das Ausschalten des
  Streifens offenbar jedes Mal wirkt; ein späterer Kommentator dort, mit 8.0.0,
  findet Z-Homing und Bettabtastung bei eingeschaltetem Streifen sehr unzuverlässig
  und hatte Ferrite noch nicht probiert; ein dritter hat die Fehlschläge weiterhin,
  bei ausgeschaltetem Streifen, montierten Ferritperlen und neu verlegter
  Verkabelung, und sagt, der Hersteller vermute den Kopf und habe ein Ersatzkabel
  zugesagt, ein Ergebnis steht noch aus; und beim oben beschriebenen Besitzer in #5518
  hörten die Fehlschläge der Referenzfahrt beim Druckstart damit auf. Zwei spätere
  Besitzer im Forumsthread schalteten nur den Streifen aus. Bei einem, dessen
  Mesh-Abtasten an den meisten Punkten viele Antastungen gebraucht und oft aufgegeben
  hatte, genügte
  danach an jedem Punkt eine einzige; bei ihm hatte die Referenzfahrt in Z zuvor auf
  Fehlkontakte deutlich über der Druckplatte reagiert, bis er das Kabel des Werkzeugkopfs
  auf Bitte des Supports neu verlegte. Beim anderen liefen
  Werkzeug-Offset-Kalibrierung und Mesh-Bed-Leveling zum ersten Mal zügig und ohne
  Fehlschlag. Beides sind frühe Ergebnisse, das erste nach einem einzigen Druck. Ob
  Ferrite am
  Kabel des Streifens selbst helfen, stützt sich auf einen einzigen Besitzer, dessen
  Ergebnis mehrere Änderungen vermischt, während das Ausschalten des Streifens bei
  niemandem versagt hat, der darüber berichtet hat. Es kostet nichts und lässt sich
  leicht rückgängig machen; das macht es zu einem günstigen Test, bevor Sie die
  Verkabelung öffnen.

Das Muster, im Druck fehlzuschlagen und aus dem Menü zu bestehen, passt sowohl zu den
Heizungen als auch zum Streifen, weil Besitzer beide beim Lauf aus dem Menü als
ausgeschaltet beschreiben; der Besitzer, der die Stromleitungen verdrillt hatte, deutete
es zunächst als Störung durch die Heizung. Der Besitzer in #5518 hat als Erster,
abgesehen von den eigenen Tests des Besitzers mit dem Streifen, an einer Maschine den
Streifen und die Düsenheizung auseinandergehalten: Die Referenzfahrt beim Druckstart
schlug mit ausgeschalteter Düsenheizung weiter fehl und bestand mit ausgeschaltetem
Streifen und normal arbeitender Heizung. Der Bericht erwähnt nur das Ausschalten der
Düsenheizung; den Streifen trennt er also nicht von der Bettheizung. Das ist eine
Maschine über drei oder vier Drucke, `provisional`.

!!! tip "Störungen von einer tatsächlich defekten Wägezelle unterscheiden"
    Ein Ferritkern behandelt elektrische Störungen. Er behebt keine defekte Wägezelle,
    und beide stellen sich fast identisch dar. Ein Besitzer hat sie sauber getrennt:
    Sein Abtastfehler **folgte einem Ersatz-Werkzeugkopf** über einen Tausch hinweg,
    während der ursprüngliche Kopf jedes Mal einwandfrei homte, auf einer neueren
    Controllerplatine. Störeinkopplung ist eine Eigenschaft der Maschine und ihrer
    Verkabelung; ein Fehler, der mit dem Werkzeugkopf mitwandert, sitzt im Werkzeugkopf.
    Siehe [diagonale Streifenbildung](diagonal-banding.md), wo dieser Tausch beschrieben
    ist. Wenn Ihre Platine neueren Datums ist und der Fehler mit dem Kopf mitwandert,
    wenden Sie sich an den Hersteller, statt Ferrite zu kaufen.

    Auch der umgekehrte Fall kommt vor. In
    [#5518](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5518) riet der
    Prusa-Support einem Besitzer, den Kopf zu tauschen, weil die Wägezelle defekt zu sein
    schien; vor dem Tausch beendete das Ausschalten der Statusleiste seine Fehlschläge
    der Referenzfahrt beim Druckstart über die vier Drucke seitdem (`provisional`, oben
    beschrieben). Sein Selbsttest meldet weiterhin Rauschen, solange der Extrudermotor
    eingeschaltet ist, was zu dem oben beschriebenen, davon getrennten Effekt des Motors
    passt; das allein ist kein Zeichen einer defekten Wägezelle (eine Schlussfolgerung).
    Bevor Sie einem Tausch des Kopfes zustimmen, schalten Sie die Leiste aus und brechen
    Sie den Selbsttest ab und starten Sie ihn neu; beides kostet nichts.

    Zwei neuere Fälle im
    [Thread zum Bed-Leveling](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/bed-leveling-issues-3/)
    sind noch offen. Der zweite Besitzer der Berichte zum zweiten Versuch oben zeigte dem
    Support Fotos und ein Video seiner stark schwankenden Wägezellenwerte; der Support
    schickte ein neues Kopfkabel, das nichts änderte, obwohl er es locker verlegte, fern
    vom Motor und von der Verkabelung auf der Rückseite, und sein Kopf geht nun an den
    Hersteller zurück. Dass ein neues Kabel auf neuem Weg nichts änderte, deutet weg vom
    Kabelweg und hin zum Kopf, eine Schlussfolgerung; das Ergebnis steht noch aus. Einem
    anderen Besitzer unter 8.0.0, bei dem das Mesh-Bed-Leveling an jedem Punkt wiederholt
    danebenlag, bis der Druck abbrach, hat der Support Teile geschickt, ohne dass er sagt,
    welche. Jeder davon ist ein einzelner Bericht, `provisional`.

    Ein Bericht aus einem anderen Thread endete mit einer Hardwarelösung statt mit einer
    Störung als Ursache. Ein Besitzer unter 6.6.0 und 6.6.1, dessen Wägezellentest immer wieder vor instabilen
    Messwerten warnte — obwohl ein Druck auf die Düse nach dem Wegklicken der Warnung
    trotzdem registriert wurde — und dessen Drucke mit dem Werkzeug-Offset-Fehler 36130
    abbrachen,
    [führte das Problem schließlich auf ein defektes Teil zurück](https://forum.prusa3d.com/forum/ceske-forum-obecna-diskuze-oznameni-a-novinky/core-one-indx-tool-offset-out-of-bounds-36130-loadcell-test-issue/),
    das er als Werkzeughalter bezeichnet und beim Hersteller reklamiert hat; seitdem
    funktioniert alles. Auf die Warnung im Wägezellentest kommt der Beitrag nicht
    zurück; dass auch sie verschwand, folgt aus dem „alles“, ausdrücklich gesagt wird es
    nicht. Ein Ferrit wird im Beitrag nicht erwähnt. Aus dem Beitrag geht
    nicht hervor, welche Baugruppe gemeint ist, daher ist dieser Bericht `provisional`.
    Derselbe Fall erscheint unter
    [Werkzeug-Offset-Kalibrierung schlägt fehl](offset-sensor-board-failure.md).

    Ein weiterer Besitzer im Thread zum Bed-Leveling, dessen Wägezelle bei der
    Kalibrierung verrauscht war und dessen Drucke immer wieder an Mesh-Fehlschlägen und
    am Hotend-Aufheizfehler 36202 scheiterten, lockerte die Schraube der Kabelklemme am
    Kopf und hatte danach ein zügiges, sauberes Mesh; er verdächtigte die Klemme, die
    Leitungen zu quetschen. Einen Tag später stellte er fest, dass der Kopf zwei seiner
    Werkzeuge manchmal nur oben hielt und sie unten lose hingen, und verdächtigt auch das.
    Ein nicht richtig sitzendes Werkzeug ist eine mechanische Ursache, keine Störung, und
    der Aufheizfehler ist der unter
    [Werkzeugerkennung](tool-detection-ringdown-decay.md) behandelte. Das ist ein
    einzelner Bericht mit zwei möglichen Ursachen, von denen keine geprüft ist,
    `provisional`.

!!! note "Eine dritte Ursache: Homing, das nach bestandener Kalibrierung fehlschlägt"
    Firmware 6.9.1, am 2026-09-25 als stabile Version erschienen, nennt eine
    Homing-Korrektur für Drucker, die ihre erste Homing-Kalibrierung bestanden, beim
    späteren erneuten Homing aber scheiterten. Die von Prusa beschriebene Änderung
    betrifft die Motorströme; ein Prusa-Entwickler erklärte später in
    [#5520](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520), sie solle
    verhindern, dass bei manchen Druckern die Riemen beim Homing durchrutschen, weil der
    Motor, der die Position hält, dem anschlagenden Motor nicht standhalten konnte. Die
    [Release Notes](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1)
    nennen keine Achse, doch die einzige Änderung an Motorströmen im Firmware-Repository
    zwischen der Beta und der stabilen Version
    ([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1))
    betrifft das diagonale XY-Homing, nicht das Z-Abtasten mit der Wägezelle. Die Notes
    sagen zudem nichts über die Wägezelle oder das Heizelement; das ist also ein von
    dieser Seite getrennter Fehler und keine Behebung für ihn. Passen Ihre Homing-Fehler
    zu dieser Beschreibung statt zum Muster oben — Fehlschlag nur bei heißem Hotend, die
    Düse hält sichtbar vor der Druckplatte an —, aktualisieren Sie die Firmware, bevor
    Sie einen Ferrit anbringen, lesen Sie aber zuerst den nächsten Absatz. Das stützt
    sich allein auf die Release Notes, das Firmware-Repository des Herstellers und diese
    Erklärung, `provisional`: Bisher hat kein Besitzer berichtet, dass die Korrektur
    seine Homing-Fehler behoben hat.

    Besitzer berichten von etwas, das wie eine Nebenwirkung derselben Änderung aussieht,
    in [#5520](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520), in einem
    [Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/homing-shows-early-endstop-detected-message/)
    und in [einem weiteren](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/gantry-squaring-failing/):
    Seit 6.9.1 zeigt das Homing mehrmals die Meldung `Endstop early trigger` und dauert
    länger. Bei manchen wird es trotzdem abgeschlossen, und Drucke laufen normal; bei
    anderen schlägt die Homing-Kalibrierung fehl, was die Einrichtung stoppt. Die
    Homing-Kalibrierung nach dem Update erneut auszuführen, Prusas erster Vorschlag, half
    nicht; die Rückkehr zur 6.9.1-Beta oder zu 6.9.0 beendete es bei den meisten
    Besitzern, die berichten, es versucht zu haben. Einer sah es unter 6.9.0 weiterhin,
    wenn auch seltener, ein anderer hatte auf der Beta während Drucken zeitweise noch
    langsame Referenzfahrten. Mehrere führten nach der Rückkehr die
    Homing-Kalibrierung erneut aus. Prusa gibt an, dies an den Druckern, an denen die
    Änderung getestet wurde, nicht gesehen zu haben, hat erklärt, den Berichten
    nachzugehen, und hat Besitzer, die es betrifft, gebeten, vorerst bei der früheren
    Firmware zu bleiben; der Kommentar nennt 6.9.1, während die Besitzer zur 6.9.1-Beta
    oder zu 6.9.0 zurückgekehrt waren. Inzwischen hat Prusa betroffene Besitzer um
    Fotos der Etiketten ihrer X- und Y-Motoren und um ein Homing-Log gebeten, um es auf
    bestimmte Motorchargen einzugrenzen. Mit beiden verzichtet man auch auf den
    Assistenten zur Rechtwinkligkeit des Portals, der laut dem Vergleich oben erst nach
    der Beta hinzukam, und auf die Sicherheitskorrekturen, die laut den
    [Notes zu 7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0)
    in 7.0.0 und später enthalten sind; die Notes zu 6.9.2 nennen keine
    Sicherheitskorrektur.
    Besitzer berichten dasselbe unter 7.0.0, 7.0.1 und 8.0.0, mehrere davon unter 8.0.0,
    und Besitzer von Core One+ ohne INDX berichten es inzwischen nach dem Wechsel von
    6.8.1 auf 7.0.0 oder 8.0.0. Die Notes zu 7.0.0 auf GitHub führen die Homing-Korrektur
    aus 6.9.1 für diese Drucker erneut auf, und im Quellcode behalten 7.0.0, 7.0.1 und
    8.0.0 den niedrigeren Strom aus 6.9.1 in der
    [Konfiguration des Core One](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE_adv.h)
    bei, die auch der INDX verwendet, ohne die Messfahrten beim Homing zu ändern
    ([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0)).
    Im
    [Quellcode von 6.9.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/homing_corexy.cpp)
    kennzeichnet diese Meldung eine Messfahrt beim X/Y-Homing, die zu früh angehalten hat
    und wiederholt wird; die Messung gibt erst auf, wenn die Wiederholungen ausgeschöpft
    sind. Sie stammt vom X/Y-Homing, nicht von der Wägezelle, und ist kein Zeichen einer
    Störung. Mehrere Besitzer, im Issue und in zwei getrennten Forumsthreads, machen die
    Meldung und die Wirkung der Rückkehr zu `reported`; dass der niedrigere Strom sie
    verursacht, war eine Schlussfolgerung, bis der Entwickler es unten selbst erklärte.

    Am 10. November 2026 schrieb ein Prusa-Entwickler in
    [#5520](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520), dass 8.0.0
    an diesem Fehler nichts geändert habe. Die Stromänderung aus 6.9.1 sei für eine
    Charge neuer Drucker gemacht worden, deren Homing sie behoben habe, und die älteren
    Drucker, an denen man sie erprobte, hätten das Problem nicht gezeigt. Auf den
    betroffenen Maschinen, so der Entwickler, lässt der niedrigere Strom die
    Blockiererkennung zu früh ansprechen. Am selben Tag hängte der Entwickler einen Build
    von 8.0.2-alpha an, mit je einer Datei für den INDX und für den Core One ohne ihn. Prusa
    signiert ihn, daher lässt er sich wie eine normale Version vom USB-Stick installieren.
    In diesem Build wählt die Homing-Kalibrierung den Strom selbst: Sie kalibriert
    zuerst mit dem niedrigeren Strom, wechselt nur dann zu einem höheren, wenn dieser
    Versuch scheitert, und speichert den gewählten Wert mit der Kalibrierung, sodass
    das gewöhnliche Homing nicht erneut sucht. Der gespeicherte Wert ändert sich erst,
    wenn die Homing-Kalibrierung im Kalibrierungsmenü erneut ausgeführt wird, nicht
    schon beim bloßen Homing. Ein Besitzer stellte am selben Tag ein Homing-Log aus der
    Alpha ein, und der Entwickler wertete es als Zeichen, dass die Korrektur greift. Es
    ist keine Veröffentlichung; zu diesem Datum ist 8.0.0 weiterhin die neueste
    Firmware für den INDX. Die Korrektur stützt sich auf das Wort des Herstellers und
    das Log eines Besitzers, `provisional`.

    Diese Änderung ist inzwischen ausgeliefert. Die stabile
    [8.0.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.2),
    veröffentlicht am 16. November 2026, enthält sie nicht: Ihre Notes nennen eine
    Korrektur für einen Absturz, wenn die Crash-Erkennung während des Homings auslöst,
    und nichts zur Homing-Kalibrierung. Prusa veröffentlichte die Änderung am selben
    Tag als
    [8.0.3-beta](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.3-beta)
    und am 2. Dezember in der stabilen
    [8.0.3](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.3),
    deren Notes sie so beschreiben wie zuvor der Entwickler: Die Kalibrierung sucht
    zuerst beim Standard-Motorstrom nach einer funktionierenden Empfindlichkeit und
    wiederholt die Suche bei einem zweiten Strom, wenn das scheitert, was länger
    dauert.
    [9.1.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0),
    veröffentlicht am 3. Dezember für die INDX-Drucker, folgt auf 8.0.3, und ihre
    Notes nennen keine weitere Änderung am Homing. Laut den
    [Notes zu 9.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.0.0),
    deren Änderungen 9.1.0 auf die Core One INDX bringt, soweit sie dort gelten,
    bietet die Meldung `HOMING CALIBRATION NEEDED` jetzt an, die Kalibrierung selbst
    zu starten, wenn sie außerhalb eines Drucks erscheint.

    In #5520 berichten mehrere Besitzer, dass die Homing-Kalibrierung mit der Alpha
    oder der Beta besteht, wo sie zuvor gescheitert war. Etliche von ihnen sehen die
    Meldung zum frühen Auslösen weiterhin, während der Kalibrierung und danach beim
    gewöhnlichen Homing, und einer sagt, sie sei nach einem ruhigen Anfang mit der
    Beta zurückgekehrt. Bei einem Besitzer verschoben sich nach der Kalibrierung mit
    der Alpha zwei Drucke stark, und er ging zurück auf 6.8.1; der Entwickler
    antwortete, ein solcher Versatz, nachdem die Kalibrierung beim höheren Strom
    gelandet ist, sehe nach dem Durchrutschen der Riemen aus, das der niedrigere Strom
    verhindern sollte. Am 23. November schrieb der Entwickler, das verbleibende frühe
    Auslösen sei mit der Beta zu erwarten, und Prusa habe die Analyse eines
    Mitwirkenden aus der Community durchgesehen und für stichhaltig befunden: Während
    der Kalibrierung wird die Blockiererkennung scharf geschaltet, solange der Motor
    noch beschleunigt. Prusa wolle diese Änderung an eigenen Druckern testen und sie,
    wenn sie sich bewährt, übernehmen und die Suche mit zwei Strömen als Rückfallebene
    behalten; eine Version wurde nicht genannt. Besitzer mit inoffiziellen Builds, die
    diese Änderung enthalten, berichten von Kalibrierungen ohne die Meldung, wobei ein
    Drucker mit einer frühen Hauptplatine eine weitere Änderung aus dem Test-Build
    eines anderen Mitwirkenden brauchte. Ein Besitzer, der die unveränderte 9.1.0 mit
    zwei solchen Builds verglich, bestand die Kalibrierung mit allen dreien, mit
    vielen frühen Auslösungen unter der unveränderten 9.1.0 und wenigen oder keinen
    unter den anderen. Nichts von dieser weiteren Arbeit steckt am 9. Dezember 2026 in
    einem Release.
    Dass die Kalibrierung mit zwei Strömen ausgeliefert wurde, ist Herstellerangabe;
    wie gut sie wirkt, stützt sich auf Besitzer in einem einzigen Issue,
    `provisional`.

    **9.2.0 behebt laut Prusa die verbliebene Ursache.** Die
    [Notes zu 9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0),
    zum stabilen Release vom 17. Dezember 2026, sagen, die Kalibrierung habe schon
    begonnen, auf das Ende einer Achse zu achten, während der Motor noch beschleunigte,
    und dadurch zu früh stoppen können; jetzt wartet sie auf die volle
    Geschwindigkeit. Am Core One probiert sie außerdem einen verschobenen Bereich von
    Empfindlichkeitswerten. Laut den Notes bleibt die gespeicherte Kalibrierung beim
    Update erhalten; braucht das Homing weiterhin mehrere Versuche, führen Sie die
    **Homing Calibration** unter *Control → Calibrations & Tests* erneut aus. Prusa hat
    #5520 nach dem Release geschlossen. Ein Besitzer berichtet dort, unter 9.2.0 noch
    einige Early-Endstop-Meldungen zu sehen, aber viel schneller durchzukommen, und ein
    anderer, der ohne die Änderung nicht kalibrieren konnte, ist mit dem Ergebnis
    zufrieden. Die Behebung ist Herstellerangabe; wie gut sie wirkt, stützt sich auf
    diese Schilderungen in einem einzigen Issue, `provisional`.

Wenn nichts davon hilft, insbesondere wenn der Fehler nur bei eingeschalteter Heizung
auftritt und Sie eine frühe Platinenrevision haben, führt der Weg über einen
Hardwaretausch beim Hersteller. Ein Besitzer berichtete stattdessen von Erfolg damit,
die Verkabelung am Controllerstecker in geerdete Abschirmfolie zu wickeln, was mit
derselben Grundursache vereinbar ist.

TODO(verify): die Rohwertbereiche der Wägezelle, die eine gesunde von einer betroffenen
Maschine unterscheiden. Der Summary-Thread nennt für beide je ein Band an Ruhewerten, und
diese Zahlen würden diese Seite weit diagnostischer machen — sie müssen aber vor einer
Veröffentlichung gegen die Firmware geprüft werden, denn ein Leser wird anhand von ihnen
entscheiden, ob seine Maschine defekt ist.

!!! note "Das ist eine Abmilderung, keine Behebung"
    Der Hersteller hat den Ferrit als Behelfslösung und nicht als Behebung beschrieben,
    und eine firmwareseitige Verbesserung der Wägezellenauswertung ist Berichten zufolge
    in Arbeit. Weder die Release Notes zu 6.9.0 noch die zu 6.9.1 beschreiben eine
    Änderung daran, wie das Wägezellensignal gefiltert oder bewertet wird. Die
    [Release Notes zu 6.9.1-beta](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1-beta)
    geben der Werkzeug-Offset-Kalibrierung allerdings mehr Versuche beim Z-Abtasten. Die
    Notes der stabilen Version wiederholen das nicht, aber die stabile 6.9.1 baut auf
    dieser Beta auf: Im Firmware-Repository fügt sie dem Beta-Tag
    [15 Commits](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1)
    hinzu, von denen keiner den Code der Werkzeug-Offset-Kalibrierung betrifft. Das
    ergibt sich aus der Release-Historie, nicht aus den Notes. Mehr Wiederholungen geben
    einem verrauschten Antippen mehr Gelegenheiten,
    durchzugehen; gegen das Rauschen selbst tun sie nichts.
    [6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2),
    erschienen am 2026-10-07, fügt die Filament-Voreinstellungen für PVA und BVOH
    hinzu, die 6.9.1 angekündigt, aber nicht enthalten hatte, und ändert sonst nichts,
    was einen INDX betrifft
    ([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)),
    also auch nichts an dem, was diese Seite beschreibt.
    7.0.0, 7.0.1 und 8.0.0 erschienen zuerst am 2026-10-15, am 2026-10-19 und am
    2026-10-22 auf der
    [Download-Seite](https://help.prusa3d.com/downloads/core-one-indx); den Quellcode
    hat Prusa am 2026-11-03 auf GitHub veröffentlicht, mit ausführlicheren Notes
    ([7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0),
    [7.0.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1),
    [8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0)).
    Keine der beiden Fassungen der Notes nennt etwas dazu, wie das Wägezellensignal
    gefiltert oder bewertet wird, und ebenso wenig zum Selbsttest, zum Extrudermotor nach
    einem Werkzeugwechsel oder zur Statusleiste, und der Quellcode bestätigt das
    ([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0)):
    Zwischen 6.9.2 und 8.0.0 ändert sich am Wägezellencode nur ein Kommentar, und seine
    Toleranz für Messwerte, deren Zeitstempel der Uhr der Hauptplatine leicht vorauslaufen,
    bleibt bestehen; geändert wird, wie die Kopfplatine, die sie sendet, mit dieser Uhr im
    Takt gehalten wird, und zwar so, dass ihre Zeitstempel nicht mehr vorauslaufen. Die
    Auswertung des Abtastens verliert nur eine Rückfallregel, mit
    der die Düsenreinigung beim letzten Versuch eine verworfene Berührung annehmen konnte,
    und der LED-Code ändert sich nur in Include-Pfaden und durch eine Umstrukturierung der
    Farbumrechnung, nicht im Verhalten. Nichts im Code für Abtasten, Referenzfahrt, Mesh
    oder Selbsttest schaltet den Streifen aus; laut Code gilt diese Abhilfe also auch unter
    8.0.0, eine Schlussfolgerung. Die zusätzlichen Z-Abtastversuche am Offset-Sensor aus
    der 6.9.1-Beta sind auch in 7.0.0 und 8.0.0 enthalten. In 8.0.0 wiederholt die
    Werkzeug-Offset-Kalibrierung nach einer fehlgeschlagenen Reinigung oder einer
    verworfenen Berührung der Druckplatte nur noch das Werkzeug, das fehlschlug, statt des
    ganzen Durchgangs, wie es eine fehlgeschlagene Messung über dem Sensor schon zuvor tat;
    drei Arten von Fehlschlag bekommen einen eigenen Bildschirm, die übrigen teilen sich
    36130, siehe [was die Standard-Firmware 8.0.0 zeigt](../codes.md#stock-800). Wie die
    zusätzlichen Versuche macht das ein fehlgeschlagenes Antippen leichter zu verkraften;
    gegen das Rauschen tut es nichts. Die einzige Korrektur in 7.0.1 betrifft das Einfrieren des
    INDX beim Start auf dem Bereitschaftsbildschirm des Offset-Sensors. Der Effekt des
    Extrudermotors wurde unter 7.0.0 gemessen. Wenn
    Sie dies deutlich nach dem oben genannten Datum lesen, prüfen Sie, ob eine neuere
    Firmware das Problem behoben hat, bevor Sie Hardware ergänzen.

## Verifizierung

`reported` (mehrfach berichtet) — unabhängig voneinander in mehr als einem Thread von
verschiedenen Besitzern beschrieben.

In [Düse berührt beim Abtasten das Bett nicht](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-not-touching-bed-during-probing/)
berichtet ein Besitzer von einem Abtastvorgang, bei dem die Düse weit über der
Druckplatte blieb, an einer Maschine, die alle Einrichtungskalibrierungen bestanden
hatte; nach dem Anbringen eines Ferritkerns am Hauptkabel bestätigt er, dass das Abtasten
korrekt zu arbeiten begann. Ein zweiter Besitzer im selben Thread berichtet von einem
Vorfall mit zu hohem Abtasten und brachte vorsorglich einen Kern an, ohne Verschlechterung.
Der Mechanismus, die Bestätigung durch den Hersteller und die Ringkern-Variante stammen aus
der [Zusammenfassung häufiger Probleme](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/a-summary-of-common-indx-problems/),
einer Verdichtung einer inzwischen offline genommenen Community-Wissensdatenbank.

Wo die Quellen schwächer sind: Der in der Zusammenfassung beschriebene kontrollierte
A/B-Test (Fehlschlag ohne Kern, Funktion mit Kern, erneuter Fehlschlag nach Entfernen)
ist dort aus zweiter Hand berichtet und im Forumsbestand nicht gesondert nachweisbar. Die
Wertebänder der Wägezelle und die Ferritspezifikationen haben nur eine Quelle und werden
oben zurückgehalten. Für den Selbsttest, der beim zweiten Versuch besteht, gibt es
inzwischen zwei Berichte an verschiedenen Stellen, und Prusa konnte den ersten nicht
nachstellen. Der Effekt des Extrudermotors auf den Selbsttest findet sich inzwischen in
zwei getrennten Issues, eines davon unter 7.0.0, und ein weiterer Besitzer im ersten
bestätigt den Teil mit Abbrechen und zweitem Versuch; der Firmware-Quellcode ist damit
vereinbar und in diesem Punkt bis 8.0.0 unverändert, aber Prusa hat ihn nicht
bestätigt, keiner der beiden früheren Besitzer hat ihn geprüft, und seine Verbindung
zu Fehlschlägen beim Druckstart ist unbewiesen: Bei
einem Besitzer hörten die Fehlschläge beim Druckstart mit ausgeschalteter Statusleiste
auf, nicht mit ausgeschaltetem Motor. Die Referenzfahrt vor dem zweiten Versuch, die
Prüfung mit wiederholtem Mesh, die Fälle mit Abtasten hinten rechts, die Reklamation
beim Hersteller, der angeratene Tausch des Kopfes, der Kopf, der nun zurückgeht, nachdem
ein neues Kabel nichts änderte, die unter 8.0.0 geschickten Teile, die Kabelklemme und
die lose gehaltenen Werkzeuge sowie der Fall der Werkzeugerkennung
unter „Verwandte Seiten“ sind jeweils ein einzelner Bericht. Keiner dieser Besitzer hat
einen Ferrit angebracht; sie stärken oder schwächen die Argumente dafür also nicht. Die
Verkabelung der Bettheizung und die Stromleitungen des Werkzeugkopfs stammen aus einem
Forumsthread, wobei die Besitzer meist mehrere Dinge gleichzeitig geändert haben. Die
Statusleiste stammt aus zwei Issues und demselben Thread; die Tests des ersten Besitzers
liefen teils auf veränderter Firmware, doch beendete das Ausschalten der Leiste die
Fehlschläge bei verschiedenen Besitzern in beiden Issues und im Forumsthread bei einem
Besitzer zusammen mit anderen Änderungen sowie bei zwei weiteren für sich allein, wenn
auch als frühe Ergebnisse, das erste nach einem einzigen Druck, was diesen Teil zu
`reported` macht. Ob Ferrite am
Kabel der Leiste selbst helfen, stützt sich auf einen einzigen Besitzer, dessen Ergebnis mehrere
Änderungen vermischt. Die Homing-Meldung zum frühen Auslösen berichten mehrere Besitzer
in einem Issue und zwei Forumsthreads. Die Homing-Korrektur stützt sich auf die Release
Notes, das Firmware-Repository des Herstellers und die Erklärung eines Entwicklers,
nicht auf Berichte von Besitzern. Was 7.0.0, 7.0.1 und 8.0.0 hier und beim Homing
ändern, stammt aus ihrem Quellcode und ihren Notes auf GitHub, veröffentlicht am
2026-11-03; das ist eine Lesart des Codes, kein beobachtetes Ergebnis. Die
Homing-Änderung in 8.0.2-alpha ist nur im Kommentar des Entwicklers zu #5520
beschrieben, gestützt auf das Log eines Besitzers; ihr Quellcode war bei dieser Prüfung
nicht veröffentlicht. Dieselbe Änderung steht jetzt in Prusas Notes zu 8.0.3-beta und
8.0.3, auf die 9.1.0 folgt; der Quellcode von 8.0.3 und 9.1.0 wurde für diese Seite
nicht gelesen. Die Behebung in 9.2.0 stammt aus den Release Notes, gelesen am
28. Dezember 2026; auch ihr Quellcode wurde nicht gelesen. Jedes Ergebnis von Besitzern damit stammt aus #5520, einem einzigen
Issue, sodass ihre Wirksamkeit `provisional` bleibt.

## Verwandte Seiten

- [Werkzeug-Offset-Kalibrierung schlägt fehl](offset-sensor-board-failure.md) — anderer
  Sensor, anderer Fehler, oft mit diesem verwechselt
- [Oozing verdirbt Bettabtastung und Werkzeugkalibrierung](oozing-during-probing-and-calibration.md)
  — eine völlig andere Ursache mit überlappendem Symptom, die auszuschließen sich lohnt.
  Wenn sich vor dem Kontakt Material an der Düse ansammelt, ist es die andere.
- [Werkzeug-Offset-Kalibrierung schlägt fehl: Bett in Z nicht ausgerichtet](tool-offset-bed-z-alignment.md)
  — ein mechanischer Fehler, der an einer Maschine für Wägezellen-Störungen gehalten
  wurde; ein Ferritkern hat dagegen nichts ausgerichtet
- [Wen Sie kontaktieren](support-and-warranty-path.md) — falls es zu einer
  Ersatzteilanfrage kommt: zuerst Diagnose von Prusa, dann die Hardware von Bondtech.
- [Montagehinweise](../reference/assembly-notes.md) — wenn der Wägezellentest seit dem
  Aufbau der Maschine instabil war und nie funktioniert hat, behandeln Sie es als
  Aufbaufrage, bevor Sie es als Störungsfrage behandeln.
- [Phantom-Werkzeuge, „Werkzeug nicht erkannt“ und Park-Fehler](tool-detection-ringdown-decay.md)
  — wie der Kopf ein eingesetztes Werkzeug erkennt. Ein Erkennungsfehler kann den
  Wägezellentest ebenfalls stoppen, ohne ein Wägezellenfehler zu sein: In
  [einem Bericht](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/loadcell-test-tool-crash-on-calibration/)
  unter 6.9.1 nahm der Testschritt ein Werkzeug auf und fuhr es gegen die anderen Docks,
  und der Besitzer stellte fest, dass der Drucker ein eingesetztes Werkzeug nie erkannte
  (`provisional`). Eine Prüfung der Verkabelung des Kopfes ergab nichts; Prusa tauschte
  daraufhin den Werkzeugkopf aus, und mit dem neuen funktioniert laut dem Besitzer alles
  wie erwartet. Der Fehler lag im Kopf, und nichts im Bericht deutet auf eine Störung.
