---
title:        Input-Shaper-Kalibrierung bricht mit „Measurement failed“ ab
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
source_sha:   d07f03ebfdefe1eba09a3082d1da4c88d255e6dbf922627afa7d1cf7d164cff8
---
# Input-Shaper-Kalibrierung bricht mit „Measurement failed“ ab

!!! warning "Prusa hat eine Behebung in einer Alpha-Version, noch nicht in einer stabilen"
    Prusas Notes zu
    [9.2.1-alpha](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.1-alpha),
    einer am 18. Dezember 2026 veröffentlichten Vorabversion, sagen, dass eine Prüfung
    der Messdaten eine einwandfreie Messung verwerfen und die Kalibrierung mit
    „Measurement failed.“ beenden konnte, meist am XL und an INDX-Druckern, und dass
    das behoben ist. Die Prüfung stellt jetzt nur noch fest, dass sich der
    Beschleunigungssensor mit der gemessenen Achse bewegt hat. Dieselbe Version hebt
    die höchste Resonanzfrequenz an, die die Kalibrierung akzeptiert — manche
    INDX-Geräte schwingen laut den Notes oberhalb der alten Grenze —, und verhindert,
    dass starke Vibrationen in der Messung abgeschnitten werden. Die Notes zur stabilen
    [9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0)
    führen nichts davon auf.

    Prusa sagt außerdem, dass die Kalibrierung nun einen anderen Shaper oder eine
    andere Frequenz wählen kann als zuvor; wer die Ergebnisse einer früheren nutzt,
    sollte sie also erneut ausführen. Jeder Besitzerbericht hier stammt weiterhin aus
    einem einzigen GitHub-Issue, die Seite bleibt daher `provisional`.

!!! note "Firmware 9.1.0 korrigiert die Achsen des Beschleunigungssensors, und der Fehler wird darauf weiterhin gemeldet"
    Prusas [Notes zu 9.1.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0),
    veröffentlicht am 3. Dezember 2026, führen eine Korrektur dafür auf, dass die
    Input-Shaper- und die Phase-Stepping-Kalibrierung die falschen Achsen des Kopfes
    ausgelesen haben. Der Beschleunigungssensor im INDX-Kopf ist laut den Notes anders
    montiert als der des Nextruders, und die Firmware hatte ihn gelesen, als wäre er
    der eines Nextruders, sodass beide Kalibrierungen in den falschen Richtungen
    gemessen haben. Prusa bittet Besitzer, beide Kalibrierungen nach dem Update erneut
    auszuführen, weil die früheren Ergebnisse von den falschen Achsen stammen. Die
    Notes erwähnen weder "Measurement failed" noch #5436 und sagen damit nicht, dass
    dies die Ursache des hier beschriebenen Fehlers war.

    Zwei Besitzer haben den Fehler seither in #5436 unter 9.1.0 gemeldet. Einer hat
    einen Gen-2-INDX, die Einstellung **1.5GT Belts** eingeschaltet und eine
    Rechtwinkligkeitsprüfung des Gantrys, die besteht; seine Kalibrierung bricht mal
    nach der Messung von X und mal gegen Ende von Y ab, sie lief einmal durch, nachdem
    er die Riemen nachgestellt hatte, und er hat ein Log angehängt. Der andere hat
    kein Gen-2-Upgrade und die Einstellung ausgeschaltet und sagt, die Kalibrierung
    habe unter 7.0.1 und 8.0.x wieder funktioniert und unter 9.1.0 aufgehört. Dieser
    zweite Bericht ist der erste überhaupt zu 7.0.1 oder 8.0.x, und er widerspricht
    der Lesart weiter unten, dass sich in diesen Releases für den INDX nichts geändert
    hat; die Seite hält beides fest und entscheidet sich nicht. Beide Besitzer stehen
    im selben Issue wie alle früheren Berichte, die Stufe bleibt also `provisional`.
    Der Quellcode von 9.1.0 wurde für diese Seite nicht gelesen.

    Seither haben zwei weitere Besitzer eines Core One+ Gen 2 mit 8 Werkzeugen den
    Fehler im selben Issue unter 9.1.0 gemeldet, beide gegen Ende einer Messung.

## Zusammenfassung

