---
title:        Kommentierter G-Code für Start, Schichtwechsel und Werkzeugwechsel
confidence:   measured
updated:      2026-12-12
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       unknown
nozzle:       unknown
firmware:     6.9.0+16311
sources:
  - https://github.com/prusa3d/Prusa-Firmware-Buddy
  - https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112
  - https://reprap.org/wiki/G-code
  - https://docs.duet3d.com/User_manual/Reference/Gcodes
  - https://blog.prusa3d.com/better-prints-easier-use-prusa-xl-core-one-l-and-core-one-gen-2-our-big-product-update_137539/
  - https://github.com/SimplyPrint/slicer-profiles-db
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.0...v6.9.1
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.10.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.11.ini
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5508
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/tool_offset_calibration/tool_offset_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/49
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.12.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/GCode/GCodeProcessor.cpp
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.10.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.10.1/ProjectOptions.cmake
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.10.1/src/gui/MItem_hardware.hpp
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.13.ini
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/PlaceholderParser.cpp
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.6.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.7.ini
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/config/M200-M205.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/G750.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/nozzle_cleaner/nozzle_cleaner.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/control/T.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.14.ini
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/libslic3r/PrintConfig.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE.h
  - https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha13
  - https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-printer-coreone-indx.yaml
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.15.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.17.ini
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/temperature/M104_M109.cpp
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/Extruder.cpp
  - https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/resources/data/printer_gantries/geometries.json
superseded_by:
source_sha:   c38d348f3b24a4e105d180a64e44a576e020aa048f329542fbf1e93625867423
---
# Kommentierter G-Code für Start, Schichtwechsel und Werkzeugwechsel

!!! info "Dies ist das Serienprofil, wortgetreu wiedergegeben"
    Alles Folgende ist Prusas eigenes PrusaSlicer-Profil für den Core One INDX auf
    Firmware 6.9.0 — keine Anpassung. Wenn Sie 6.9.0 einsetzen, ist das genau das, was
    Sie bereits haben, bevor Sie irgendetwas ändern.

    Genau deshalb lohnt die Lektüre. Die Werte sind die ausgelieferten Voreinstellungen
    und nicht die Abstimmung eines einzelnen Anwenders; wer versteht, was jeder Block
    tut, weiß, was die Maschine bei jedem Druck tatsächlich tut, und hat eine
    Ausgangsbasis, gegen die sich eigene Änderungen vergleichen lassen.

    Das Verhalten der Befehle ist gegen den Quellcode der Prusa-Firmware verifiziert. Das
    Profil selbst ändert sich zwischen Firmware-Versionen, prüfen Sie also die oben
    genannte Version gegen Ihre — das Profil von 6.6.3 wich an mehreren Stellen von
    diesem ab.