An INDX-Druckern mit der Firmware 6.9.0 oder der Beta von 6.9.1 kann die
Input-Shaper-Kalibrierung bei ihrer ersten Messung mit „Measurement failed.“ abbrechen,
obwohl der Beschleunigungssensor gerade anstandslos kalibriert wurde. Prusas Behebung
steckt in der oben beschriebenen 9.2.1-Alpha, und das Issue war am 28. Dezember 2026
noch offen. Davor ging in den Versionshinweisen zu 6.9.1 nichts
darauf ein, 6.9.2, erschienen am 7. Oktober 2026, ändert nur die
Filament-Presets des Druckers, und die Versionshinweise zu
[7.0.0](https://help.prusa3d.com/downloads/core-one-indx), veröffentlicht am
15. Oktober 2026, erwähnen weder Input Shaping noch den Beschleunigungssensor, und
ebenso wenig die zu 7.0.1. Die ausführlichen GitHub-Hinweise zu
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0),
das am 22. Oktober auf Prusas Download-Seite erschien, führen zwar eine Behebung für
einen Beschleunigungssensor auf, der bis zu einem Neustart ausfällt, wodurch die
Input-Shaper-Kalibrierung scheiterte, kennzeichnen sie aber für die MK4-Familie sowie
den Core One und den Core One L, nicht für den INDX, und der Quellcode bestätigt das:
Die Behebung liegt in Code, den die INDX-Firmware nicht baut, siehe unten. Der nun
öffentliche Quellcode von 7.0.0 und 8.0.0 lässt den Kalibrier- und
Beschleunigungssensor-Code des INDX so, wie er in 6.9.2 war. Der
einzige Bericht seit dem Erscheinen von 6.9.2 ist ein Nachtrag eines Besitzers, der
zur Beta berichtet hatte: Seit er 6.9.2 geflasht hat, scheitert die Kalibrierung einen
Schritt früher, beim Beschleunigungssensor, und das blieb auch nach der Rückkehr zu
6.9.1 so. Zwei Besitzer melden den Fehler inzwischen unter 9.1.0, dem Release, dessen
Notes eine Korrektur am Beschleunigungssensor des INDX aufführen; siehe den Hinweis
oben, der auch spätere Berichte nennt. Die erste Prüfung, die ein
Prusa-Entwickler nannte, galt der Einstellung **1.5GT Belts**, die zu den tatsächlich im
Drucker eingebauten Riemen passen muss. Die Rückkehr zur Firmware 6.6.3 brachte die
Kalibrierung bei zwei Besitzern wieder zum Laufen, wobei einer von ihnen sie dort
inzwischen ebenfalls scheitern sieht. Bei einem dritten scheiterte sie auch
unter 6.6.3, und sie gelang ihm erst, nachdem er zusätzlich „Common Misconfigurations“
zurückgesetzt hatte.

## Im Einzelnen

### Was Besitzer sehen

Der Ablauf ist in jedem ausführlichen Bericht derselbe: Die Kalibrierung des
Beschleunigungssensors wird abgeschlossen, dann scheitert die erste Achsmessung — X,
sofern die Achse genannt wird — mit „Measurement failed.“ Die Phase-Stepping-Kalibrierung
funktioniert an dem einen Drucker, bei dem sie erwähnt wurde, weiterhin. Der spätere
Nachtrag eines Besitzers beschreibt eine Veränderung: Unter 6.9.2 und auch nach der
Rückkehr zu 6.9.1 scheitert schon die Kalibrierung des Beschleunigungssensors, und
unter 6.6.3 kalibriert der Beschleunigungssensor wieder, die Kalibrierung scheitert
aber weiterhin nach der Messung der X-Achse.

[GitHub #5436](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5436) wurde von
einem Besitzer einer Founders Edition unter 6.9.0 eröffnet, der angab, der Fehler habe
mit der neuen Firmware begonnen und sei nach dem erneuten Flashen von 6.6.3
verschwunden. Weitere folgten:

- ein Besitzer ohne weitere Angaben;
- ein Besitzer unter 6.9.1-beta, dessen Drucker auf Core One+ eingestellt und bei dem
  die Option 1.5GT Belts ausgeschaltet war; auch bei ihm behob die Rückkehr zu 6.6.3 das
  Problem zunächst. Sein Nachtrag nach dem Flashen von 6.9.2 ist der oben beschriebene.
  Er vermutet die Firmware des INDX-Werkzeugkopfs, weil der neue Fehler blieb, als er zu
  6.9.1 zurückkehrte;
- ein Besitzer einer Founders Edition, bei dem es unter 6.6.3, 6.9.0 und 6.9.1-beta
  gleichermaßen scheiterte, obwohl 6.6.3 einen Monat zuvor noch einwandfrei kalibriert
  hatte. Er hatte das Filament entladen, den Drucker abkühlen lassen, die Riemen
  nachgespannt, die Rechtwinkligkeit des Portals geprüft und Vibrationen von außen
  ausgeschlossen;
- als jüngster neuer Melder ein Besitzer einer Founders Edition mit 8 Werkzeugen, mit
  dem Gen-2-Upgrade und den dazugehörigen 1.5GT-Riemen.

### Wo sich die Berichte widersprechen

Der Ersteller des Issues und der Besitzer unter 6.9.1-beta sagten beide, das erneute
Flashen von 6.6.3 habe den Fehler behoben, doch der Besitzer unter 6.9.1-beta sieht die
Kalibrierung inzwischen auch unter 6.6.3 nach der Messung der X-Achse scheitern. Der
Besitzer, der die Riemen
nachgespannt hatte und dessen Drucker einen Monat zuvor unter 6.6.3 kalibriert hatte,
sagt, es sei auch unter 6.6.3 gescheitert. Später brachte er es zum Laufen, indem er
6.6.3 erneut flashte **und** „Common Misconfigurations“ zurücksetzte; bei ihm ist also
nicht bekannt, welcher der beiden Schritte es bewirkt hat. Zwei Besitzer haben nun
erlebt, dass ein Drucker, der unter 6.6.3 einmal kalibriert hatte, das dort nicht mehr
tut. Diese Seite gibt jede Darstellung wieder und entscheidet sich für keine.

Zwischen den Tags 6.9.1 und 6.9.2 betreffen die einzigen Codeänderungen am INDX die
Filament-Presets; lief dieser Drucker vor 6.9.2 mit der stabilen 6.9.1, brachte 6.9.2
also keine Änderung, die eine Rückkehr zu 6.9.1 hätte bestehen lassen können. Der
frühere Bericht des Besitzers stammte allerdings von der Beta, und die stabile 6.9.1
ist die Beta plus
[15 weitere Commits](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1),
darunter Änderungen am Code des Werkzeugwechslers, am Homing und an den
Kalibrierergebnissen, die der Drucker speichert. Mit welcher Firmware der Drucker
zwischen den beiden Berichten lief und was sich an ihm geändert hat, ist nicht bekannt.

„Common Misconfigurations“ ist einer der Einträge auf dem Bildschirm **Factory Reset**
des Druckers (`Settings > System > Factory Reset`), und das dortige Preset
„Fix Common Misconfigurations“ setzt diesen Eintrag zurück und behält alle anderen bei,
die Hardwarekonfiguration eingeschlossen, sodass die Riemeneinstellung erhalten bleibt.
Der Firmware-Quellcode beschreibt, was das Preset löscht, als experimentelle
Einstellungen und ähnliche Anpassungen, die Probleme verursachen können. In der Praxis
löscht es gespeicherte Überschreibungen wie die X/Y-Schritte pro Millimeter, die
Motorströme und das Microstepping, und es setzt außerdem die Homing-Empfindlichkeit und
die PID-Werte auf ihre Standardwerte zurück. Ob dieses Zurücksetzen allein, ohne
Downgrade, den Fehler unter 6.9.x behebt, wurde nicht berichtet.

### Was Prusa gesagt hat

Ein Prusa-Entwickler wies darauf hin, dass 6.9 die erste Firmware mit Unterstützung für
1.5GT-Riemen ist. Ist diese Option an einem Drucker eingeschaltet, der diese Riemen nicht
hat, wird die Bewegung für den falschen Riemen skaliert, was nach Aussage des
Entwicklers die Messung verfälschen könne. Die beiden Besitzer, die antworteten, hatten sie
ausgeschaltet, und keiner von beiden gab an, 1.5GT-Riemen zu haben; ihre Fehler erklärt
das also nicht. Der Entwickler bat daraufhin um ein Log: `Settings > System > Save Logs To File`
einschalten, die Kalibrierung bis zum Scheitern laufen lassen und das Logging wieder
ausschalten, bevor der USB-Stick abgezogen wird, damit die Datei vollständig geschrieben
wird. Zwei Besitzer hängten Logs an, und Prusa sagte, das Problem werde intern verfolgt.

Mitte Dezember schrieb der Entwickler in #5436, eine mögliche Behebung sei gefunden und
werde in eine Beta-Version kommen statt in die nächste stabile, und verlinkte zwei Tage
später die 9.2.1-alpha mit der Bitte um Logs, ob die Kalibrierung nun gelingt oder
scheitert. Er sagte auch, dass nach dem Anschließen des Beschleunigungssensors die
Kalibrierung manchmal neu gestartet oder der Drucker ganz aus- und wieder eingeschaltet
werden müsse, und dass das ein bekannter Fehler oder möglicherweise ein
Hardwareproblem sei.

Weder die Versionshinweise zu 6.9.1 noch die Titel der Commits zwischen 6.9.0 und 6.9.1
erwähnen Input Shaping oder den Beschleunigungssensor. Die einzige Quelldatei des Input
Shapers, die sich zwischen den beiden Tags geändert hat, enthält lediglich ein kleines
Refactoring der Art, wie Filternamen nachgeschlagen werden. Am INDX ändert 6.9.2 nichts
außer den Filament-Presets für PVA und BVOH, die in den Versionshinweisen zu 6.9.1
angekündigt waren, in jener Version selbst aber fehlten. 6.9.2 berührt keinen Code des
Input Shapers oder des Beschleunigungssensors. Auch die Versionshinweise zu 7.0.0 und
7.0.1 erwähnen weder Input Shaping noch den Beschleunigungssensor.

Die ausführlichen GitHub-Hinweise zu
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0) tun es.
Sie führen eine Behebung für einen Beschleunigungssensor auf, der nach einem
Kommunikationsfehler unter hoher Last bis zu einem Neustart unbrauchbar blieb, sodass
die Input-Shaper- und die Phase-Stepping-Kalibrierung scheiterten. Das passt zum
Fehlerbild hier, doch die Hinweise kennzeichnen es für die MK4-Familie sowie den Core
One und den Core One L, nicht für den INDX, und der Quellcode stimmt damit überein. Die
[Build-Optionen der Firmware](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake)
geben diesen Druckern einen Beschleunigungssensor, der direkt an der Hauptplatine
hängt, während die INDX-Drucker ihren über die INDX-Kopfplatine auslesen. Die
[Commits hinter der Behebung](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/a738685d8ddafbe135315874988ef5dcbf047e81)
überarbeiten den Treiber für den direkt angeschlossenen Beschleunigungssensor, den die
INDX-Firmware
[nicht baut](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/AddMarlin.cmake);
einer von ihnen passt außerdem Interrupt-Prioritäten auf der Hauptplatine an, die der
INDX mit ihnen teilt, um desselben Beschleunigungssensors willen. Die Behebung, wie sie
beschrieben ist, erreicht den INDX also nicht. Auf der Seite des INDX sind die
Kalibrierung selbst, der
[Code, der den Beschleunigungssensor über die Kopfplatine ausliest](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/accelerometer_remote.cpp),
und die Behandlung des Beschleunigungssensors in der Firmware der Kopfplatine selbst in
[7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v7.0.0), 7.0.1
und [8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v7.0.0...v8.0.0)
gegenüber 6.9.2 unverändert, abgesehen von einer Code-Bereinigung im Input-Shaper-Menü.
Andere Teile der Kommunikation zwischen Hauptplatine und Kopfplatine haben sich
geändert, und diese Seite hat nicht nachverfolgt, ob einer davon die Daten des
Beschleunigungssensors auf ihrem Weg berührt.