!!! warning "Für 6.9.0 geschrieben; die Firmware ist inzwischen bei 8.0.0"
    Firmware 6.9.1 erschien am 25. September 2026 als stabile Version, 6.9.2 folgte am
    7. Oktober, 7.0.0 am 15. Oktober, 7.0.1 am 19. Oktober und 8.0.0 am 22. Oktober. Die
    Blöcke auf dieser Seite sind weiterhin das Profil von 6.9.0 und wurden bewusst nicht
    an spätere Versionen angepasst. Prusas Profilpaket 2.5.10 vom 17. September liefert
    diese Blöcke unverändert aus. Ebenso 2.5.11, das am 2. Oktober, eine Woche nach
    6.9.1, in Prusas Profil-Repository erschien: Alle fünf INDX-Blöcke sind mit denen
    aus 2.5.10 identisch, und die `M115`-Zeile nennt weiterhin 6.9.0. **Paket 2.5.12 vom
    15. Oktober ist das erste, das sie ändert**, und 2.5.13 vom 22. Oktober ändert sie
    erneut, während 2.5.14 vom 2. November sie so lässt, wie 2.5.13 sie hatte. Von den
    fünf Paketen seither ändern 2.5.15, 2.5.17 und 2.5.19, das letzte vom 10. Dezember,
    sie jeweils erneut; siehe den Hinweis unten. Weicht das Profil in Ihrem Slicer von
    dem hier gezeigten ab, ist Ihres das aktuelle.

    Die Firmware-Seite wurde gegen den öffentlichen Quellcode geprüft, durch einen
    Vergleich [der Release-Tags 6.9.0 und 6.9.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.0...v6.9.1).
    Kein hier kommentierter Befehl hat seine Bedeutung geändert, und `M574` hat weiterhin
    keinen Handler. Zwei verhalten sich intern anders:

    - `G427` tastet kühler an, die Temperatur ist jetzt in der Firmware nach oben
      begrenzt, und beim Antasten des Offset-Sensors sind mehr Versuche für einen
      gültigen Messwert erlaubt. Diese Versuchszahl ist fest einkompiliert. Sie ist nicht
      das Argument `P`, das weiterhin festlegt, wie viele Antastungen gemittelt werden,
      und der Handler, der `R` und `P` ausliest, ist unverändert.
    - Die Park-Routine hinter `G27` hebt Z schneller an, wenn sie sich vom Bett
      wegbewegt, und es gibt eine Korrektur daran, wie `W3` auswählt, welche
      Werkzeug-Parkposition verwendet wird — die Release Notes erwähnen sie nicht.

    6.9.2 ändert daran nichts. Laut einem Vergleich
    [der Release-Tags 6.9.1 und 6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)
    fügt es die PVA- und BVOH-Filament-Presets des Druckers hinzu, die die Release Notes
    von 6.9.1 angekündigt hatten, die im Build dieser Version aber fehlten, und
    berührt keinen G-Code-Handler.

    Prusa hat am 3. November Release-Tags und Quellcode für 7.0.0, 7.0.1 und 8.0.0
    veröffentlicht, und ein
    [Vergleich der Tags 6.9.2 und 8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0)
    erweitert die Prüfung bis einschließlich 8.0.0. (Bis November konnte diese Seite die
    Befehlserläuterungen nur bis 6.9.2 verifizieren.) Für die hier kommentierten Befehle
    ergibt er:

    - `M574` und `M573` haben weiterhin keinen Handler, und keiner der drei Quellbäume
      erwähnt einen der beiden; siehe den Hinweis zu `M574` unten.
    - `G27` hat denselben Handler, und `W3` wählt dieselbe Werkzeug-Parkposition. Die
      einzige INDX-Änderung am Park-Code verschiebt die Lade- und Entladepositionen für
      Filament um den kalibrierten Versatz des Düsenreinigers, und die nutzt `G27 W3`
      nicht.
    - `G427` hat denselben Handler, liest `R` und `P` wie bisher und wählt seine
      Antasttemperatur mit demselben Code. 8.0.0 ändert, was geschieht, wenn die Schritte
      eines Werkzeugs fehlschlagen. Eine fehlgeschlagene Reinigung oder Antastung des
      Druckblechs, die bisher den ganzen Durchgang neu startete, wiederholt nun nur dieses
      Werkzeug, wie es eine fehlgeschlagene Messung am Sensor schon vorher tat. Drei
      solcher Fehler erhalten einen eigenen Bildschirm, ein nicht aufgenommenes Werkzeug
      (36146), ein nicht gefundener Sensor (36144) und ein Sensorfehler (36145); die
      übrigen, darunter Fehler beim Reinigen und beim Antasten des Druckblechs, teilen sich
      den allgemeinen Bildschirm 36130
      ([Hinweise](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0),
      [Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp),
      [Bildschirme von Stock-8.0.0](../codes.md#stock-800)).
    - `G12` führt für `S90`, `S30` und `S91` dieselben INDX-Sequenzen aus; die Änderungen
      am Handler betreffen den Nozzle Cleaner Lite, der im INDX-Build nicht enthalten ist.
    - `G29` erhält in 7.0.0 einen zusätzlichen Schritt. Stellt das Antasten ein zu unebenes Bett
      fest, führt die Firmware nun einmal von sich aus ihre Z-Achsen-Ausrichtung durch,
      tastet erneut an und fragt Sie nur, wenn das fehlschlägt
      ([Hinweise zu 7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0),
      [Quellcode von `G29`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/bedlevel/ubl/G29.cpp)).
      `G29 P1` unten kann also nun eine Z-Ausrichtung einschließen.
    - `M204` erhält einen Parameter `F`; siehe unten.

    Die übrigen hier kommentierten Handler sind entweder unverändert oder so geändert,
    dass die Zeilen des Profils weiterhin tun, was sie taten. Zwei
    Einträge in den
    [Versionshinweisen](https://help.prusa3d.com/downloads/core-one-indx) zu 7.0.0
    liegen nahe an dieser Seite, und beide sind als Übernahmen aus früheren Versionen
    gekennzeichnet. Das schnellere Anheben von Z beim Parken, gekennzeichnet mit 6.9.1
    und 6.10.2, ist die `G27`-Änderung, die schon 6.9.1 brachte. Die verbesserte
    Reinigung mit dem Nozzle Wiper, gekennzeichnet mit 6.10.1, stammt aus der
    Firmware-Linie des XL, in der
    [6.10.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.10.1)
    den Nozzle Wiper als Hardware des XL+ einführte. Laut einem Kommentar im
    [Quellcode des Hardware-Menüs](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.10.1/src/gui/MItem_hardware.hpp)
    dieser Version heißt der Abstreifer intern Nozzle Cleaner Lite, und in ihren
    [Build-Optionen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.10.1/ProjectOptions.cmake)
    ist das eine von der Reinigungsstation des INDX getrennte Funktion, die für den INDX
    nicht gebaut wird. Keiner der beiden Einträge ist neu in 7.0.0. Nur ein neuer Eintrag
    nennt den Düsenreiniger: Lade- und Entladepositionen nutzen nun dessen kalibrierten
    Versatz. Er betrifft die eigenen Lade- und Entladebewegungen der Firmware, und der
    Quellcode bestätigt das: Die Änderung beschränkt sich auf diese beiden Parkpositionen
    ([Quellcode zum Parken](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp)).
    Die `G12`-Sequenzen, die das Profil aufruft, rechneten über `G750` bereits vom
    kalibrierten Ursprung des Reinigers aus und sind unverändert
    ([Quellcode des Reinigers](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/nozzle_cleaner/nozzle_cleaner.cpp)).

    Auch zwei Einträge in den
    [Hinweisen](https://help.prusa3d.com/downloads/core-one-indx) zu 8.0.0, beide neu,
    berühren diese Seite. Der erste gibt `M204` einen Parameter `F`. Nach den
    ausführlicheren [GitHub-Versionshinweisen](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0)
    und dem [Handler](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/config/M200-M205.cpp)
    begrenzt er, wie stark der Filamentvorschub bei Druckbewegungen beschleunigen darf,
    also bei Bewegungen, in denen sich der Extruder zusammen mit X und Y bewegt, damit
    Pressure Advance keine abrupten Änderungen der Extrudergeschwindigkeit verlangt.
    Würde eine Bewegung die Grenze überschreiten, senkt der
    [Planer](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp)
    die Beschleunigung der ganzen Bewegung, ebenso die Kurvengeschwindigkeit an
    Übergängen neben einer Extrusion, nicht nur die des Extruders; Fahrbewegungen ohne
    Extrusion bleiben unberührt. Es ist ein einziger Wert für die ganze Maschine, nicht
    einer je Werkzeug, mit einem in die Firmware einkompilierten Standardwert. `F0`
    schaltet die Grenze ab, ein bloßes `M204` meldet sie nun mit, und laut den Hinweisen
    fällt sie nach einem Neustart auf den Standardwert zurück. Die `M204`-Zeilen des
    Profils setzen nur `S`, was `F` nicht berührt, und nichts in den Paketen 2.5.13 oder
    2.5.14 gibt `M204 F` aus; mit dem Serienprofil gilt also während des ganzen Drucks der
    Standardwert der Firmware. Ein Besitzer hat bereits um einen Schalter dafür in den
    Druckereinstellungen gebeten
    ([#5592](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5592)): Mit einem
    selbst gebauten Profil für eine große Düse mache sie seine Drucke deutlich länger, und
    er wolle nicht alle seine Dateien neu slicen, nur um eine `M204 F`-Zeile zu ergänzen.

    Der zweite Eintrag bremst flexibles Filament weniger stark ab als zuvor. Der
    [Quellcode der Vorschübe](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/feedrates/standard_feedrates_indx.cpp)
    zeigt, dass es ein Faktor ist, der auf filamentabhängige Extruderbewegungen
    angewendet wird, die die Firmware von sich aus ausführt, nicht aber auf
    G-Code-Bewegungen. Die GitHub-Versionshinweise, die für alle Drucker gelten, nennen
    Laden, Entladen, Spülen, Parken bei Pause und Fortsetzen, Werkzeugwechsel und
    Reinigen. Im INDX-Build wendet der Quellcode ihn auf mehrere Bewegungen an, darunter
    Laden und Entladen, auf die
    Extruderbewegungen rund um Pause und Fortsetzen, auf den automatischen Rückzug, auf
    den Rückzug rund um das Leeren des Abfallbehälters und auf das Spülen in den eigenen
    Sequenzen des Reinigers. Nur der Werkzeugwechsler-Code des XL nutzt ihn bei einem
    Werkzeugwechsel; der Werkzeugwechsel des INDX führt seine eigenen Extruderbewegungen,
    die die Werkzeugverriegelung öffnen und schließen, mit festen Geschwindigkeiten aus
    ([Quellcode des INDX-Werkzeugwechsels](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp)).
    Keine Zeile des Profils ist betroffen: Die drei `G12`-Sequenzen, die es aufruft,
    bewegen nur X und Y, sein `G27` übergibt eine eigene Rückzugsgeschwindigkeit, seine
    `G750`-Bewegungen fordern die Anpassung nicht an, und seine Spülbewegungen sind
    eigener G-Code. (Bis November beschrieb diese Seite die Änderung nach den kürzeren
    Hinweisen auf der Download-Seite so, als betreffe sie nur die Düsenreinigung.)

    TODO(verify): der Standardwert von `M204 F` am INDX; die GitHub-Versionshinweise zu
    8.0.0 und der Quellcode nennen ihn beide, und er wird hier zurückgehalten, bis er an
    Hardware geprüft ist.

!!! note "Die Pakete 2.5.12 bis 2.5.19 haben drei dieser Blöcke geändert, nachdem diese Seite entstand"
    Prusas Profilpaket 2.5.12, eingecheckt am 15. Oktober 2026, dem Tag, an dem Firmware
    7.0.0 erschien, nennt in seinem
    [Änderungsprotokoll](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx)
    ein überarbeitetes INDX-Werkzeugwechsel-Skript und einen neuen
    Firmware-Versionshinweis. Ein Vergleich
    [der Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.12.ini)
    mit 2.5.11 ergibt:

    - **Start:** Nur die `M115`-Zeile hat sich geändert. Sie nennt jetzt 6.9.2, als
      `M115 U6.9.2+16336`, statt des unten gezeigten 6.9.0, und nicht 7.0.0.
    - **Werkzeugwechsel:** an drei Stellen geändert, keine davon im Spülmuster.
        - Die Park-Zeile mit `G27` und vier Filamentbewegungen rund um den Wechsel sind
          jetzt von Kommentarzeilen `;EXCLUDE_E_START` und `;EXCLUDE_E_END` eingefasst:
          der Schub, der ein bereits vorgefülltes Werkzeug verriegelt, der Schub vor den
          Wischturm-Bewegungen und, auf beiden Pfaden, eine neue Bewegung, die
          zurückgibt, was `G27 R` beim Parken zurückgezogen hat. Der G-Code-Prozessor von
          PrusaSlicer liest diese Markierungen nur aus Kommentarzeilen und lässt die
          Extruderbewegungen dazwischen aus seiner Zählung des Filamentverbrauchs heraus
          ([Quellcode von PrusaSlicer 2.9.6](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/GCode/GCodeProcessor.cpp)).
          In 2.5.11 fehlte dem einzigen vorhandenen Paar, um den Verriegelungsschub, das
          Semikolon; es war also kein Kommentar, und der Prozessor reagierte nicht darauf.
        - Das Vorschieben vor dem Spülen ist bei einem bereits vorgefüllten Werkzeug in
          zwei Schritte geteilt: zuerst die Länge, die `G27 R` beim Parken zurückgenommen
          hat, dann der Rest. Die Summe ist unverändert; nur der erste Teil liegt
          innerhalb der Markierungen. Ein noch nicht vorgefülltes Werkzeug behält das
          einzelne Vorschieben. Der Wischturm-Pfad teilt sein Vorschieben auf dieselbe
          Weise.
        - Der Rückzug nach dem Spülen auf dem Pfad über die Reinigungsstation fügt das
          zusätzliche `+ 0.04` nicht mehr hinzu; siehe die Anmerkung dazu im Start-Block
          weiter unten. Der Rückzug im Start-Block selbst fügt es weiterhin hinzu.
    - **Vor dem Schichtwechsel, nach dem Schichtwechsel und Ende:** unverändert.

    Paket 2.5.13 folgte am 22. Oktober, dem Tag, an dem Firmware 8.0.0 erschien. Sein
    Änderungsprotokoll nennt ein aktualisiertes INDX-Skript für den Schichtwechsel und
    einen weiteren Firmware-Versionshinweis, und ein Vergleich
    [der Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.13.ini)
    mit 2.5.12 bestätigt das:

    - **Start:** wieder nur die `M115`-Zeile. Sie nennt jetzt 7.0.1, die Zwischenversion
      vom 19. Oktober, als `M115 U7.0.1+16905`, und nicht 8.0.0.
    - **Nach dem Schichtwechsel:** Jede der acht Prüfungen auf die PET-Familie im Abschnitt
      zum Dock-Lüfter erhält ein angehängtes `.*`, sodass das Muster
      `(PET|CPE|PCTG).*` lautet. Dadurch passt PETG wieder: Die Pakete 2.5.0 bis 2.5.6
      prüften auf `(PETG|PET)`, was PETG erfasste, und die Neufassung in 2.5.7 ließ es
      fallen; warum, erklärt der Abschnitt zum Schichtwechsel weiter unten.
    - **Vor dem Schichtwechsel, Werkzeugwechsel und Ende:** gegenüber 2.5.12 unverändert.

    Paket 2.5.14 folgte am 2. November. Ein Vergleich
    [der Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.14.ini)
    mit 2.5.13 zeigt alle fünf Blöcke unverändert, und die `M115`-Zeile nennt weiterhin
    7.0.1, nicht 8.0.0. Die einzige Änderung an den INDX-Druckerprofilen daneben ist eine
    in PrusaSlicer 2.9.7 neue Druckeroption, `used_filament_compensation`, nun für beide
    INDX-Modelle gesetzt: ein Faktor auf den Filamentverbrauch, den der Slicer als Länge,
    Volumen, Gewicht und Kosten meldet, der die Extrusionsbewegungen selbst unberührt lässt
    ([Quellcode von PrusaSlicer 2.9.7](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.7/src/libslic3r/PrintConfig.cpp)).
    Wie die Markierungen aus 2.5.12 betrifft er die Verbrauchszählung des Slicers, keine
    Bewegung des Druckers. Der INDX erhält einen eigenen Wert, den diese Seite nicht
    wiedergibt. Der Quellcode der Firmware 8.0.0 erklärt ihn. Dort liegen die
    voreingestellten Schritte pro Millimeter des INDX-Extruders absichtlich unter dem Wert,
    bei dem er genau die verlangte Länge fördert, ein normalisierter Fluss („normalised
    flow“, wie der Quellcode es nennt), den die Firmware bei ihren eigenen
    Servicebewegungen ausgleicht
    ([Quellcode der Konfiguration](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/include/marlin/Configuration_COREONE.h)).
    Der INDX-Faktor ist das gerundete Verhältnis dieser beiden Werte, so wie der Faktor des
    Core One mit einem Werkzeug das Verhältnis seines eigenen Paares ist. Er bringt die
    Verbrauchszählung des Slicers also in Einklang mit dem, was der Extruder tatsächlich
    fördert. Das ist aus dem Paket und dem Quellcode gelesen, nicht an einer Spule
    nachgewogen.

    Fünf weitere Pakete folgten zwischen dem 10. November und dem 10. Dezember, und drei
    davon ändern die Blöcke. Jedes wird hier mit seinem Vorgänger verglichen. Die
    `M115`-Zeile nennt in allen fünf 7.0.1.

    - **Paket 2.5.15 vom 10. November,** dessen
      [Änderungsprotokoll](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/index.idx)
      INDX-Unterstützung für die Düsen 0.25, 0.6 und 0.8 nennt, ändert zwei Blöcke
      ([Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.15.ini)).
        - **Start:** Der Rückzug nach dem Spülen fügt das zusätzliche `+ 0.04` nicht mehr
          hinzu; ab diesem Paket hat es also keiner der beiden Blöcke mehr. Siehe die
          Anmerkung dazu im Start-Block weiter unten.
        - **Werkzeugwechsel:** Das Spülen auf dem Pfad über die Reinigungsstation hängt
          jetzt vom Düsendurchmesser des kommenden Werkzeugs ab. Eine 0.8-Düse erhält
          ein eigenes, kürzeres Muster. Die anderen Größen behalten das bisherige, und
          0.25 und 0.6 erhalten davor je eine kurze Positionierbewegung. Das Spülen im
          Start-Block hat keine solche Verzweigung.
    - **Paket 2.5.16 vom 12. November** lässt alle fünf Blöcke, wie sie waren.
    - **Paket 2.5.17 vom 30. November** bringt den Core One L INDX, dessen Druckerprofile
      eine Kopie der Blöcke führen, die mit der des Core One nicht identisch ist; diese
      Seite behandelt die des Core One
      ([Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.17.ini)).
        - **Start:** Das Warten auf die Antasttemperatur lautet jetzt
          `M109 R{probe_temp}`, nicht mehr `M109 S{probe_temp}`. Mit `S` wartet die
          Firmware nur, solange die Düse aufheizt; mit `R` wartet sie auch darauf, dass
          eine Düse, die heißer als das Ziel ist, auf dieses abkühlt
          ([Quellcode von `M109`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/temperature/M104_M109.cpp)).
        - **Werkzeugwechsel:** Zwei Zahlen stehen ohne ihr abschließendes `.0` da, sonst
          ändert sich nichts.
    - **Paket 2.5.18 vom 2. Dezember** lässt alle fünf Blöcke, wie sie waren.
    - **Paket 2.5.19 vom 10. Dezember** nennt in seinem Änderungsprotokoll optimierte
      INDX-Skripte für Start und Werkzeugwechsel
      ([Datei](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini)).
        - **Start und Werkzeugwechsel:** Die Zeile nach dem Rückzug, der auf das Spülen
          folgt, hielt bisher einen einzigen Wert in `e_retracted` fest: die
          Rückzugslänge plus die zusätzliche Länge des Filaments beim Wiederanfahren
          nach einem Werkzeugwechsel. Jetzt hält sie dort nur die Rückzugslänge fest und
          legt den Zusatz in einer zweiten Variable ab, `e_restart_extra`. Im
          Werkzeugwechsel-Block betrifft das den Pfad über die Reinigungsstation; der
          Wischturm-Pfad hält wie zuvor nur die Rückzugslänge fest. PrusaSlicer liest
          beide Variablen nach dem Skript zurück, und sein nächstes Vorschieben schiebt
          ihre Summe heraus
          ([Quellcode von PrusaSlicer 2.9.8](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/Extruder.cpp)).
          Die beiden Werte, die das Skript jetzt meldet, ergeben zusammen den einen, den
          es zuvor meldete; der Slicer führt den Zusatz nun als Zusatz, nicht als
          zurückgezogene Länge. Zuvor ließ das Skript `e_restart_extra` auf dem Wert,
          den der Slicer für dieses Werkzeug ohnehin führte.
        - **Vor dem Schichtwechsel, nach dem Schichtwechsel und Ende:** unverändert.

    Neben den Blöcken ändert 2.5.19 Einstellungen, die die Blöcke lesen. Die zusätzliche
    Länge beim Wiederanfahren nach einem Werkzeugwechsel, der Wert, den die neue Zeile
    meldet, ist für die Düsen 0.6 und 0.8 erhöht. Achtzehn INDX-Filament-Voreinstellungen
    erhalten eine eigene Rückzugslänge für den Werkzeugwechsel, oder eine leere wird
    ausgefüllt; hat ein Filament eine, macht der Werkzeugwechsel-Block das Vorschieben
    vor dem Spülen bei einem bereits vorgefüllten Werkzeug zur Summe aus Park-Rückzug und
    dieser Länge, anstelle des Standardwerts, den er an seinem Anfang berechnet. Das sind
    Einstellungen, und diese Seite gibt sie nicht wieder. Beim Core One L INDX ändert das
    Paket außerdem das Schlüsselwort in den Druckernotizen, das das Portalmodell für den
    sequenziellen Druck auswählt, auf ein eigenes dieses Druckers, für das PrusaSlicer
    2.9.8 die Geometrie ergänzt
    ([Geometriedatei](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/resources/data/printer_gantries/geometries.json)).

    Die 3.0-Alphas führen eine eigene Kopie des INDX-Profils. Seit Alpha 13 vom
    2. November enthält deren
    [Druckerdatei](https://github.com/prusa3d/PrusaSlicer/blob/version_3.0.0-alpha14/resources/presets/prusa-research-fff/PrusaResearch/preset-printer-coreone-indx.yaml)
    ebenfalls die Überarbeitung des Werkzeugwechsels aus 2.5.12 und die Korrektur am
    Dock-Lüfter aus 2.5.13 sowie denselben Faktor, und
    [die Versionshinweise zu Alpha 13](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha13)
    nennen eine Korrektur an einer Verbrauchsschätzung für den INDX, die den Rückzug von
    `G27 R` beim Parken nicht berücksichtigt hatte.

    Die Blöcke unten sind weiterhin der Text aus 2.5.11. Die Auszüge zum Werkzeugwechsel
    stimmen mit 2.5.12 und später nicht mehr überein, und die Prüfung auf die PET-Familie
    im Auszug nach dem Schichtwechsel stimmt mit 2.5.13 und später nicht mehr überein.
    In den Start-Auszügen stimmt der Rückzug nach dem Spülen mit 2.5.15 und später nicht
    mehr überein, das Warten auf die Antasttemperatur mit 2.5.17 und später und die
    `e_retracted`-Zeile mit 2.5.19. Sie wurden hier nicht neu geschrieben: Diese Seite gibt ein Profil wortgetreu wieder
    und kommentiert es, und eine neue Wiedergabe wäre eine neue Fassung der Seite, keine
    Änderung daran.

## Worum es sich handelt

Fünf Blöcke, die den gesamten Lebenszyklus eines Drucks abdecken:

| Block | Läuft | Bewirkt |
|---|---|---|
| Start | Einmal, vor dem Druck | Vorabprüfungen, Referenzfahrt, Werkzeugkalibrierung, Durchwärmen, Mesh Bed Leveling, Reinigen und Vorfüllen |
| Vor dem Schichtwechsel | Bei jeder Schicht | Setzt den Extruder zurück, senkt die Beschleunigung mit zunehmender Höhe |
| Nach dem Schichtwechsel | Bei jeder Schicht | Steuerung des Dock-Lüfters, nur auf Schicht 1 und 3 |
| Werkzeugwechsel | Bei jedem Werkzeugwechsel | Parken, Wechseln, Spülen oder Abwischen, Fortsetzen |
| Ende | Einmal, am Schluss | Abkühlen, Parken, Deaktivieren |

Sie sind nicht unabhängig voneinander. Der Start-Block setzt globale Variablen, die die
anderen vier lesen, und eine Zeile ganz am Ende des Start-Blocks verändert stillschweigend,
was der *erste* Werkzeugwechsel tut. Diese Kopplung wird an der Stelle benannt, an der sie
auftritt.

## Start-G-Code

### Globale Variablen und die Antasttemperatur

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

Nichts davon erzeugt G-Code. Es läuft im Slicer und legt den Zustand an, den der Rest des
Profils ausliest.

**Die vier globalen Variablen** bleiben über alle Blöcke des Drucks hinweg erhalten; nur
deshalb können der Schichtwechsel- und der Werkzeugwechsel-Block sie überhaupt sehen:

- `retract_toolchange` — zusätzlicher Rückzug beim Parken eines Werkzeugs, später von
  `G27 R` und von der Deretract-Länge auf dem Weg zurück referenziert.
- `tool_init` — ein Array mit acht Plätzen, einer je Werkzeug, alle beginnend bei null.
  Der Platz eines Werkzeugs springt auf `1`, sobald es zum ersten Mal gereinigt und
  vorgefüllt wurde. Der Werkzeugwechsel-Block verzweigt darüber; siehe den Hinweis zur
  Kopplung am Ende des Start-Blocks.
- `used_tools` — ein Zähler, aufgebaut durch die acht folgenden Zeilen. Der Block nach dem
  Schichtwechsel macht seinen gesamten Dock-Lüfter-Abschnitt von `used_tools > 1`
  abhängig, ein Druck mit einem einzigen Werkzeug überspringt ihn also vollständig.
- `low_temp_types` — eine Regex-Alternation der Materialien, die als
  Niedrigtemperatur-Materialien behandelt werden. Hier definiert, verwendet nur im Block
  nach dem Schichtwechsel. **Wenn Sie diese Zeile entfernen, geht jener Block kaputt** —
  mit einer undefinierten Variablen, was beim Lesen der beiden Blöcke für sich genommen
  nicht ersichtlich ist.

**Die Antasttemperatur** ist eine Kette von Bedingungen, die die Düsentemperatur bestimmt,
die die Maschine während des Antastens des Betts hält. Sie liest der Reihe nach: eine
Übersteuerung aus den Filamentnotizen, eine zweite notizbasierte Übersteuerung relativ zur
Temperatur der ersten Schicht, eine niedrigere Temperatur für PC und PA, einen festen Wert
für FLEX, einen festen Wert für alles PET-Artige und schließlich einen Standardwert. Die
Hülle `"" + ... + ""` erzwingt eine Zeichenkette als Ergebnis, damit es später in `M109`
eingesetzt werden kann.

Interessant ist, *warum* es sie gibt: Beim Antasten soll die Düse heiß genug sein, um
maßlich nicht aus dem Rahmen zu fallen, aber kühl genug, um nicht auf das Druckblech zu
sabbern, während die Wägezelle den Kontakt zu erfassen versucht. Sabbern während des
Antastens ist ein bekannter Fehlerfall — siehe
[Sabbern verdirbt das Antasten des Betts](../issues/oozing-during-probing-and-calibration.md).
Im November berichtete ein Besitzer, der ein weiches TPU druckt, er habe die
Antasttemperatur für FLEX in seiner eigenen Fassung dieser Zeile gesenkt, weil Klumpen das
Antasten des Betts verzögerten oder scheitern ließen
([Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/i-printed-tpu-on-my-indx/)).
Das ist die Änderung eines einzelnen Besitzers, also vorläufig, und sein Wert wird hier
nicht wiedergegeben.

### Vorabprüfungen

```gcode
M862.3 P "COREONEINDX" ; printer model check
M862.5 P2 ; g-code level check
M862.6 P"Input shaper" ; FW feature check
M862.6 P"INDX lock" ; FW feature check
M115 U6.9.0+16311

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

Die Familie `M862.x` bildet Kompatibilitätsschranken. Sie vergleichen, was die Datei
erwartet, mit dem, was die Maschine tatsächlich ist, und brechen den Druck ab, statt ihn
später teuer scheitern zu lassen:

- `M862.3 P"COREONEINDX"` — Druckermodell. Für die falsche Maschine gesliced, bleibt es
  hier stehen.
- `M862.5 P2` — Stufe des G-Code-Dialekts.
- `M862.6 P"<feature>"` — ein benanntes Firmware-Feature muss vorhanden sein. Zwei sind
  hier erforderlich: Input Shaping und die INDX-Verriegelung.
- `M862.1` — werkzeugspezifische Düsendeklaration, einmal je verwendetem Werkzeug
  wiederholt: `T` das Werkzeug, `P` sein Durchmesser, `A` ob das zugewiesene Filament
  abrasiv ist, `F` ob die Düse High-Flow ist. Das versetzt die Firmware in die Lage,
  Einspruch zu erheben, wenn ein abrasives Filament durch eine Düse laufen soll, die nicht
  als dafür geeignet gekennzeichnet ist — siehe
  [Düsenhärte](../issues/nozzle-hardness.md), warum dieses Flag an dieser Maschine wichtig
  ist.

`M115 U…` deklariert die Firmware-Version, für die die Datei erzeugt wurde.

`M591 S0` deaktiviert die Erkennung von festsitzendem Filament für den Druck. Diese
Erkennung arbeitet, indem sie den Gegendruck der Extrusion über die Wägezelle ausliest —
denselben Sensor, der laut Prusa in einer künftigen Firmware Pressure Advance kalibrieren
soll. Warum das INDX-Profil sie zum Druckstart abschaltet, ist nicht geklärt.

`M555` deklariert den Druckbereich, abgeleitet aus dem Begrenzungsrahmen der ersten Schicht
zuzüglich Rand. Die Firmware nutzt ihn, um zu wissen, welcher Teil des Betts relevant ist —
am sichtbarsten daran, dass Mesh Bed Leveling diesen Bereich antastet statt des gesamten
Blechs.

`G90` / `M83` stellen die Positionierung für Bewegungen auf absolut und für den Extruder
auf relativ. Jeder `E`-Wert ab hier ist eine Differenz, kein Zielwert.

### Referenzfahrt, Werkzeugvorbereitung und Kalibrierung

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

Die Sollwerte für Bett und Kammer gehen zuerst hinaus, damit das Aufheizen alles Folgende
überlappt. `M140` und `M141` setzen Zielwerte, ohne zu warten; erst `M190` weiter unten
blockiert.

Die Kammer-Zeile ist bedingt. Deklariert das Filament eine *Mindest*-Kammertemperatur, wird
sie hier übersprungen, weil ein eigener Abschnitt weiter unten diesen Fall behandelt.

`G28 XY` fährt die beiden Achsen an ihre Referenz, die kein eingesetztes Werkzeug
benötigen. Die Z-Referenzfahrt benötigt eines, denn Z wird gefunden, indem die Düse das
Bett berührt — also wird zuerst ein Werkzeug aufgenommen. Die `elsif`-Kette wählt das
verwendete Werkzeug mit der niedrigsten Nummer, welches auch immer das ist.

`M104 S120` setzt vor der Z-Referenzfahrt ein maßvolles Düsenziel. Warm genug, dass
Rückstände an der Spitze weich sind statt ein harter Klumpen unter dem Taster, kühl genug,
um nicht zu sabbern, während die Maschine arbeitet.

Nach der Referenzfahrt fährt `G0 Z40` das Bett frei, und `M190 R…` wartet, bis das Bett
seine Temperatur erreicht. Das ist die längste einzelne Wartezeit im gesamten Startvorgang.

```gcode
{local perimeter_flow_rate = 1.0 * (external_perimeter_speed > 0 ? external_perimeter_speed : (perimeter_speed > 0 ? perimeter_speed : 100)) * (layer_height * (external_perimeter_extrusion_width - layer_height) + 3.14159 * (layer_height/2) * (layer_height/2))}

{if (is_extruder_used[0] and filament_type[0] != "FLEX")}M574 S0 V35 T{temperature[0]} F{ (filament_max_volumetric_speed[0] > 0 ? min(perimeter_flow_rate, filament_max_volumetric_speed[0]) : perimeter_flow_rate ) / (3.14159 / 4 * filament_diameter[0] * filament_diameter[0]) }{endif}
```

*(einmal je Werkzeug wiederholt, `S0` bis `S7` — hier ist nur die erste Zeile gezeigt)*

`perimeter_flow_rate` wird einmal berechnet und von allen acht Zeilen weiterverwendet. Es
ist der volumetrische Fluss, der sich aus den Einstellungen der äußeren Perimeterlinie
ergibt: Geschwindigkeit multipliziert mit der Querschnittsfläche einer Extrusion,
modelliert als Rechteck mit halbkreisförmigen Enden. Die Rückfallkette bewirkt, dass der
Wert auf die Perimetergeschwindigkeit und dann auf eine Konstante zurückfällt, statt null
zu ergeben, wenn eine Geschwindigkeit nicht gesetzt ist.

Jede `M574`-Zeile rechnet diesen volumetrischen Wert dann in einen linearen
Filamentvorschub um, indem sie durch die Querschnittsfläche des Filaments teilt, begrenzt
durch die maximale volumetrische Geschwindigkeit des Materials, sofern eine gesetzt ist.
FLEX ist ausgenommen.

Beachten Sie die Einheit. Jede Eingangsgröße oben ist in mm pro Sekunde angegeben, `F` wird
also in mm Filament pro Sekunde ausgegeben. Ein `F` in Marlin ist immer mm pro Minute. Was
auch immer diesen Wert verarbeitet, verwendet nicht die übliche Vorschubkonvention — ein
weiteres Indiz dafür, dass `M574` ein herstellereigener Befehl mit eigener Konvention ist.

!!! note "M574 hat in veröffentlichter Firmware keinen Handler — und ist vermutlich nicht fertig"
    Keine Prusa-Firmware mit veröffentlichtem Quellcode, die des INDX bis einschließlich
    8.0.0 eingeschlossen, hat einen Handler für `M574`. Der Drucker protokolliert
    `Unknown command:`, antwortet mit `ok` und fährt fort: acht ignorierte Zeilen je
    Druck, eine je verwendetem Nicht-FLEX-Werkzeug. Nichts geht kaputt. Das ist aus dem
    Firmware-Quellcode abgeleitet — öffentlich scheint es keine Aufzeichnung von einer
    echten Maschine zu geben, und Prusa entwickelt nicht öffentlich. Belegt ist also,
    dass die Firmware, **die Sie einsetzen**, den Befehl ignoriert, sofern es 8.0.0 oder
    älter ist, nicht, dass nirgends ein Handler existiert. Der Quellcode von 7.0.0, 7.0.1
    und 8.0.0 erschien am 3. November, und keiner der drei Quellbäume erwähnt `M574` oder
    `M573` irgendwo, nach einer Klartextsuche in jedem Tag, bei der `M572` in vielen
    Dateien auftaucht. (Bis November konnte diese Seite das nur bis 6.9.2 sagen.)

    Auch einen Commit gibt es nicht zu finden. Die Zeile wird außerhalb des Repositorys
    im Profilbündel des Herstellers ausgeliefert, erstmals in
    [PrusaResearch 2.5.0](https://files.prusa3d.com/?latest=slicer-profiles&lng=en) am
    26. Juni 2026 und neu gefasst in 2.5.7 am 20. August. Sie ist INDX-exklusiv. Ein
    verwandtes `M573 R` — ein buchstäbliches Flag ohne Wert, kein nicht aufgelöster
    Platzhalter — steht direkt unter `M572` im Filament-Start-G-Code und fehlt in der
    Firmware ebenso.

    Am 13. August 2026
    [kündigte](https://blog.prusa3d.com/better-prints-easier-use-prusa-xl-core-one-l-and-core-one-gen-2-our-big-product-update_137539/)
    Prusa ein flussabhängiges Pressure-Advance-Modell an, dessen Parameter die
    **Wägezelle vor jedem Druck misst**, dazu extrusionsbewusste Beschleunigungsgrenzen.
    Kein Termin, keine Firmware-Version und **kein genannter G-Code**. `M574` trägt je
    Werkzeug eine Temperatur und die Extrusionsrate der Außenperimeter — nicht das
    Maximum des Drucks —, was der Form der Eingaben entspricht, die diese Arbeit
    benötigte, und die Profile gehen der Ankündigung um sieben Wochen voraus. **Keine
    Quelle verbindet beides**, und die Nutzlast passt zur Hälfte mit den
    Beschleunigungsgrenzen mindestens ebenso gut wie zur Kalibrierungshälfte.

    Firmware 8.0.0 hat inzwischen eine Beschleunigungsgrenze für das Filament eingeführt,
    standardmäßig aktiv, doch ihre
    [Versionshinweise](https://help.prusa3d.com/downloads/core-one-indx) führen sie als
    `M204 F`, nicht als `M574`, und verbinden sie weder mit der Ankündigung noch mit
    `M574`. Ihr inzwischen veröffentlichter Quellcode geht weiter: Die Grenze ist ein
    einziger Wert für die ganze Maschine, der nur über `M204 F` gesetzt wird und sonst auf
    einem einkompilierten Standardwert steht; sie übernimmt also keinen der Werte je
    Werkzeug, die die `M574`-Zeilen tragen (siehe die Warnung oben). Sie ist von derselben
    Art wie die extrusionsbewussten Beschleunigungsgrenzen der Ankündigung, doch weder
    ihre Hinweise noch ihr Quellcode sagen, dass sie diese Arbeit ist. Die Pakete 2.5.13
    und 2.5.14 enthalten weiterhin die acht `M574`-Zeilen.

    Eine praktische Warnung: `M574` bedeutet in RepRap und RepRapFirmware
    Endschalter-Konfiguration, daher beschreibt fast alles, was eine Suche liefert, ein
    Duet.

    TODO(verify): wofür `M574` und `M573 R` da sind und was `S`, `V`, `T` und `F`
    bedeuten. `S` als Werkzeugindex und `T` als Temperatur sind aus der Aufrufstelle
    erschlossen — halten Sie das locker, denn Marlins eigene Konvention ist umgekehrt.
    Das feste `V35` hat keine belegte Bedeutung und wird hier bewusst nicht erraten.

```gcode
G427 R2 P3 ; Calibrate all used and mapped tools

T{initial_tool} S1 L0 D0
```

`G427` führt die vollständige Werkzeug-Offset-Kalibrierung für jedes zugeordnete Werkzeug
durch: Es ermittelt, welche physischen Werkzeuge der Druck benötigt, kalibriert jedes in
XYZ und schreibt die Ergebnisse in Laufzeitvariablen und in das EEPROM. Weiß die
Firmware nicht, welche Werkzeuge der Druck verwendet, kalibriert `G427` ersatzweise jedes
aktivierte Werkzeug
([Firmware-Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/tool_offset_calibration/tool_offset_calibration.cpp),
gegenüber 6.9.0 unverändert und in
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp)
weiterhin so). Laut einer offenen Funktionsanfrage ist das bei Drucken der
Fall, die ein Host wie OctoPrint über USB bzw. seriell sendet, sodass selbst ein Druck
mit nur einem Werkzeug alle kalibriert
([#5508](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5508)).

Beide Parameter dienen der Genauigkeit. `R` ist der zufällige Versatz in Millimetern, der
beim Z-Antasten jedes Werkzeugs auf X und Y angewendet wird, damit nicht jeder
Antastvorgang exakt an derselben Stelle landet. `P` gibt an, wie viele Z-Antastungen je
Punkt genommen und gemittelt werden. `R2 P3` bedeutet also: um zwei versetzen, über drei
mitteln.

Das ist der Schritt, der an Maschinen mit defektem Offset-Sensor fehlschlägt — siehe
[Werkzeug-Offset-Kalibrierung schlägt fehl](../issues/offset-sensor-board-failure.md).

`T{initial_tool} S1 L0 D0` nimmt dann das Werkzeug auf, mit dem der Druck tatsächlich
beginnt.

### Kammer-Aufheizen, Durchwärmen und Mesh Bed Leveling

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

M109 S{probe_temp} ; wait for temp
```

Der Kammer-Abschnitt ist das Gegenstück zur Bedingung weiter oben: Er läuft nur für
Filamente, die eine Mindest-Kammertemperatur deklarieren. Die Technik besteht darin, das
Bett heiß zu fahren und den Kopf tief und seitlich zu parken, das Bett also als
Kammerheizung zu nutzen, und dann mit `M191` zu warten, bis die Kammer hochkommt, bevor das
eigentliche Bett-Ziel wiederhergestellt wird.

Davon abgesehen bekommt ein niedriges Bett-Ziel etwas Bauteillüfter, damit es sich
einpendelt, die Düse fällt während des Wartens auf eine Ruhetemperatur, und `M107` schaltet
den Lüfter vor dem Antasten ab.

`G29 G` ist ein Durchwärm-Schritt — er hält an, während die Maschine ins thermische
Gleichgewicht kommt, was wichtig ist, weil das Antasten an einem kalten Rahmen und das
Drucken an einem heißen unterschiedliche Ergebnisse liefern.

`M109 S{probe_temp}` bringt die Düse dann auf die ganz am Anfang der Datei ermittelte
Antasttemperatur und wartet darauf.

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

Mesh Bed Leveling in Stufen. `M84 E` nimmt zuerst den Strom vom Extrudermotor, damit er
nicht kriechen und eine Messung stören kann. `G29 P1` verwirft ein vorhandenes Netz und
tastet den Druckbereich ab — den Bereich, den `M555` weiter oben deklariert hat. `P3.2`
interpoliert zwischen den angetasteten Punkten, `P3.13` extrapoliert das Netz über den
angetasteten Bereich hinaus nach außen, damit Fahrbewegungen außerhalb des Druckbereichs
weiterhin ein definiertes Z haben, und `G29 A` aktiviert das Ergebnis.

Die auskommentierte Zeile ist eine Alternative, die stattdessen in der Nähe des
Spülbereichs antastet.

`M569 S0 E` versetzt den Extrudertreiber in spreadcycle statt stealthchop — weniger leise,
dafür berechenbareres Drehmoment, was bei einem Extruder eher gefragt ist als bei einer
Portalachse.

### Erstes Werkzeug reinigen und vorfüllen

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
G1 Y0 E-{retract_length[initial_tool] + 0.04} F{retract_speed[initial_tool] * 60}
{e_retracted[initial_tool] = retract_length[initial_tool] + retract_restart_extra_toolchange[initial_tool]}
G1 Y5 F{speed_tc}

{tool_init[initial_tool] = 1}
G90 ; use absolute coordinates
M83 ; extruder relative mode
G12 S91 ; Exit cleaning station
G0 Z1.2 ; Lift
G4 S0
M221 S100 ; set flow to 100%
```

Dieser Abschnitt spiegelt bewusst den Werkzeugwechsel-Block, damit das erste Werkzeug den
Druck in demselben Zustand beginnt wie ein eingewechseltes.

**Die Reinigungsstation** wird über `G12` mit einem Untercode angesteuert. `S90` fährt
hinein, `S30` wirft das angesammelte Spülmaterial aus, `S91` fährt hinaus. Alles zwischen
`S90` und `S91` geschieht mit an der Station geparktem Kopf und nicht über dem Bett.

**Das zweistufige Temperaturvorgehen** ist der Teil, der zum Nachahmen taugt, mit einem
Haken bei flexiblem Filament, der beim Werkzeugwechsel-Block beschrieben ist. `eject_temp`
liegt deutlich unter der Drucktemperatur. Die Düse wird vor dem Auswerfen *herunter*
gefahren, weil sich etwas abgekühltes Material als fester Klumpen von der Spitze löst,
statt Fäden zu ziehen. Erst nach dem Auswurf geht es auf Drucktemperatur hinauf.

Praktikabel wird das durch `M109 C` statt `M109 S`. Die `C`-Form wartet, bis die Temperatur
erreicht ist, überspringt aber die Haltezeit, die ein normales `M109 S` erzwingt, sodass
jede dieser Wartezeiten Sekunden statt Dutzende von Sekunden kostet. Der Kommentar im
Profil sagt genau das.

**`M906 P1` … `M906 P0`** hebt den Strom des Extrudermotors für das Spülen an und setzt ihn
danach zurück, weil das schnelle Fördern eines großen Volumens dem Motor mehr abverlangt
als das Drucken.

**Das Spülmuster** besteht aus acht kurzen Bewegungen in X und Y, die jeweils einen
angegebenen Bruchteil von `purge_mm` extrudieren. Die Vorschübe sind berechnet statt fest:
Jeder ist *Strecke ÷ Extrusion ÷ Geschwindigkeit*, was die lineare Geschwindigkeit des
Kopfes an die Extrusion koppelt, damit das Spülmaterial gleichmäßig abgelegt wird, statt
sich zu dehnen oder zu stauchen. Das Muster wechselt die Richtung, um den Strang
aufzubrechen.

`M572 S0.0` deaktiviert Pressure Advance für das Spülen — dessen ganzer Zweck ist das
Glätten von Übergängen, was unerwünscht ist, wenn absichtlich ein festes Volumen gefördert
wird.

`M400` wartet, bis die Bewegungswarteschlange leergelaufen ist, bevor der Strom
zurückgesetzt wird, damit die Änderung nicht mitten in einer Bewegung greift.

Der Rückzug nach dem Spülen zieht etwas mehr Filament zurück, als die Zeile danach in
`e_retracted` als zurückgezogen vermerkt, und nichts im ausgelieferten Profil schiebt
die Differenz wieder vor. Bis Paket 2.5.11 machte es der Pfad über die
Reinigungsstation im Werkzeugwechsel-Block genauso. Das ist Absicht. Auf die Frage im
Profil-Repository von Prusa, wozu der zusätzliche Rückzug dient, antwortete ein
Profil-Betreuer von Prusa am 7. Oktober 2026, er baue nach dem Spülen etwas mehr Druck ab
und sei zusammen mit dem Abschalten von Pressure Advance für das Spülen eingeführt
worden. In derselben Antwort hieß es, Prusa erwäge, ihn nach weiteren Tests zu entfernen
([Issue 49](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/issues/49)).
Paket 2.5.12 vom 15. Oktober hat ihn aus dem Werkzeugwechsel-Block gestrichen, in diesem
Start-Block aber beibehalten, und 2.5.13 und 2.5.14 beließen ihn dort, wo 2.5.12 ihn
gelassen hatte. Paket 2.5.15 vom 10. November hat ihn auch aus diesem Start-Block
gestrichen, sodass ihn kein ausgelieferter Block mehr enthält. Das Issue wurde am
13. November ohne weitere Antwort geschlossen. Seit Paket 2.5.19 vom 10. Dezember hält
die Zeile nach dem Rückzug außerdem ihre beiden Teile getrennt fest; das beschreibt der
Hinweis oben auf dieser Seite.

!!! important "Die letzte interessante Zeile ist `{tool_init[initial_tool] = 1}`"
    Damit wird das Startwerkzeug als bereits gereinigt und vorgefüllt markiert. Nichts in
    diesem Block verwendet das — wohl aber der Werkzeugwechsel-Block, und dort ändert es
    das Verhalten auf zwei Arten.

    Ein Werkzeug, dessen `tool_init` noch `0` ist, erhält eine feste Deretract-Länge statt
    der berechneten und wird zwingend über den Pfad der Reinigungsstation geführt, **selbst
    wenn ein Wipe Tower konfiguriert ist**. Das ist Absicht: Ein nie vorgefülltes Werkzeug
    braucht eine ordentliche Spülung, und ein Wipe Tower ist nicht der Ort dafür.

    Diese eine Zuweisung ist also der Unterschied dazwischen, ob sich der erste
    Werkzeugwechsel wie ein normaler verhält oder wie eine Erstinitialisierung. Wenn Sie
    diesen Abschnitt umschreiben, übernehmen Sie diese Zeile.

## Vor dem Schichtwechsel

```gcode
;BEFORE_LAYER_CHANGE
G92 E0.0
;[layer_z]
{if layer_z > 150}
M201 X{interpolate_table(layer_z, (0,7000), (150,7000), (200,4500), (270,2000))} Y{interpolate_table(layer_z, (0,7000), (150,7000), (200,4500), (270,2000))}
{endif}
```

`G92 E0.0` setzt den Positionszähler des Extruders bei jeder Schicht zurück und hält die
Zahlen damit klein.

Der Rest ist die interessanteste Idee im Profil: **die Beschleunigung wird verringert, je
höher der Druck wird**. `interpolate_table` nimmt die aktuelle Schichthöhe und interpoliert
zwischen den angegebenen Punkten, sodass die Beschleunigung in X und Y bis zu einer
Schwelle konstant bleibt und danach stetig zum oberen Ende des Bauraums hin abfällt.

Die Begründung ist mechanisch. Ein hohes Teil ist ein Hebel — je höher es wird, desto
stärker lenkt eine gegebene Beschleunigung seine Spitze aus und desto mehr federt auch der
Rahmen der Maschine. Die Beschleunigung mit der Höhe zu senken, tauscht Druckzeit gegen
Genauigkeit genau dort, wo sich der Tausch lohnt, und lässt niedrige Drucke unangetastet.

Die Bedingung `{if layer_z > 150}` bewirkt, dass unterhalb des konstanten Bereichs
überhaupt nichts ausgegeben wird; ein niedriger Druck trägt also keinen zusätzlichen
G-Code.

Das knüpft an eine verbreitete Einschätzung in der Community an, wonach die
Serienbeschleunigungen dieser Maschine für ihre Motoren hoch liegen, und an
[diagonale Bänderung](../issues/diagonal-banding.md), wo Extrusions- und
Bewegungsartefakte auseinandergehalten werden müssen.

## Nach dem Schichtwechsel

*Der Auszug in diesem Abschnitt ist der Text aus 2.5.11, den 2.5.12 unverändert ließ.
Paket 2.5.13 ändert die Prüfung auf die PET-Familie; siehe unten.*

```gcode
;AFTER_LAYER_CHANGE
;[layer_z]

; dock fan control
{if layer_num == 1 or layer_num == 3}
  M106 P6 S0 ; dock fan off (baseline)
  {if used_tools > 1}
    ;PET-family (PET/PETG/*-CF...)/CPE/PCTG - dock fan 100 from 3rd layer
    {if layer_num == 3 and ((is_extruder_used[0] and filament_type[0]=~/(PET|CPE|PCTG)/) or ...)}
      M106 P6 S100
    {endif}

    ;low-temp materials - dock fan 100% (S255) from 1st layer (uses global low_temp_types)
    {if (is_extruder_used[0] and one_of(filament_type[0], ~low_temp_types)) or ...}
      M106 P6 S255
    {endif} ; PLA wins by order
  {endif}
{endif}
```

*(die werkzeugspezifischen Bedingungen sind gekürzt — jede entfaltet sich auf alle acht
Werkzeuge)*

`M106 P6` spricht den **Dock-Lüfter** an, nicht den Bauteillüfter. Der `P`-Index wählt
einen Lüfter aus, und Index 6 ist der Dock-Lüfter, den es nur bei INDX-Aufbauten gibt. Ein
bloßes `M106 S…` an anderer Stelle im Profil meint den Bauteillüfter.

Die Logik greift nur auf Schicht 1 und 3 und nur, wenn mehr als ein Werkzeug im Einsatz ist
— ein Druck mit einem einzigen Werkzeug hat nichts im Dock, das gekühlt werden müsste.

Im Einzelnen:

- **Schicht 1** — Grundzustand aus, dann wird der PET-Zweig übersprungen, weil er
  Schicht 3 voraussetzt; es kann also nur der Niedrigtemperatur-Zweig greifen.
  Niedrigtemperatur-Materialien bekommen den Dock-Lüfter ab der allerersten Schicht auf
  voller Leistung.
- **Schicht 3** — Grundzustand aus, dann kann der PET-Zweig den Dock-Lüfter auf
  Teilleistung setzen, und der Niedrigtemperatur-Zweig kann das anschließend mit voller
  Leistung überschreiben.

Diese Reihenfolge ist beabsichtigt, und der Kommentar im Profil hält sie fest: *PLA wins by
order*. Wo eine Platte beides mischt, ist die Niedrigtemperatur-Einstellung diejenige, die
übrig bleibt.

**Von Paket 2.5.7 bis 2.5.12 passte der PET-Zweig nie auf PETG.** Der Operator `=~` von
PrusaSlicer greift nur, wenn das Muster auf die gesamte Zeichenkette passt, nicht auf
einen Teil davon
([Quellcode von PrusaSlicer 2.9.6](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.6/src/libslic3r/PlaceholderParser.cpp)),
`(PET|CPE|PCTG)` wie oben gezeigt passt also nur auf einen Filamenttyp, der genau PET,
CPE oder PCTG lautet. Jedes aktive INDX-Filament-Preset der PET-Familie in 2.5.12,
Generic PETG sowie Prusament PETG, PETG V0 und PETG Carbon Fiber, hat den Typ PETG. Bei
einem Druck mit mehreren Werkzeugen, dessen einziges Material der PET-Familie PETG war,
schaltete das Profil den Dock-Lüfter also nie ein, sofern nicht zugleich ein
Niedrigtemperatur-Material auf der Platte war, was immer sein Kommentar sagt. Das war
eine Regression: Das Skript in den Paketen 2.5.0 bis
[2.5.6](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.6.ini)
prüfte auf `(PETG|PET)`, was PETG durchaus erfasst, und die Neufassung in
[2.5.7](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.7.ini)
vom 20. August ersetzte diese Prüfung. Paket 2.5.13 hängt `.*` an das Muster an, und von
da an passt PETG wieder. Das ist aus dem Profil und dem Quellcode des Slicers gelesen,
nicht an einer Maschine beobachtet. Die Zeile für die Antasttemperatur im Start-Block war
nie betroffen: Ihre PET-Prüfung hat bereits auf beiden Seiten einen Platzhalter.

!!! note "`S100` sind nicht 100 Prozent"
    `M106` nimmt einen PWM-Wert von 0 bis 255 entgegen, `S255` ist also volle Leistung und
    `S100` rund 39 %. Der Kommentar am PET-Zweig lautet "dock fan 100" und meint den
    Rohwert — es ist leicht, das als Prozentangabe zu lesen und daraus zu schließen, beide
    Zweige täten dasselbe. Das tun sie nicht.

Niedrigtemperatur-Materialien brauchen die Dock-Kühlung deshalb am frühesten, weil sie am
dichtesten an der Umgebungstemperatur erweichen; bei einem Werkzeug, das neben einer
beheizten Kammer in seinem Dock steht, ist das Risiko am größten, dass das Filament darin
weich wird.

## Werkzeugwechsel

*Die Auszüge in diesem Abschnitt sind der Text aus 2.5.11. Die Pakete 2.5.12, 2.5.15,
2.5.17 und 2.5.19 ändern diesen Block; der Hinweis oben auf dieser Seite führt die
Änderungen auf.*

```gcode
  G1 F{speed_tc}
  M204 S7000

  G27 W3 Z{travel_max_lift[current_extruder]} P2 R{retract_toolchange} V{tc_retract_speed/60} A{travel_slope[current_extruder]}
  P0 S1 L0 D0

  T{next_extruder} S1 L0 D0

  M104 S{eject_temp+15}
  G12 S90 ; enter cleaner
  G0 Z{layer_z + 0.8} ; Lift
  M109 C{eject_temp} ; Skip residency
  M104 S{target_temp + 5}
```

Der darüberliegende Vorbereitungsblock (aus Platzgründen gekürzt) berechnet dieselben
lokalen Variablen wie der Vorfüll-Abschnitt, dazu einige Verzweigungen: Ein konfiguriertes
Spülvolumen von null fällt auf ein festes Volumen zurück, ein explizit angegebenes
Spülvolumen oder eine explizit angegebene Geschwindigkeit übersteuert den berechneten Wert,
FLEX bekommt eigene Rückzugs- und Deretract-Geschwindigkeiten, und — wie oben beschrieben —
ein nicht initialisiertes Werkzeug erhält eine feste Deretract-Länge und wird zwingend über
den Pfad der Reinigungsstation geführt.

Es gibt außerdem eine Übersteuerung für die erste Schicht: Liegt die Schicht auf oder unter
der Höhe der ersten Schicht, wird die Zieltemperatur die Temperatur der ersten Schicht
statt der normalen.

**`G27` ist der Parkbefehl**, und seine Parameter lohnen genaues Lesen:

| Parameter | Bedeutung |
|---|---|
| `W3` | Die vordefinierte **Werkzeug-Parkposition** verwenden (nur Werkzeugwechsler) |
| `Z…` | Z-Anteil der Parkposition |
| `P2` | Z-Aktion: **relative Bewegung um Z** |
| `R…` | Strecke, um die während der Parkbewegungen zurückgezogen wird |
| `V…` | Vorschub des Rückzugs, unabhängig vom Vorschub der Bewegung |
| `A…` | Die Z-Bewegung *parallel* zu XY ausführen, in diesem Winkel, bis das Ziel-Z erreicht ist |

Der Parameter `A` ist ein netter Kniff — statt erst anzuheben und dann zu fahren, steigt
der Kopf während der Fahrt auf einer Schräge, was schneller ist.

`P0 S1 L0 D0` legt dann das aktuelle Werkzeug in seinem Dock ab, und
`T{next_extruder} S1 L0 D0` nimmt das neue auf.

```gcode
    G12 S30 ; eject poop
    M106 S{255 / 100 * max_fan_speed[next_extruder]}
    M906 P1 ; Set extruder current
    M109 C{target_temp}
    M104 S{target_temp}
    G1 E{deretract_length} F{tc_deretract_speed}

    G91 ; use relative coordinates
    M83 ; extruder relative mode
    M572 S0.0 ; Disable PressureAdvance

    ;FLUSH_START
    G1 X-0.2  E{0}                F{1200}
    G1 X0.40  E{0.15 * purge_mm}  F{0.40 / (0.15 * purge_mm) * purge_speed_slow}
    G1 Y-1.20 E{0.35 * purge_mm}  F{1.20 / (0.35 * purge_mm) * purge_speed_fast}
    G1 X-0.4  E{0.20 * purge_mm}  F{0.40 / (0.20 * purge_mm) * purge_speed_fast}
    G1 Y1.20  E{0.25 * purge_mm}  F{1.20 / (0.25 * purge_mm) * purge_speed_fast}
    G1 X0.20  E{0.05 * purge_mm}  F{0.20 / (0.05 * purge_mm) * purge_speed_fast}
    ;FLUSH_END

    M400
    M906 P0 ; Revert extruder current
    G1 Y0 E-{retract_length[next_extruder] + 0.04} F{retract_speed[next_extruder] * 60}
    G1 Y5 F{speed_tc}
```

Der Pfad über die Reinigungsstation, der genommen wird, wenn kein Wipe Tower vorhanden ist
oder das ankommende Werkzeug nie vorgefüllt wurde. Er hat dieselbe Gestalt wie die
Vorfüll-Sequenz im Start-Block: kalt auswerfen, Lüfter an, Strom hoch, auf Temperatur
kommen, Deretract, in einem berechneten Muster spülen, zurückziehen, Strom zurück.

Ein Schritt darin ist für flexibles Filament wichtig. Bei einem bereits vorgefüllten
Werkzeug läuft der Schub, der es verriegelt, in den gekürzten Zeilen direkt vor
`G12 S30`, unmittelbar nachdem die Düse auf `eject_temp` abgekühlt ist und bevor sie
wieder `target_temp` erreicht. Im November führte ein Besitzer mit Firmware 8.0.0
Verhedderungen von TPU am Extruder, die immer dann auftraten, wenn ein Druck zu seinem
TPU-Werkzeug zurückkehrte, auf genau diesen Schritt zurück: Der Schub trifft in der Düse
auf Filament, das nicht geschmolzen ist, und der weiche Strang knickt aus. Eine höhere
Auswurftemperatur für FLEX, damit der Verriegelungsschub auf weicheres Filament trifft,
und eine Wartezeit, sobald die Düse wieder Drucktemperatur hat, nach dem Auswurf und
bevor das Filament wieder nachgeschoben wird, behoben das bei ihm, zusammen mit mehreren
weiteren Änderungen nur für FLEX an diesem Block, darunter ein langsamerer
Verriegelungsschub, die er nicht einzeln getestet hat
([Forumsthread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/)).
Dass der Schub bei der abgesenkten Temperatur kommt, ist aus dem Profil gelesen; Diagnose
und Abhilfe stammen von einem einzelnen Besitzer in einem Thread, sind also vorläufig,
und seine Werte werden hier nicht wiedergegeben.

Der Wipe-Tower-Pfad lässt Auswurf und Spülen aus, weil der Wipe Tower das Spülen
übernimmt, nicht aber die Station: Er läuft zwischen denselben `G12 S90` und `G12 S91`
wie der Pfad über die Reinigungsstation. Statt Auswurf und Spülen gibt er sechs
`G750`-Bewegungen aus, die der
[Firmware-Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/G750.cpp)
als Bewegungen am Düsenreiniger definiert, gemessen vom kalibrierten Ursprung des
Reinigers und in Maschinenkoordinaten ausgeführt, außerhalb des Mesh Bed Leveling. Da nur
`Y` angegeben ist, ziehen sie die Düse über dem Reiniger hin und her, ganz ähnlich wie die
eigenen Reinigungssequenzen der Firmware. (Bis November stand hier, diese Bewegungen
führten die eigene Sequenz des Wipe Towers aus und ließen die Station aus; für die
Station zeigt das Profil selbst etwas anderes, für die Bewegungen der `G750`-Handler, in
dieser Hinsicht seit 6.9.2 unverändert.)

```gcode
  G90 ; use absolute coordinates
  M83 ; extruder relative mode
  G12 S91 ; Exit cleaning station
  G0 Z{layer_z + 1.0} ; Lift
  G4 S0
```

!!! danger "Beide Hübe in diesem Block sind schichtrelativ"
    `G0 Z{layer_z + 0.8}` auf dem Hinweg und `G0 Z{layer_z + 1.0}` auf dem Rückweg werden
    beide aus der *aktuellen Schichthöhe* berechnet. Keiner von beiden berücksichtigt die
    Höhe von etwas, das auf der Platte bereits fertig ist. Das Parken selbst nutzt `P2`,
    eine relative Z-Bewegung, und nicht `P0`, die als "raise to at least Z above print"
    dokumentierte Option.

    Bei einem gewöhnlichen Druck wachsen alle Objekte gemeinsam, die aktuelle Schicht ist
    also das Höchste auf dem Bett, und das genügt. Bei einem **sequenziellen Druck** nicht:
    Ein fertiges Objekt kann weit über der Schicht stehen, die anderswo gerade gedruckt
    wird, und eine aus der aktuellen Schicht berechnete Fahrbewegung führt geradewegs
    hindurch.

    Das ist der Mechanismus hinter
    [Werkzeugkopf kollidiert mit fertigen Teilen](../issues/complete-individual-objects-collision.md).
    Wer diesen Block liest, sieht es so konkret, wie es der Fehlerbericht aus der Community
    nicht zeigen konnte: Die abstandsbewusste Option existiert in der Firmware, und dieses
    Profil verwendet sie nicht.

    Der Firmware-Quellcode klärt, was "above print" bedeutet. `G27 P0` hebt Z auf
    mindestens die angegebene Strecke über eine Höchstmarke an, die der Planer führt: das
    höchste Z, auf dem der Druck innerhalb des mit `M555` deklarierten Druckbereichs
    extrudiert hat, seit der Druck begann oder Z zuletzt referenziert wurde. Ein fertiges
    Objekt, das höher ist als die aktuelle Schicht, zählt also mit
    ([Quellcode zum Parken](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp),
    [Quellcode des Planers](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/planner.cpp),
    beide in 6.9.2 gleich). Der eigene Hub der Firmware beim Werkzeugwechsel steigt über
    dieselbe Marke, doch `L0` in den Zeilen des Profils zum Ablegen (`P0 S1 L0 D0`) und
    Aufnehmen (`T`) schaltet diesen Hub ab
    ([Quellcode von `T`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/gcode/control/T.cpp)).
    (Bis November stand hier, es sei nicht geklärt, was "above print" bedeutet.)

    **Das ist weiterhin kein Lösungsvorschlag.** Gelesen ist der Code, nicht ein damit
    ausgeführter sequenzieller Druck, und die beiden Hübe `G0 Z{layer_z + …}` würden
    weiterhin aus der aktuellen Schicht berechnet. Es ist das, was zuerst zu untersuchen
    ist, keine Änderung, die man blind vornimmt.

    TODO(verify): ob Parken mit `G27 P0` oder Ablegen und Aufnehmen mit einem hebenden
    `L` die Kollision bei einem sequenziellen Druck in der Praxis vermeidet und ob die
    beiden Hübe `G0 Z{layer_z + …}` abstandsbewusst gemacht werden können.

## End-G-Code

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

Zuerst fährt das Bett weg, abgesichert, damit es nicht über das Maximum der Maschine
hinauszugehen versucht.

Die Heizungen werden je Werkzeug abgeschaltet statt global — `M104 T<n> S0` spricht ein
bestimmtes Werkzeug an, und nur tatsächlich verwendete Werkzeuge werden angefasst. Danach
Bett, Kammer, Bauteillüfter und Dock-Lüfter.

`P0 S1` bringt das Werkzeug in sein Dock zurück. Ein am Ende auf dem Kopf verbliebenes
Werkzeug hieße, den nächsten Druck in einem unerwarteten Zustand zu beginnen.

`G4` ohne Argument wartet, bis die Warteschlange leergelaufen ist. `M572 S0` und `M221 S100`
setzen Pressure Advance und Fluss zurück, damit ein späterer Druck sie nicht erbt —
sinnvoll, weil beide in der Firmware über Drucke hinweg bestehen bleiben.

`M84 X Y E` deaktiviert die Motoren für X, Y und Extruder, lässt Z aber bewusst bestromt,
damit das Bett seine Position hält, statt abzusacken.

## Befehlsreferenz

Verhalten gegen den Quellcode der Prusa-Firmware verifiziert, bis einschließlich 8.0.0,
sofern nicht anders vermerkt.

| Befehl | Was er tut |
|---|---|
| `M862.1 T P A F` | Werkzeugspezifische Düsendeklaration: Werkzeug, Durchmesser, Abrasiv-Flag, High-Flow-Flag |
| `M862.3 P"model"` | Schranke für das Druckermodell |
| `M862.5 P<n>` | Schranke für die Stufe des G-Code-Dialekts |
| `M862.6 P"feature"` | Schranke für ein erforderliches Firmware-Feature |
| `M115 U<ver>` | Deklariert die Firmware-Version, auf die die Datei zielt |
| `M555 X Y W H` | Deklariert den Druckbereich |
| `M591 S<0\|1>` | Erkennung von festsitzendem Filament aus/ein |
| `G28 XY` / `G28 Z` | Referenzfahrt der genannten Achsen |
| `T<n> S L D` | Ein Werkzeug auswählen; `L0` lässt den eigenen Z-Hub der Firmware aus |
| `P0 S1 [L D]` | Das aktuelle Werkzeug in seinem Dock parken; `L` wie bei `T` |
| `G27 W Z P R V A` | Den Kopf parken; Parameter siehe Tabelle oben |
| `G427 R P` | Werkzeug-Offset-Kalibrierung; `R` Versatz in mm, `P` gemittelte Antastungen |
| `G29 G` | Durchwärmen / Wärme aufnehmen |
| `G29 P1` | Das Netz verwerfen und den Druckbereich antasten |
| `G29 P3.2` | Zwischen den angetasteten Punkten interpolieren |
| `G29 P3.13` | Das Netz über den angetasteten Bereich hinaus extrapolieren |
| `G29 A` | Das Netz aktivieren |
| `G12 S90` | Die Reinigungsstation anfahren |
| `G12 S30` | Angesammeltes Spülmaterial auswerfen |
| `G12 S91` | Die Reinigungsstation verlassen |
| `G750 Y F A` | Bewegung am Düsenreiniger, gemessen vom kalibrierten Ursprung des Reinigers; `A` wartet nicht auf ihr Ende |
| `M104 S` / `M104 T<n> S` | Düsenziel setzen, aktuelles oder benanntes Werkzeug, ohne Warten |
| `M109 S` | Düsenziel setzen und warten, einschließlich Haltezeit |
| `M109 C` | Düsenziel setzen und warten, **ohne Haltezeit** |
| `M140 S` / `M190 R` | Bett-Ziel / auf das Bett warten |
| `M141 S` / `M191 S` | Kammer-Ziel / auf die Kammer warten |
| `M106 S` | Bauteillüfter, PWM 0–255 |
| `M106 P6 S` | **Dock-Lüfter**, PWM 0–255 |
| `M107` | Bauteillüfter aus |
| `M204 S` | Beschleunigung setzen |
| `M204 F` | Beschleunigungsgrenze für das Filament bei Druckbewegungen, neu in 8.0.0 und standardmäßig aktiv; ein Wert für die Maschine, `F0` aus; vom Profil nicht ausgegeben |
| `M201 X Y` | Maximale Beschleunigung je Achse setzen |
| `M221 S` | Flussprozentsatz |
| `M572 S` | Pressure Advance; `S0` deaktiviert |
| `M569 S0 E` | Extrudertreiber auf spreadcycle |
| `M906 P<0\|1>` | Extruderstrom: zum Spülen angehoben, danach zurückgesetzt |
| `M400` | Warten, bis die Bewegungswarteschlange leergelaufen ist |
| `M84 [axes]` | Die genannten Motoren deaktivieren |
| `M77` | Den Drucktimer stoppen |
| `M262 P B` | Pin-Richtung am IO-Expander — `B0` Ausgang, `B1` Eingang |
| `M264 P B` | Pin-Pegel am IO-Expander — `B0` low, ungleich null high |
| `M574 S V T F` | **Kein Handler** im veröffentlichten Firmware-Quellcode, bis 8.0.0; als unbekannt protokolliert und übersprungen |

## Verifikation

`measured` (gemessen) — dies ist Prusas ausgeliefertes Profil für Firmware 6.9.0,
wortgetreu wiedergegeben statt rekonstruiert, und das Verhalten jedes Befehls wurde gegen
den Firmware-Handler geprüft, der ihn implementiert, statt aus Standard-Marlin
angenommen zu werden.

Diese Herkunft rechtfertigt die Stufe. Es sind nicht die Einstellungen eines einzelnen
Besitzers, die zufällig funktioniert haben; es sind die Voreinstellungen des Herstellers,
mit denen jeder INDX auf dieser Firmware startet. Die Werte sind daher in einem Sinn
allgemeingültig, in dem es die übrigen Zahlen dieser Website nicht sind — und nur deshalb
stehen sie hier überhaupt, wo die Website Druckeinstellungen sonst zurückhält, bis sie
jemand auf Hardware verifiziert hat.

Wo sich die Bedeutung eines Befehls nicht klären ließ, ist das als solches gekennzeichnet
und nicht geraten. `M574` ist der einzige in diesem Zustand, und die Unterscheidung ist
wichtig: Sein *Fehlen* in der Firmware ist inzwischen nach demselben Maßstab belegt wie das
Vorhandensein der übrigen Befehle — geprüft gegen das Release-Tag v6.9.0 und gegen jedes
Objekt in der Historie des öffentlichen Repositorys, mit Positivkontrollen, und seit
November auch gegen die Tags 7.0.0, 7.0.1 und 8.0.0. Wozu er gedacht
war, ist weiterhin unbekannt und wird an Ort und Stelle markiert statt rekonstruiert.
Prusas Ankündigung einer Pressure-Advance-Kalibrierung über die Wägezelle vom August 2026
stammt aus erster Hand und ist belegt, aber nichts Veröffentlichtes verbindet sie mit
diesem Befehl; die Seite hält beides bewusst auseinander.

Eine Erläuterung hat die erneute Prüfung gegen den Quellcode im November nicht
überstanden: Die `G750`-Bewegungen des Wipe-Tower-Pfads waren hier so beschrieben, als
führten sie die eigene Sequenz des Wipe Towers abseits der Reinigungsstation aus, und der
Handler zeigt, dass es Bewegungen am Reiniger sind. Der Abschnitt zum Werkzeugwechsel ist
korrigiert und sagt das.

`M262` und `M264` verdienen eine Anmerkung. Sie werden häufig als Befehle für die
Kammerbeleuchtung beschrieben, und das Profil, aus dem sie stammen, hat sie so bezeichnet.
Das sind sie nicht: Die Firmware implementiert sie als generische Operationen eines
I2C-GPIO-Expanders — eine Pin-Richtung konfigurieren, einen Pin-Pegel schreiben. Was ein
bestimmter Pin steuert, hängt davon ab, was der Besitzer daran angeschlossen hat. Alles,
was Sie lesen und was sie als Beleuchtungsbefehl behandelt, beschreibt eine Konvention,
nicht den Befehl.

*Nicht* verifiziert ist, ob diese Voreinstellungen *gut* sind. Sie sind das, was Prusa
ausliefert, was sie als Beschreibung maßgeblich macht und nichts darüber aussagt, ob ein
bestimmter Wert für Ihr Filament oder Ihr Teil optimal ist. Mehrere davon sind unter
Besitzern umstritten — sowohl die Serientemperaturen als auch die Serienbeschleunigungen
kommen im Forum als zu hoch für diesen Werkzeugkopf zur Sprache. Eine Voreinstellung
wiederzugeben heißt nicht, sie zu befürworten.

Statisch ist das Profil ebenfalls nicht. Es ändert sich über Firmware-Versionen hinweg: Die
Fassung von 6.6.3 hatte im Ausdruck für die Antasttemperatur einen falsch geschriebenen
Variablennamen, verwendete einen anderen Offset für PC und PA, ließ die globale Variable
`low_temp_types` weg, von der der Block nach dem Schichtwechsel abhängt, und enthielt
Befehle für die Kammerbeleuchtung, die diese Fassung weglässt. Weicht Ihre Firmware von der
Version im Front Matter ab, rechnen Sie mit Unterschieden. Das Profil ändert sich zudem
zwischen Paketen nach eigenem Zeitplan: 2.5.12 hat den Werkzeugwechsel-Block überarbeitet
und nennt 6.9.2, nicht das am selben Tag erschienene 7.0.0, und 2.5.13 hat die Prüfung für
den Dock-Lüfter auf PETG erweitert und nennt 7.0.1, nicht das am selben Tag erschienene
8.0.0, wie der Hinweis oben beschreibt; 2.5.14 hat alle fünf Blöcke so gelassen, wie sie
waren. Seither hat 2.5.15 das Spülen beim Werkzeugwechsel vom Düsendurchmesser abhängig
gemacht und den zusätzlichen Rückzug aus dem Start-Block gestrichen, 2.5.17 hat geändert,
wie der Start-Block auf die Antasttemperatur wartet, und 2.5.19 hat geändert, wie beide
Blöcke dem Slicer den Rückzug melden, und alle nennen weiterhin 7.0.1.

## Verwandte Seiten

- [Werkzeugkopf kollidiert mit fertigen Teilen](../issues/complete-individual-objects-collision.md)
  — die schichtrelativen Hübe des Werkzeugwechsel-Blocks im Zusammenhang
- [Sabbern verdirbt das Antasten des Betts](../issues/oozing-during-probing-and-calibration.md) —
  warum die Antasttemperatur so berechnet wird, wie sie berechnet wird
- [Werkzeug-Offset-Kalibrierung schlägt fehl](../issues/offset-sensor-board-failure.md) —
  was passiert, wenn `G427` nicht durchlaufen kann
- [Blobs, die in den Druck geschleppt werden](../issues/stringing-and-wiper-calibration.md) —
  das Spül- und Reinigungsverhalten, das diese Blöcke ansteuern