Zuvor hatten Prusas Versionshinweise zu 6.6.0, der ersten INDX-Firmware, gelegentliche
Fehler bei der Input-Shaper- und der Phase-Stepping-Kalibrierung als bekanntes Problem
aufgeführt, das ein Neustart und ein zweiter Versuch meist beheben würden. Die
Versionshinweise zu 6.6.3, 6.9.0 und 6.9.1 wiederholen das nicht, und niemand in #5436
sagt, ob er einen Neustart versucht hat.

### Berichte zu 9.2.0 und zur Alpha

Das sind einzelne Schilderungen im selben Issue, und sie stimmen nicht alle überein.

- Ein Besitzer eines Core One+ Gen 2 bekam den Fehler auch nach dem Update auf die
  stabile 9.2.0 und sagt, nach der Rückkehr zu 8.0.3 sei die Kalibrierung
  durchgelaufen.
- Ein anderer, der den Fehler unter 9.1.0 gemeldet hatte, schreibt, nach dem Update auf
  9.2.0 sei sie durchgelaufen und das Problem damit gelöst. Die Notes zu 9.2.0 führen
  keine Änderung am Input Shaper auf, und diese Seite kann nicht sagen, warum die
  beiden abweichen.
- Ein dritter installierte die Alpha auf einem Core One+ Gen 2, und die Kalibrierung
  lief durch. Stunden später, mit erneut angeschlossenem Beschleunigungssensor und
  eingeschaltetem Logging, scheiterte sie einmal mit „Measurement failed“; danach kamen
  nach einem Ausschalten einmal ein Fehler „Beschleunigungssensor nicht verbunden“ und
  dann ein normaler Durchlauf. Prusa wertete das Ergebnis so, dass die Alpha geholfen
  hat.

## Was zu tun ist

**Erwägen Sie die 9.2.1-Alpha.** Das ist die Version, von der Prusa sagt, sie behebe den
Fehler, aber es ist eine Vorabversion: Zu der Behebung gibt es oben einen
Besitzertest, und der war nicht sauber. Wenn Sie sie verwenden, hängen Sie ein Log an
#5436 an, worum Prusa gebeten hat.

**Starten Sie nach dem Anschließen des Beschleunigungssensors neu.** Laut Prusa muss die
Kalibrierung manchmal neu gestartet oder der Drucker ganz aus- und wieder eingeschaltet
werden, bevor er den Beschleunigungssensor erkennt.

**Prüfen Sie die Riemeneinstellung.** Der Eintrag **1.5GT Belts** in den
Hardwareeinstellungen des Druckers muss zu den Riemen an der Maschine passen:
eingeschaltet für 1.5GT-Riemen, ausgeschaltet für die ursprünglichen. Nachsehen kostet
nichts, und es ist die einzige Prüfung, die Prusa genannt hat.

Gehen Sie nicht davon aus, dass sie stimmt. Zwei Besitzer stellten in getrennten
Forenthreads fest, dass der Drucker nach dem Flashen der INDX-Firmware angenommen hatte,
die Gen-2-Riemen seien eingebaut. Bei
[einem](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/coreone-with-mmu-upgrade-to-indx/)
traf das zu. Der
[andere](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/)
hatte die Gen-2-Teile noch nicht eingebaut, und die Dock-Kalibrierung scheiterte
daraufhin; siehe
[Dock-Kalibrierung lehnt einige oder alle Docks ab](dock-calibration-rejects-docks.md)
und die [Montagehinweise](../reference/assembly-notes.md). Der Ersteller dieses Issues,
der von 6.6.3 kam, fand die Option ausgeschaltet vor. Prusas Firmware-Quellcode passt zu
beidem: Der gespeicherte Standardwert ist „aus“, doch ein erster Start
oder ein Zurücksetzen auf Werkseinstellungen, das die Hardwarekonfiguration löscht,
wendet die Gen-2-Variante an und schaltet die Option dabei ein. Dass das Flashen der
INDX-Firmware als erster Start zählt, ist erschlossen, nicht bestätigt. Nach derselben
Lesart behält ein Drucker, der ohne Zurücksetzen von 6.6.3 aus aktualisiert wurde —
einer Version ganz ohne Riemeneinstellung —, die Option ausgeschaltet, selbst wenn
seither Gen-2-Riemen eingebaut wurden. Auch das ist aus dem Quellcode erschlossen; der
Gen-2-Besitzer, der diese Riemen hat, gab nicht an, wie die Einstellung bei ihm steht.

Ändern Sie die Einstellung erst, wenn Sie wissen, welche Riemen eingebaut sind; die
Seite [Dock-Kalibrierung lehnt einige oder alle Docks ab](dock-calibration-rejects-docks.md)
beschreibt, wie man sie durch Zählen der Zähne unterscheidet. Der Drucker warnt beim
Ändern, und Prusas Quellcode zeigt, dass die Änderung die Ergebnisse von Homing,
Riemenabstimmung, Rechtwinkligkeit des Portals und X/Y-Selbsttest zurücksetzt. Starten
Sie also neu, wenn Sie dazu aufgefordert werden, und führen Sie die Kalibrierungen von
Anfang an erneut aus, bevor Sie es wieder mit der Input-Shaper-Kalibrierung versuchen.
War die Einstellung bereits richtig, lassen Sie sie, wie sie ist.

**Starten Sie neu und versuchen Sie es noch einmal.** Das kostet nichts, und es war
Prusas Rat bei den Input-Shaper-Fehlern, die in 6.6.0 als bekanntes Problem aufgeführt
waren. `provisional` — niemand hat berichtet, ob es bei diesem Fehler unter 6.9.x hilft.

**Erfassen Sie ein Log und fügen Sie es #5436 hinzu**, statt ein neues Issue zu
eröffnen, und folgen Sie dabei den oben beschriebenen Schritten zum Logging. Geben Sie
an, welche Riemen Sie haben und für welchen Drucker die Firmware Ihr Gerät hält.

**Wenn Sie das Zurücksetzen von Common Misconfigurations versuchen**, verwenden Sie nur
das Preset Fix Common Misconfigurations und lassen Sie jeden anderen Eintrag auf Keep.
Es lässt sich nicht rückgängig machen und verwirft die oben aufgeführten
Überschreibungen und abgestimmten Werte. Verwenden Sie weder Full Reset noch den
Hard-Reset am Ende der Liste noch eine Auswahl, die HW Configuration zurücksetzt: Diese
stellen den Gen-2-Standard des ersten Starts wieder her, die Riemeneinstellung
eingeschlossen, was an einem Drucker mit den ursprünglichen Riemen genau die
Fehlkombination erzeugt, vor der der Entwickler gewarnt hat. Ab 6.9.0 löscht ein
Zurücksetzen von HW Configuration außerdem die gespeicherten Kalibrierungen, sodass
alle erneut ausgeführt werden müssen. Die Versionshinweise zu 7.0.0 führen das als Behebung auf, die
erstmals mit 6.9.0 ausgeliefert wurde, und der Quellcode von 6.9.1 koppelt beides.
Prüfen Sie den Eintrag 1.5GT Belts nach jedem Zurücksetzen erneut.

**Wägen Sie ein Downgrade sorgfältig ab.** Die Rückkehr zu 6.6.3 half zwei Besitzern,
bei denen die Option 1.5GT ausgeschaltet war, wobei einer von ihnen die Kalibrierung
dort später ebenfalls scheitern sah, einem dritten aber erst, nachdem er
zusätzlich Common Misconfigurations zurückgesetzt hatte. Ein Besitzer mit 9.2.0
berichtet, dass bei ihm 8.0.3 funktioniert hat.
Mit der Rückkehr zu 6.6.3 gibt man außerdem auf,
was später kam, darunter die Homing-Korrektur aus 6.9.1 und den Assistenten zur
Rechtwinkligkeit des Portals. An einem Gen-2-Drucker oder an jedem Drucker mit
1.5GT-Riemen ist es wahrscheinlich gar keine Option: Prusa hat 6.6.3 für die Core One
INDX und die Core One+ INDX veröffentlicht, und die Unterstützung für die Gen-2-Hardware
und die 1.5GT-Riemen beginnt mit 6.9.0. Unter 6.6.3 würden diese Riemen also mit den
Schritten pro Millimeter der ursprünglichen Riemen betrieben: dieselbe Art von Fehlkombination,
vor der der Entwickler gewarnt hat, nur in umgekehrter Richtung. Das ist aus den
Versionshinweisen und dem Firmware-Quellcode erschlossen; niemand hat berichtet, es
versucht zu haben.

## Überprüfung

`provisional` — ein GitHub-Issue, dazu Prusas eigene Angabe einer Ursache in den Notes
zur 9.2.1-alpha. Das ist die Aussage des Herstellers über eine Vorabversion; ihr
Quellcode wurde nicht gelesen, und für diese Seite wurde nichts getestet. Erneut geprüft
am 28. Dezember 2026: Das Issue war offen, mit den oben beschriebenen Berichten zu
9.1.0, 9.2.0 und zur Alpha.

Zur früheren Beleglage: Mehrere Besitzer beschreiben in diesem einen Issue denselben Fehler,
doch an einer Stelle gesammelte Berichte sind keine unabhängige Bestätigung. Einer der
fünf fügt außer Zustimmung nichts hinzu, und zwei (der Ersteller und der Gen-2-Besitzer)
machen nur wenige Angaben; der Gen-2-Besitzer sagt nicht, wie bei ihm die Einstellung
1.5GT Belts steht. Der Widerspruch, ob 6.6.3 allein das Problem behebt, ist ungelöst,
und einer der beiden Besitzer, bei denen es half, hat es dort inzwischen scheitern
sehen. Sein Nachtrag ist der einzige Bericht zu 6.9.2 oder zu einer Rückkehr zu 6.9.1,
und er beschreibt, dass der Fehler zur Kalibrierung des Beschleunigungssensors
gewandert ist. Zu 7.0.0, 7.0.1 oder 8.0.0 hat niemand einen Fehlschlag gemeldet, und
ein Besitzer mit 9.1.0 sagt, die Kalibrierung habe unter 7.0.1 und 8.0.x funktioniert.

Die beiden Berichte über die Riemeneinstellung in den Montagehinweisen betreffen die
Einstellung und die Dock-Kalibrierung; keiner von beiden berichtete diesen Fehler. Die
beiden Forenthreads in den Quellen werden nur für diese Berichte zur Riemeneinstellung
angeführt. Keiner der für diese Website gesammelten Forenthreads berichtet über den
Fehler.

**Erstanbieter.** Die Presets unter Factory Reset, was der Eintrag
Common Misconfigurations umfasst, der gespeicherte Standardwert der Riemeneinstellung,
die Gen-2-Variante, die bei einem ersten Start und nach einem Zurücksetzen der
Hardwarekonfiguration angewendet wird, und was eine Änderung der Riemeneinstellung
zurücksetzt, stammen alle aus Prusas Firmware-Quellcode beim Git-Tag 6.9.1 und sind
für den INDX beim Tag 8.0.0 unverändert, abgesehen davon, wie der Reset-Bildschirm
gezeichnet wird; dass 6.6.3 keine Riemeneinstellung hat, stammt aus dem Quellcode bei
dessen Tag. Dass 6.9.2 nur die
Filament-Presets ändert, ergibt sich aus dem
[Vergleich ihres Tags mit dem von 6.9.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2),
und was die stabile 6.9.1 gegenüber der Beta hinzufügt, aus dem Vergleich dieser
beiden Tags. Dass ein Zurücksetzen der Hardwarekonfiguration auch die Kalibrierungen löscht, steht in
den [Versionshinweisen zu 7.0.0](https://help.prusa3d.com/downloads/core-one-indx), als
erstmals mit 6.9.0 ausgeliefert gekennzeichnet, und im Quellcode von 6.9.1. Die Warnung
beim Ändern der Riemeneinstellung ist die des Druckers selbst. Das bekannte
Problem mit Fehlern bei der Input-Shaper-Kalibrierung stammt aus Prusas
Versionshinweisen zu 6.6.0. Die Behebung am Beschleunigungssensor in 8.0.0 und ihre
Kennzeichnung stammen aus den ausführlichen Hinweisen zu 8.0.0; dass sie den INDX nicht
erreicht und dass der Kalibrier- und Beschleunigungssensor-Code des INDX von 6.9.2 bis
8.0.0 unverändert ist, ergibt sich aus den Build-Optionen und dem Vergleich der Tags.
Das ist, was der Code sagt, kein Test an einem Drucker. Die Achsenkorrektur in 9.1.0
stammt allein aus Prusas Notes zu 9.1.0; ihr Quellcode wurde für diese Seite nicht
gelesen.

Was weiterhelfen würde: dass die Behebung in eine stabile Version kommt, mehr
Besitzerergebnisse damit oder ein Bericht in einem separaten Thread oder Issue.

## Verwandte Seiten

- [Dock-Kalibrierung lehnt einige oder alle Docks ab](dock-calibration-rejects-docks.md) —
  dieselbe Riemeneinstellung; wie Sie erkennen, welche Riemen Sie haben, und was eine
  Änderung zurücksetzt
- [Wen Sie kontaktieren](support-and-warranty-path.md) — wenn ein Downgrade keine Option
  ist und das Issue offen bleibt
- [Montagehinweise](../reference/assembly-notes.md) — der Bildschirm der
  Hardwarekonfiguration nach dem ersten Flashen, einschließlich der Riemeneinstellung
