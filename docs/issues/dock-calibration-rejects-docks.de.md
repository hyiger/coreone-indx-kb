---
title:        Dock-Kalibrierung lehnt einige oder alle Docks ab
confidence:   reported
updated:      2026-12-28
author:       hyiger
printer:      Core One, Core One+, Core One+ (Gen 2)
toolhead:     INDX
hotend:       unknown
nozzle:       unknown
firmware:     6.9.0, 6.9.1-beta, 6.9.1; 6.9.2, 7.0.0, 7.0.1 and 8.0.0 by source comparison
sources:
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5444
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5445
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5491
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/coreone-with-mmu-upgrade-to-indx/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/indx_dock_position_defaults.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/toolchanger_utils.h
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/lib/Marlin/Marlin/src/module/prusa/toolchanger_utils_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_dock_calibration/indx_dock_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_dock_calibration/screen_dock_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/printer_variant/coreone.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/printer_variant/coreone.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.0/src/common/printer_variant/coreone.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/persistent_stores/store_instances/config_store/store_definition.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/gui/screen_printer_setup.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/gui/MItem_hardware.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_gantry_squareness/indx_gantry_squareness.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_gantry_squareness/indx_gantry_squareness.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_gantry_squareness/screen_gantry_squareness.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/gantry-squaring-failing/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/v6.9.1-beta/src/feature
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/indx-firmware-7-0-0-stuck-on-reset/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/8-0-0-firmware-for-prusa-core-one-gen-2-indx-core-one-indx/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/856993e7a5223eefe05f16252669b18d92cdac26
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/e0bb99ac6505d18e606b4561c2315d2c12632633
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/596d5330f3a5afde6b6eaefa6f60e9cb12882074
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/indx_dock_calibration/indx_dock_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/indx_gantry_squareness/indx_gantry_squareness.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/indx_gantry_squareness/screen_gantry_squareness.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/indx_dock_position_defaults.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_utils.h
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_utils_indx.cpp
superseded_by:
source_sha:   ef99b1c71305355b368fa207542eda06117baff5648b3e410bdb190622b6722a
---
# Dock-Kalibrierung lehnt einige oder alle Docks ab

!!! warning "Eine Ursache ist zweifach bestätigt; die übrigen stützen sich auf eine Maschine oder einen Thread"
    Eine Riemeneinstellung, die nicht zu den eingebauten Riemen passt, hat die
    Dock-Kalibrierung an zwei Maschinen an einem großen, unveränderlichen Fehler in Y
    scheitern lassen, gemeldet an zwei voneinander unabhängigen Stellen: in einem Bericht
    an jedem Dock, im anderen als Y-Messwert, der sich nicht verändern ließ. Die
    Einstellung zu korrigieren, direkt oder über die Druckervariante, behob beides. Dieser
    Teil ist `reported`. Eine Dock-Reihe, die nur an einem Ende scheitert und einem
    schiefen Portal zugeschrieben wird, stammt von einer einzigen, ungelösten Maschine,
    und ein Assistent zur Rechtwinkligkeit, den die Docks selbst aufhielten, von einer
    weiteren. Die Behebung einer gleichmäßigen Verschiebung durch Nachspannen zu lockerer
    Riemen stützt sich auf einen Besitzer, und die Hinweise zu Riemen und Homing bei einem
    scheiternden ersten Dock stammen von mehreren Besitzern, aber alle aus einem einzigen
    Forenthread. Ein Bericht über die umgekehrte Fehlkombination, Gen-2-Riemen bei
    ausgeschalteter Einstellung, stammt von einem Besitzer. Diese Teile sind
    `provisional` und dort markiert, wo sie vorkommen.

## Zusammenfassung

Die Dock-Kalibrierung misst, wo jedes Dock tatsächlich sitzt, und akzeptiert die Messung
nur, wenn sie in ein enges Fenster um eine in die Firmware einkompilierte Position fällt.
Sie speichert die gemessene Position jedes Docks, aber nur, wenn diese innerhalb des
Fensters liegt; an eine Maschine, deren Docks außerhalb davon sitzen, kann sie sich also
nicht anpassen. Werden Docks abgelehnt, liegt der Hinweis deshalb darin, *welche* Docks
scheitern und in welche Richtung:

- **Docks in Y um denselben Betrag daneben** — oder nur das erste Dock, wenn die
  Kalibrierung nie weiter kommt. X lag in beiden Berichten innerhalb der Toleranz (in
  #5444 an jedem Dock). Prüfen Sie, ob die Einstellung **1.5GT Belts** des Druckers zu
  den tatsächlich eingebauten Riemen passt. Zwei Besitzer behoben es, indem sie die
  Riemeneinstellung an die Hardware anglichen, einer direkt und einer über die
  Druckervariante. Ein dritter, mit einer kleineren gleichmäßigen Verschiebung in die
  andere Richtung, behob es stattdessen durch Nachspannen zu lockerer Riemen (ein
  Besitzer, `provisional`).
- **Der Fehler wächst stetig entlang der Reihe, sodass nur die Docks an einem Ende
  scheitern.** Die Reihe ist gerade, aber gegenüber der X-Achse verdreht. Ein
  Prusa-Entwickler vermutet ein nicht rechtwinkliges Portal; der eine Besitzer mit diesem
  Muster hat es nicht gelöst. `provisional`.
- **Das erste Dock scheitert, und sonst wirkt nichts falsch.** Besitzer in einem Thread
  verweisen auf lockere Riemen, die Rechtwinkligkeit des Portals und die
  Homing-Kalibrierung. Zwei spätere Besitzer im selben Thread brachten die
  Dock-Kalibrierung zum Bestehen, indem sie die Riemen zwischen den Versuchen
  schrittweise nachspannten, doch keiner von beiden beschrieb ein Scheitern allein am
  ersten Dock: Bei einem lagen alle Docks daneben, nachdem ein Werkzeug hängen geblieben
  war und das Homing wiederholt scheiterte (vergleichen Sie den Fall der lockeren Riemen
  im ersten Punkt). `provisional`.

## Fehlercodes, die hierher führen

| Code | Anzeige am Drucker |
|---|---|
| [`36136`](https://help.prusa3d.com/article/calibrate-dock-from-menu-17136-xl-36136-core-one-indx_1037195) | Calibrate dock from menu |

`36136` fordert Sie auf, die Dock-Kalibrierung aus dem Menü Calibrations zu starten.
Lehnt diese Kalibrierung dann ein Dock ab, sind Sie auf dieser Seite richtig.

## Im Einzelnen

### Wogegen die Kalibrierung prüft

Die Firmware hält für jedes Dock eine erwartete Position vor: ein eigenes X für jedes
Dock und an der Core One ein einziges Y, das alle gemeinsam nutzen. Die Core One L hat
eigene Werte, und der Quellcode vermerkt, dass ihr Y noch an weiteren Druckern validiert
werden muss; dieses Y hat sich in 7.0.0 geändert und trägt bei 8.0.0 weiterhin denselben
Vermerk.

Während der Dock-Kalibrierung lässt eine Messung außerhalb eines festen Fensters um die
erwartete Position das betreffende Dock scheitern. Der Fehlerbildschirm zeigt den
gemessenen und den erwarteten Wert und bietet einen erneuten Versuch an. Ohne erneuten
Versuch wird das Dock als nicht kalibriert markiert, sein Werkzeug deaktiviert, und der
Assistent endet an dieser Stelle, sodass alle späteren Docks ungemessen bleiben. Eine
Messung innerhalb des Fensters wird gespeichert und fortan verwendet. Unabhängig davon
hält die Firmware mit einem Werkzeugwechsler-Fehler an, statt eine gespeicherte
Dock-Position zu verwenden, die außerhalb des Fensters liegt.

TODO(verify): die erwarteten Dock-Positionen und die Breite des Akzeptanzfensters. Die
erwarteten Positionen sind Konstanten zur Kompilierzeit in
indx_dock_position_defaults.hpp; das Fenster, ein Versatz je Achse plus ein Spielraum
für Rundungen in der Anzeige, steht in toolchanger_utils.h. Beides wurde beim Git-Tag
6.9.1 gelesen, ist für die Core One bei 8.0.0 unverändert und bleibt zurückgehalten, bis
es an einer Maschine geprüft ist.

Daraus folgen zwei Dinge. Eine Maschine, deren Docks alle um denselben Betrag verschoben
sind, kann nicht bestehen, so genau sie diese auch misst. Und weil ein einziges Y für
alle Docks gilt, scheitert eine Reihe, die vollkommen gerade, aber leicht verdreht ist,
nur an dem Ende, das am weitesten von der erwarteten Linie entfernt liegt.

Die Messung des Assistenten deckt sich mit einer Gegenprobe: Im ersten Bericht unten
stimmte eine Prüfung von Hand eng mit ihr überein. In jenem Fall wurden beide allerdings
mit derselben falschen Riemenskalierung vorgenommen; die Übereinstimmung schließt also
einen Messfehler aus, nicht aber einen Konfigurationsfehler.

Der Melder des ersten Falls sagt, die Maschine habe weder andere Kalibrierungen ausführen
noch drucken können, solange die Docks abgelehnt blieben. Das ist ein einzelner Bericht;
dass die Firmware das Werkzeug eines nicht kalibrierten Docks deaktiviert, passt dazu.

Firmware 8.0.0 vom 22. Oktober 2026 sagt in ihren
[Versionshinweisen](https://help.prusa3d.com/downloads/core-one-indx) zur Dock-Messung
nur, dass sich der Kopf dem Dock nun sanfter nähert. Prusa hat den Quellcode von 8.0.0
am 3. November 2026 veröffentlicht, und er zeigt, was sich geändert hat
([Commit](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/856993e7a5223eefe05f16252669b18d92cdac26)).
Nachdem Sie den Kopf am Dock angesetzt und bestätigt haben, fährt die Kalibrierung ein
kleines Stück zurück, schiebt den Kopf dann weiter in das Dock, bis er anhält, und aus
diesem Haltepunkt wird die Position des Docks errechnet. In 8.0.0 laufen die X- und
Y-Motoren für genau diesen einen Schub mit verringertem Strom und kehren danach zu ihrem
normalen Strom zurück. Geschwindigkeit, Strecke und Richtung des Schubs sind wie zuvor.
Ein Kommentar neben der Änderung nennt den Grund: Bei vollem Strom biegt der Schub die
vordere Platte durch, vermutlich die, an der die Docks montiert sind. Geändert hat sich
also die Kraft, und zwar genau bei der Bewegung, aus der der Messwert stammt. Die
erwarteten Positionen, das Fenster und alle übrigen Schritte der Messung sind für die
Core One unverändert.

TODO(verify): der verringerte XY-Motorstrom, den 8.0.0 für den Schub in das Dock
verwendet, eine Konstante in indx_dock_calibration.cpp beim Git-Tag 8.0.0. Als
Motorstrom zurückgehalten.

Gab die Platte unter dem alten Schub nach, hielt der Kopf weiter innen an, als das Dock
tatsächlich sitzt, und ein sanfterer Schub könnte die Messwerte leicht verschieben. Das
ist ein Schluss dieser Seite: Der Quellcode nennt keine Größe für den Effekt, und bisher
hat kein Besitzer berichtet, ob Docks, die unter früherer Firmware scheiterten, unter
8.0.0 bestehen oder umgekehrt. Dieselbe Version senkt vor dieser Kalibrierung außerdem
das Bett weiter ab, sodass Sie beim manuellen Schritt mehr Platz für die Hände haben
([Commit](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/596d5330f3a5afde6b6eaefa6f60e9cb12882074));
an der Messung selbst ändert das nichts.

### Docks in Y um denselben Betrag abgelehnt: die Riemeneinstellung

An einer ursprünglichen, mit dem INDX-Kit umgebauten Core One wurde jedes Dock in Y um
dieselbe Strecke zu kurz gemessen, während X an jedem Dock innerhalb der Toleranz lag
([#5444](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5444)). Ein Zurücksetzen
auf Werkseinstellungen und ein frisches Flashen änderten nichts. Ein Prusa-Entwickler
nannte die Riemeneinstellung als wahrscheinliche Ursache, und so erwies es sich: Die
Maschine hatte die älteren 2GT-Riemen, während die Firmware auf 1.5GT eingestellt war.
Nachdem die Einstellung passend geändert und die Dock-Kalibrierung erneut ausgeführt
worden war, bestand jedes Dock.

Der Besitzer erklärt, warum das Zurücksetzen nicht half: Der Einrichtungsassistent fragt
erneut, welche Druckervariante man hat, und dieselbe Antwort stellte dieselbe
Riemeneinstellung wieder her. Prusas Firmware-Quellcode passt zu dieser Darstellung.
Sein Bildschirm für die Druckereinrichtung führt die Variante und, getrennt davon, die
Riemeneinstellung auf, und beide sind aneinander gekoppelt: Von den drei
Core-One-Varianten (Core One, Core One+ und Core One+ Gen2) schaltet nur die
Gen2-Variante die 1.5GT-Riemeneinstellung ein, zusammen mit weiteren Merkmalen dieser
Ausführung, und die Wahl einer der beiden früheren Varianten schaltet sie aus.
Standardmäßig setzt die Firmware beim ersten Start und nach einem Zurücksetzen auf
Werkseinstellungen, das die Hardwarekonfiguration löscht, die Gen2-Variante, sowohl beim Git-Tag 6.9.0 als auch bei 6.9.1, was
zu der unten wiedergegebenen Bemerkung des Entwicklers passt, der Standard sei 1.5GT.
Eine Maschine ohne das Gen-2-Upgrade muss nach jedem Zurücksetzen wieder umgestellt
werden.

Warum der Fehler in Y auftritt: Die Riemeneinstellung ändert die Schritte pro Millimeter
für X und Y, mit denen die Firmware rechnet, sodass auf den falschen Riemen jede
Bewegung um einen kleinen festen Prozentsatz skaliert wird. Der Fehler wächst mit dem
Abstand von der Home-Position, und die Docks sitzen am fernen Ende des Y-Verfahrwegs. Ein
gleich großer Y-Fehler an jedem Dock ist das Erkennungsmerkmal. Die Einstellung ändert
auch die X-Schritte, doch #5444 fand X an allen fünf Docks innerhalb der Toleranz; ein
X-Fehler gehört also nicht zum gemeldeten Erkennungsmerkmal.

In beiden Berichten war die 1.5GT-Einstellung aktiv, obwohl 2GT-Riemen eingebaut waren.
Der Kopf fährt dann weiter, als die Firmware zählt, und die Docks werden vor ihrem
erwarteten Y gemessen, näher an der Home-Position. Nach derselben Rechnung lägen sie bei
der umgekehrten Fehlkombination jenseits davon; das ist ein Schluss dieser Seite, und
keiner der beiden Berichte deckt diesen Fall ab.

TODO(verify): wie groß diese gleichmäßige Verschiebung an den Docks ist. In #5444 wird
ein Wert durchgerechnet; er bleibt als Betrag eines Versatzes zurückgehalten, bis er hier
gemessen ist.

`provisional` — ein Besitzer. Die umgekehrte Fehlkombination ist inzwischen beschrieben
worden, im
[Thread zum Ausrichten des Portals](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/gantry-squaring-failing/).
Die Warnung lautet, dass bei einer INDX-Maschine nach dem Gen-2-Upgrade die
Riemeneinstellung von Hand auf 1.5GT umgestellt werden muss. Das passt zum Quellcode,
sofern zuvor eine Variante ohne Gen 2 gewählt und beibehalten wurde: Die Einstellung
folgt der Druckervariante, nicht den eingebauten Riemen (nach einem Zurücksetzen auf
Werkseinstellungen, und möglicherweise nach dem Flashen, ist die Gen2-Variante mit
eingeschalteter Einstellung voreingestellt). Bleibt sie ausgeschaltet, scheitert laut
diesem Bericht der Assistent zur Rechtwinkligkeit unter 6.9.2 und neuer, während ältere
Firmware stattdessen die Y-Achse um einen dort genannten Betrag daneben meldet. Prusas
Quellcode zeigt den Assistenten zwischen 6.9.1, wo er erstmals erscheint, und 6.9.2
unverändert
([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)),
die dort beschriebene Versionsgrenze erklärt sich also nicht aus dem Assistenten selbst.
Der Bericht sagt nicht, welche Kalibrierung diesen Wert zeigte, ob der Assistent an
seiner Messung der Schiefstellung scheiterte oder gar nicht messen konnte, und auch
nicht, worauf sich das Vorzeichen des genannten Werts bezieht; die Schilderung bestätigt
die oben erschlossene Richtung also weder, noch widerspricht sie ihr.

TODO(verify): der Y-Fehler, den ein Besitzer unter Firmware älter als 6.9.2 für
1.5GT-Riemen bei ausgeschalteter Einstellung meldet, aus dem Thread zum Ausrichten des
Portals. Als Betrag eines Versatzes zurückgehalten.

Ein zweiter Besitzer stieß in einem davon unabhängigen Forenthread auf dieselbe Hürde:
Das Andocken scheiterte mit einem Y-Messwert, der sich durch nichts, was er versuchte,
verändern ließ, und der Wert, den er nennt, ist im Wesentlichen der aus #5444
([Docking-Kalibrierung des Werkzeugkopfs schlägt fehl](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/)).
Sein Drucker war als Gen-2-Maschine konfiguriert, obwohl noch keines der Gen-2-Teile, zu
denen die neueren Riemen gehören, eingebaut war. Die Wahl einer Druckervariante ohne
Gen 2 in den Systemeinstellungen, die laut dem oben genannten Quellcode auch die
1.5GT-Riemeneinstellung ausschaltet, ließ die Dock-Kalibrierung bestehen, beim zweiten
Durchlauf. Der Wechsel der Variante schaltete mit der Riemeneinstellung auch die übrigen
Gen-2-Merkmale aus und hebt deshalb für sich genommen die Riemen nicht als Ursache
hervor; erst die Übereinstimmung des Y-Werts mit #5444 weist auf sie hin.

Er glaubt, das Flashen der Firmware für den Umbau habe die Konfiguration von selbst auf
Gen 2 umgestellt. Ein weiterer Besitzer erlebte in
[einem anderen Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/coreone-with-mmu-upgrade-to-indx/)
dasselbe direkt nach dem Flashen der INDX-Firmware: Der Drucker hatte angenommen, die
Gen-2-Riemen seien eingebaut — in seinem Fall zu Recht, auch wenn der Drucker das nicht
wissen konnte. Prusas Quellcode setzt beim ersten Start die Gen2-Variante, was beides
erklären würde. Dass das Flashen der INDX-Firmware als erster Start zählt, ist aus dem
Quellcode erschlossen, nicht bestätigt.

**Welche Riemen haben Sie?** Das Gen-2-Upgrade bringt die 1.5GT-Riemen mit. Laut dem
Prusa-Entwickler in #5444 ist die Firmware standardmäßig auf 1.5GT eingestellt, und eine
Core One+ ohne das Gen-2-Upgrade hat höchstwahrscheinlich 2GT; die ursprüngliche Core One
in jenem Bericht hatte ebenfalls 2GT. Zählen Sie im Zweifel die Zähne auf einer
abgemessenen Länge: Ein 1.5GT-Riemen hat auf derselben Strecke ein Drittel mehr Zähne
als ein 2GT-Riemen.

Der Drucker selbst warnt beim Ändern der Einstellung, dass die falsche Wahl Maß- und
Homing-Fehler verursacht und dass einige Kalibrierungen zurückgesetzt werden. Prusas
Quellcode zeigt, welche: Die Änderung setzt die Ergebnisse von Homing, Riemenabstimmung,
Rechtwinkligkeit des Portals und X/Y-Achsen-Selbsttest zurück. Starten Sie also neu,
wenn der Drucker Sie dazu auffordert, und führen Sie dann die Kalibrierfolge von Anfang
an erneut aus, statt nur die Dock-Kalibrierung. Dieselbe Einstellung ist auch bei der
Werkzeug-Offset-Kalibrierung das Erste, was auszuschließen ist; siehe
[Werkzeug-Offset-Kalibrierung schlägt fehl](offset-sensor-board-failure.md).

**Nicht jede gleichmäßige Verschiebung ist die Riemeneinstellung.** `provisional` — ein
Besitzer. Im selben Forenthread behob ein Besitzer, dessen Docks alle um einen kleineren,
gemeinsamen Betrag in Y danebenlagen, und zwar jenseits des erwarteten Y statt davor, das
Problem, indem er viel zu lockere Riemen nachspannte; eine Änderung der
Riemeneinstellung erwähnt er nicht. Seine Riemen klangen schon im lockeren Zustand in
der richtigen Tonhöhe. Er spannte sie deutlich darüber hinaus, wechselte dann zwischen
dem Rechtwinkligstellen des Portals und dem erneuten Abstimmen der Riemen ab, bis keines
das andere mehr störte, und führte schließlich jede Kalibrierung von Anfang an erneut
aus, wonach die Dock-Kalibrierung bestand. Das ist die Methode eines Besitzers, nicht
Prusas Verfahren: Folgen Sie Prusas Anleitung zur Riemenspannung, und spannen Sie die
Riemen nicht zu stark.

### Fehler, der entlang der Reihe wächst: eine verdrehte Dock-Linie

`provisional` — eine Maschine, ungelöst.

An einer Core One+ (Gen 2) mit acht Docks unter 6.9.1-beta gibt der Besitzer an, dass die
Riemeneinstellung für seine Gen-2-Riemen korrekt war und dass sich drei Durchläufe je
Dock fast exakt wiederholten
([#5491](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5491)). Das gemessene Y
wanderte stetig vom ersten bis zum letzten Dock, auf einer nahezu perfekten Geraden. Die
letzten beiden Docks fielen aus dem Fenster, und das davor lag auf dessen Rand. Der
Besitzer prüfte die Werkzeughalter, und jedes Dock saß auf derselben Linie, was ein
einzelnes verschobenes Dock ausschließt.

Der Besitzer hatte die Rechtwinkligkeit zunächst durch Ausmessen gedruckter Quadrate
ausgeschlossen, aber schon vor Prusas Antwort bemerkt, dass eine Seite selbst bei
nominell rechtwinkligem Portal weiter außen saß. Ein Prusa-Entwickler deutete es als
nicht rechtwinkliges Portal und verwies auf den in 6.9.1 neuen Assistenten zur
Rechtwinkligkeit des Portals. An dieser Maschine ausgeführt, meldete der Assistent eine
Schiefstellung weit außerhalb der Toleranz, die der Entwickler daraufhin nannte und
oberhalb derer das Homing unzuverlässig werden soll. Der Besitzer sagt, das Portal nach
der Anleitung rechtwinklig auszurichten lasse die Portalkalibrierung scheitern, während
ein Verziehen, bei dem eine Seite einen Spalt zeigt, diese bestehen lasse und alles
andere zunichtemache. Nach Wochen mit dem Support war es am 29. September 2026 noch
immer ungelöst.

Am 8. Oktober 2026 meldete sich der Entwickler mit Rückfragen statt mit einer Lösung. Er
fragte, was der Besitzer mit einer scheiternden Portalkalibrierung meine, sagte, er
könne nicht nachvollziehen, wie ein verzogenes Portal sie bestehen lassen sollte, und
fragte, ob vor der Prüfung der Rechtwinkligkeit die Düsen aus den Docks 1 und 8 genommen
worden seien, wie es der Assistent verlangt. Als diese Seite aktualisiert wurde, stand
die Antwort des Besitzers noch aus.

TODO(verify): die Toleranz für die Rechtwinkligkeit des Portals, die der Prusa-Entwickler
in #5491 nannte. Der Assistent in 6.9.1 prüft gegen denselben Wert, eine Konstante in
indx_gantry_squareness.hpp, die auch sein Ergebnisbildschirm anzeigt, bei 8.0.0
unverändert. Als Montageeinstellung zurückgehalten.

Wie der Assistent misst, ist für diesen Austausch von Belang. Laut Prusas Quellcode in
6.9.1 führt er zuerst ein Homing aus, fährt dann den leeren Kopf in die beiden äußersten
Docks, bis er blockiert, und wertet den Unterschied der beiden Haltepunkte in Y als
Schiefstellung. Er verlangt, dass die Docks 1 und 8 vorher geleert werden. Schlägt die
Messung selbst fehl, fordert er dazu auf, das zu prüfen; eine Schiefstellung über der
Grenze beantwortet er dagegen mit der Aufforderung, das Portal nach der Anleitung
auszurichten. Daraus folgt, dass der Assistent die Rechtwinkligkeit an der Dock-Reihe
misst: Er erfasst dieselbe Neigung, die die Dock-Kalibrierung ablehnt, und kann für sich
genommen ein schiefes Portal nicht von einer Dock-Reihe unterscheiden, die gegenüber
einem rechtwinkligen Portal aus der Linie liegt. Lägen die Docks dieser Maschine aus der
Linie, würde ein nach der Anleitung rechtwinklig ausgerichtetes Portal den Assistenten
scheitern lassen und ein den Docks folgend verzogenes ihn bestehen lassen, was zur
Schilderung des Besitzers passt, sofern mit der von ihm erwähnten Portalkalibrierung
dieser Assistent gemeint ist; um genau diese Klarstellung hat der Entwickler gebeten.
Das ist die Lesart dieser Seite aus dem Quellcode, nicht Prusas Erklärung, und niemand
hat sie an der Maschine geprüft.

Firmware 8.0.0 ändert, was der Assistent mit einer Schiefstellung über der Grenze
anfängt, nicht aber, wie er sie misst
([Commit](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/e0bb99ac6505d18e606b4561c2315d2c12632633)).
Laut den Versionshinweisen auf GitHub führt er nun durch das Neuausrichten des Portals.
Im Quellcode endet er nicht mehr mit einem Verweis auf die Anleitung, sondern fordert
Sie auf, bei weiterhin von der Messung abgeschalteten Motoren den Kopf nach hinten zu
schieben, an beiden Enden nach einem Spalt zwischen Portal und Riemenspanner zu sehen
und, falls es einen gibt, die Anleitung zu nutzen, deren Code dabei auf dem Bildschirm
bleibt. Danach misst er erneut, so oft wie nötig, wobei die Docks 1 und 8 die ganze
Zeit leer bleiben.
Die Messmethode, die beiden verwendeten Docks und die Grenze sind wie in 6.9.1. Die
hinzugekommene Prüfung, das Portal an beiden Riemenspannern anliegend, ist eine
mechanische, an der kein Dock beteiligt ist. Unter 8.0.0 wäre eine Schiefstellung, die
bestehen bleibt, obwohl diese Prüfung an keinem Ende einen Spalt findet, also selbst ein
Hinweis: Der Assistent würde dann etwas anderes als das Portal messen, etwa eine
Dock-Reihe, die aus der Linie liegt, oder etwas, das den Kopf zurückhält, wie im
nächsten Abschnitt. Das ist die Lesart dieser Seite aus dem Quellcode; niemand hat
berichtet, den Assistenten von 8.0.0 an dieser Maschine ausgeführt zu haben.

Der Besitzer hat Prusa gebeten, Docks gegen eine Linie zu validieren, die durch die
gemessenen Docks gelegt wird, statt gegen ein festes Y, sodass eine gleichmäßig verdrehte
Reihe bestehen könnte, während ein einzelnes verschobenes Dock weiterhin auffiele. Diese
Anfrage ist offen und als INDX-Erweiterung gekennzeichnet, ohne Zusage von Prusa.

### Der Assistent zur Rechtwinkligkeit, von den Docks aufgehalten

`provisional` — ein Besitzer, ein Thread.

Ein zweiter Bericht zum Assistenten zur Rechtwinkligkeit stammt von einer anderen
Maschine, und dort waren die Docks selbst eindeutig beteiligt. An einer ursprünglichen
Core One, in die das Gen-2- und das INDX-Upgrade in einem Zug eingebaut wurden, scheiterte
der Assistent mit einer Schiefstellung, die ein Vielfaches über seiner Grenze lag und von
Durchlauf zu Durchlauf stark schwankte
([Ausrichten des Portals scheitert](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/gantry-squaring-failing/)).
Beim Zusehen bemerkte der Besitzer, dass der Kopf links zu früh anhielt, an den
gefederten Knöpfen der Docks 1 und 2, während er rechts jedes Mal den ganzen Weg fuhr.
Keiner der beiden Knöpfe fühlte sich schwergängiger an als der an Dock 8, und sonst war
nichts im Weg. Mit abgenommenen Docks 1 und 2 bestand der Assistent.

Das passt dazu, wie der Assistent misst, wie oben beschrieben: Er nimmt die Stelle, an
der der Kopf blockiert, als Position des jeweiligen Docks, sodass alles, was den Kopf auf
einer Seite zurückhält, als Schiefstellung erscheint. Das ist die Lesart dieser Seite aus
dem Quellcode, in diesem Punkt bis 8.0.0 unverändert, zusammen mit dem Bericht eines
Besitzers; warum die Knöpfe den Kopf an jener Maschine aufhielten, wurde nicht geklärt,
und ob an der Maschine mit der verdrehten Reihe etwas Ähnliches mitspielte, ist nicht
bekannt. Ein späterer Beitrag im selben Thread, von einem anderen Besitzer, verweist
stattdessen auf die Riemeneinstellung (siehe den Abschnitt zur Riemeneinstellung oben);
ob das auf diese Maschine zutraf, hat niemand gesagt.

Ein anderer Besitzer schlug vor, zu prüfen, ob die Platte, auf der die Docks montiert
sind, an beiden Enden bündig sitzt, und die Docks 1 und 8 zu tauschen, um zu sehen, ob
der Fehler mit dem Dock wandert. Ob der Threadersteller eines davon versucht hat, sagt
er nicht.

Nachdem die Riemen neu abgestimmt waren, scheiterte dieselbe Maschine an der
Homing-Kalibrierung mit einem vorzeitigen Endschalter-Auslösen, einem eigenen
Homing-Fehler, der in
[#5520](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5520) verfolgt wird. Der
Besitzer behob das, indem er zu 6.9.1-beta zurückkehrte. Diese Version ist älter als der
Assistent zur Rechtwinkligkeit; die Rückkehr erledigte also den Homing-Fehler, sagt aber
nichts über die Messung des Assistenten aus. Am 8. November 2026 war #5520 noch offen.
Zwei Besitzer meldeten dort denselben Homing-Fehler unter 7.0.0, zwei weitere betroffene
Besitzer stellten Logs von 7.0.1 ein, einer davon mit der Angabe, dass der Fehler
bleibt, und mehrere spätere Kommentatoren berichten, dass er auch unter 8.0.0 noch
auftritt, keiner davon im Zusammenhang mit der Dock-Kalibrierung. Die Versionshinweise
zu 7.0.1 und 8.0.0, die ausführlichen auf GitHub eingeschlossen, sagen nichts zum
Homing. Am 10. November stellte ein Prusa-Entwickler dort einen Build von 8.0.2-alpha
ein, dessen Homing-Kalibrierung den Motorstrom selbst wählt, und das Log eines
Besitzers damit sah behoben aus; die Einzelheiten stehen auf der
[Seite zur Wägezelle](loadcell-emi-noise.md). Diese Änderung wurde am
2. Dezember 2026 mit 8.0.3 ausgeliefert und steckt in 9.1.0. Bis zum 9. Dezember hat
in #5520 niemand gesagt, ob sie an der Dock-Kalibrierung etwas ändert. Laut Prusas
[Notes zu 9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0),
erschienen am 17. Dezember, behebt dieses Release die verbliebene Ursache des
Homing-Fehlers, und Prusa hat #5520 inzwischen geschlossen; zur Dock-Kalibrierung sagen
die Notes nichts. Ein
weiterer Besitzer berichtet dort, dass an seinem Drucker, der ebenfalls den Homing-Fehler
zeigt, auch die Dock-Kalibrierung stockte: Unter 6.9.2 war er kaum über das vierte Dock
hinausgekommen, und nach der Rückkehr zu 6.9.0, wo der Homing-Fehler schwächer ausfiel,
aber weiterhin auftrat, schaffte er den Dock-Schritt. Dass der Homing-Fehler das
Scheitern der Docks verursachte, sagt er nicht, und ein anderer Kommentator vermutet bei
dieser Maschine mehr als nur den Motorfehler, da die meisten Besitzer mit diesem Fehler
unter 6.9.1-beta offenbar jede Kalibrierung bestehen. Das ist ein Besitzer
(`provisional`), und er sagt nicht, wie die Docks scheiterten.

### Das erste Dock scheitert, sonst ist nichts offensichtlich falsch

`provisional` — mehrere Besitzer, aber alle in einem Forenthread.

[Derselbe Forenthread](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/toolhead-docking-calibration-fails/)
sammelt die Ratschläge der Besitzer und die Lösungen, die funktionierten:

- **Beim manuellen Schritt** sollte der Kopf das Werkzeug vollständig umschließen, mit
  bündigen vorderen Flächen, und Sie sollten ihn beim ersten Tastendruck weiterhin dort
  halten.
- **Nichts im Weg**: der Zaun („Fence“) bündig mit dem Rahmen,
  der Abfallbehälter frei und der volle Verfahrweg für den Kopf verfügbar.
- **Riemen und Homing.** Ein weiterer Besitzer, der vermutlich dieselbe Kalibrierung
  beschreibt (er nennt sie Werkzeugkalibrierung), brachte sie erst nach weiterer Arbeit
  an den Riemen und einer erneuten Homing-Kalibrierung zum Bestehen. Der Bericht über die
  lockeren Riemen oben stammt ebenfalls aus diesem Thread.
- **Das Abstimmwerkzeug.** Ein Besitzer sagt, Prusas App zur Riemenabstimmung gebe für
  INDX-Riemen, ob Gen 2 oder nicht, keine Zielwerte vor, sodass die Spannung durch
  Ausprobieren eingestellt werde; ein anderer fand, dass die App mit den ursprünglichen
  Riemen funktionierte, war sich aber unsicher, ob ihre Zielwerte zu den neueren passen.

Ein Besitzer schrieb am 30. September 2026, dass fünf Versuche, die Riemen neu
abzustimmen, das Portal neu auszurichten und die Homing-Kalibrierung erneut auszuführen,
das Y des ersten Docks nicht in den zulässigen Bereich gebracht hätten. Ob er die weiter
oben im selben Thread angesprochene Riemeneinstellung geprüft hat, sagt er nicht, und er
hat sich seitdem nicht wieder gemeldet.

Die nächsten Beiträge, vom 11. Oktober 2026, beschreiben ein langsameres Vorgehen beim
Spannen. Ein Besitzer, dessen Dock-Kalibrierung durchweg danebenlag, nachdem ein Werkzeug
hängen geblieben war und das Homing immer wieder scheiterte, spannte beide Riemenspanner
in kleinen Schritten nach und führte nach jedem Schritt die Dock-Kalibrierung an einem
einzelnen Werkzeug erneut aus, bis sie bestand. Er weist darauf hin, dass die Lösung
auch im Lockern liegen könne, und warnt vor zu starkem Spannen. Ein zweiter Besitzer
brachte danach auf demselben Weg alle acht Docks durch. Keiner von beiden beschreibt ein
Scheitern, das auf das erste Dock beschränkt war: Beim ersten lagen alle Docks daneben
(vergleichen Sie den Bericht über die lockeren Riemen oben, auch wenn dieser Besitzer
weder Richtung noch Betrag nennt), und der zweite sagt nicht, wie die Kalibrierung bei
ihm scheiterte; das zeigt also nicht, dass ein allein scheiterndes erstes Dock auf
dieselbe Behandlung anspricht. Das ist ein Weg, eine Spannung zu suchen, kein Zielwert
dafür, und es bleibt ein Thread: `provisional`. Prusas Anleitung zur Riemenspannung
bleibt die Referenz, und da die Spannung in die übrigen Kalibrierungen eingeht, ist es
der Vorschlag dieser Seite, sie von Anfang an erneut auszuführen, sobald die Docks
bestehen; ob die beiden Besitzer das taten, sagen sie nicht.

TODO(verify): die Größe jedes Spannschritts und die gesamte Drehung der Riemenspanner,
die ein Besitzer brauchte, aus dem Thread zur Docking-Kalibrierung des Werkzeugkopfs. Als
Spanneinstellung zurückgehalten.

## Was zu tun ist

**Gerade die INDX-Firmware geflasht oder gerade die Gen-2-Riemen eingebaut?** Prüfen
Sie die Einstellung **1.5GT Belts** anhand der tatsächlich eingebauten Riemen, bevor Sie
irgendeine Kalibrierung ausführen. Das Flashen kann sie an einer Maschine ohne diese
Riemen einschalten; ihr Einbau lässt sie, wie sie war (die Warnung eines Besitzers für
den zweiten Fall, `provisional`).

**Lesen Sie die Werte ab, bevor Sie etwas ändern.** Der Fehlerbildschirm zeigt die
gemessene und die erwartete Position des abgelehnten Docks. Notieren Sie, welche Docks
scheitern und wie weit jedes in X und in Y danebenliegt. Das Muster verweist weit besser
auf die Ursache als jeder einzelne Messwert.

**Docks in Y um denselben Betrag daneben, oder der Assistent hielt beim ersten Dock mit
einem Y-Fehler an: Prüfen Sie zuerst die Riemeneinstellung.** Das kostet nichts, und es
ist die einzige Ursache auf dieser Seite, hinter der zwei bestätigte Behebungen stehen.
Bestimmen Sie zuerst die Riemen, durch Zählen der Zähne wie oben beschrieben. Stellen Sie
dann den Schalter **1.5GT Belts** selbst passend dazu ein; wählen Sie eine
Druckervariante nur, wenn jedes Teil dieser Ausführung dem Eingebauten entspricht.
Führen Sie die Kalibrierungen von Anfang an erneut aus, da die Änderung mehrere davon
zurücksetzt. War die Einstellung bereits richtig, ist als Nächstes die Riemenspannung an
der Reihe.

**Fehler, der entlang der Reihe wächst: Prüfen Sie die Rechtwinkligkeit.** Führen Sie
unter 6.9.1 oder neuer den Assistenten zur Rechtwinkligkeit des Portals aus, nachdem Sie
wie verlangt die Düsen aus den Docks 1 und 8 genommen haben. Laut Prusas Quellcode misst
er von 6.9.1 bis 8.0.0 auf dieselbe Weise; 8.0.0 ergänzt das oben beschriebene geführte
Neuausrichten. Die Revision des INDX-Handbuchs vom 22. Oktober 2026
auf derselben [Download-Seite](https://help.prusa3d.com/downloads/core-one-indx) führt
den Assistenten unter ihren Ergänzungen auf; Prusa dokumentiert ihn also inzwischen.
Ein Besitzer berichtet, dass der Assistent unter 7.0.x mit einem internen Fehler
abstürzt (`provisional`, siehe Überprüfung). Meldet der Assistent eine deutliche
Schiefstellung, richten Sie zuerst das Portal nach der
Anleitung rechtwinklig aus, und behandeln Sie das Scheitern der Docks als
wahrscheinliches Symptom davon. Da er
an denselben Docks misst, ist er keine unabhängige Prüfung der Docks; lässt er
sich durch ein Ausrichten des Portals nach der Anleitung nicht zufriedenstellen oder
meldet er unter 8.0.0 weiterhin eine Schiefstellung, nachdem seine eigene Prüfung an
keinem Ende einen Spalt gefunden hat, teilen Sie das dem Support mit, zusammen mit den
Dock-Werten. Ist die gemeldete Schiefstellung
unplausibel groß oder springt sie zwischen den Durchläufen, beobachten Sie, wo der Kopf
an beiden Enden anhält, bevor Sie das Portal anfassen: An einer Maschine hielten ihn die
Knöpfe der Docks zu früh auf (`provisional`, siehe oben).

**Keines der beiden Muster:** Arbeiten Sie Riemenspannung, Rechtwinkligkeit des Portals
und Homing-Kalibrierung durch, und führen Sie dann die Kalibrierungen von Anfang an
erneut aus, statt nur den Dock-Schritt zu wiederholen.

**Weiterhin keine Lösung:** Wenden Sie sich mit den gemessenen Werten jedes Docks an den
Support. Siehe [wen Sie kontaktieren](support-and-warranty-path.md).

## Überprüfung

`reported` für die Ursache Riementyp: Zwei Besitzer an zwei voneinander unabhängigen
Stellen — einem Fehlerbericht zur Firmware und einem Forenthread — behoben jeweils eine
Dock-Kalibrierung, die an einem großen, unveränderlichen Y-Fehler festhing, indem sie die
Riemen- oder Gen-2-Konfiguration an die Hardware anpassten. Im Fehlerbericht benannte
ein Prusa-Entwickler die Ursache, bevor der Besitzer sie bestätigte.

**Erstanbieter.** Wie die Firmware ein Dock validiert — feste erwartete Positionen, ein
gemeinsames Y an der Core One, ein festes Fenster und was mit einem Dock geschieht, das
außerhalb davon liegt —, stammt aus Prusas öffentlichem Firmware-Quellcode, gelesen beim
Release-Tag 6.9.1. Die Kopplung zwischen Druckervariante und Riemeneinstellung, die
Gen2-Variante als Standard beim ersten Start und nach einem Zurücksetzen auf
Werkseinstellungen, das die Hardwarekonfiguration löscht, sowie die Kalibrierungen, die eine Änderung der Riemeneinstellung
zurücksetzt, stammen aus demselben Quellcode, ebenso, wie der Assistent zur
Rechtwinkligkeit des Portals misst und an welcher Grenze er das Bestehen festmacht. Die
am 7. Oktober 2026 veröffentlichte Firmware 6.9.2 ergänzt 6.9.1 um die
Filament-Voreinstellungen für PVA und BVOH und um nichts weiter, was einen INDX betrifft
([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)),
sodass alles, was hier beim Git-Tag 6.9.1 gelesen wurde, für sie unverändert gilt.
Firmware 7.0.0 (15. Oktober 2026), 7.0.1 (19. Oktober) und 8.0.0 (22. Oktober) erschienen
zunächst nur mit den kurzen Hinweisen auf der
[Download-Seite](https://help.prusa3d.com/downloads/core-one-indx). Am 3. November 2026
veröffentlichte Prusa ihren Quellcode zusammen mit ausführlichen Versionshinweisen
([7.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0),
[7.0.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1),
[8.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0)).
Gegenüber 6.9.2
([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0))
sind die Validierung der Docks, die erwarteten Positionen und das Fenster der Core One,
die Kopplung zwischen Variante und Riemeneinstellung, die Kalibrierungen, die eine
Riemenänderung zurücksetzt, sowie Messung und Grenze des Assistenten zur
Rechtwinkligkeit in allen drei Versionen gleich; was bei 6.9.1 gelesen wurde, gilt also
auch für sie. 7.0.0 und 7.0.1 ändern an dem, was diese Seite betrifft, nur interne
Strukturen, abgesehen vom erwarteten Y der Core One L; die einzige aufgeführte Korrektur
von 7.0.1 betrifft ein Hängenbleiben beim Start. 8.0.0 bringt die drei oben
beschriebenen Änderungen: den sanfteren Schub in das Dock, das geführte Neuausrichten im
Assistenten und ein tiefer abgesenktes Bett bei den Kalibrierungen, bei denen Sie ins
Innere greifen. Die
[Forenankündigung](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/8-0-0-firmware-for-prusa-core-one-gen-2-indx-core-one-indx/)
von 8.0.0 nennt die erste und die letzte, das
geführte Neuausrichten erwähnen aber nur die Hinweise auf GitHub. Die Revision des
INDX-Handbuchs, die am selben Tag wie 8.0.0 auf der Download-Seite erschien, führt den
Assistenten zur Rechtwinkligkeit unter ihren Ergänzungen auf. Im
[Quellcode von 6.9.1-beta](https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/v6.9.1-beta/src/feature)
fehlt der Assistent zur Rechtwinkligkeit, weshalb eine Rückkehr zu dieser Version nichts
über ihn aussagen kann. Der Warntext zur Riemeneinstellung ist der des Druckers selbst.
Eine frühere Anfrage
([#5445](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5445)), Docks gegen
eine an der Maschine gemessene Referenz zu validieren, wurde als nicht geplant
geschlossen. Der Entwickler gab die Sicht des Teams wieder und hielt es beim derzeitigen
Entwicklungsstand für viel Aufwand bei geringem Nutzen, ohne die Idee zu verwerfen,
nachdem die Riemeneinstellung den ursprünglichen Fall erklärt hatte.

`provisional`: Der Fall der verdrehten Reihe ist eine Maschine; der Besitzer berichtet,
das Portal nicht nach der Anleitung rechtwinklig ausrichten zu können, ohne die
Portalkalibrierung scheitern zu lassen, der Support hat es noch nicht gelöst, und die
Rückfragen des Entwicklers sind unbeantwortet. Der von den Knöpfen der Docks
aufgehaltene Assistent zur Rechtwinkligkeit ist ein Besitzer in einem Thread, und der
Dock-Schritt, der neben dem Homing-Fehler kaum über das vierte Dock hinauskam, ist ein
Besitzer in #5520. Der Absturz des Assistenten unter 7.0.x ist ein Besitzer in
[einem anderen Forenthread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/indx-firmware-7-0-0-stuck-on-reset/):
Nach dem Update auf 7.0.0 oder 7.0.1, die er gemeinsam nennt, sah er den Test zur
Rechtwinkligkeit auf einem Bildschirm mit internem Fehler stehen bleiben, sobald der Kopf
die Position von Werkzeug 8 erreicht hatte, und will nach eigener Aussage zu 6.9.2
zurückkehren. Die eigenen Quelldateien des Assistenten sind in 6.9.2, 7.0.0 und 7.0.1
identisch, der Code um sie herum hat sich aber geändert; der Quellcode zeigt also nicht,
woher ein solcher Absturz käme. 8.0.0 baut um, wie der Assistent mit seinen Ergebnissen
umgeht; ob der Absturz dort oder an anderen Maschinen auftritt, ist nicht bekannt. Die
Hinweise zu Riemenspannung und Homing stammen von mehreren Besitzern, aber alle aus
einem Thread, einschließlich der beiden, die schrittweise nachspannten, bis die Docks
bestanden, und die Behebung einer gleichmäßigen Verschiebung durch Nachspannen zu
lockerer Riemen ist der Bericht eines einzelnen Besitzers, ebenso die umgekehrte
Fehlkombination der Riemen im Thread zum Ausrichten des Portals.

Noch nicht geprüft: ob das Flashen der INDX-Firmware als der erste Start zählt, der den
Gen2-Standard setzt, was beide Besitzer erklären würde, die ihren Drucker auf Gen 2
eingestellt vorfanden; ob die Docks 1 und 8 leer waren, als der Besitzer den Assistenten
ausführte; ob die Schiefstellung, die der Assistent an der Maschine mit der verdrehten
Reihe meldet, im Portal oder in der Dock-Reihe selbst liegt; warum die Knöpfe der Docks
den Kopf an der Maschine zu früh aufhielten, deren Assistent erst ohne die Docks 1 und 2
bestand; ob der sanftere Schub in 8.0.0 die Dock-Messwerte so weit verschiebt, dass sich
ändert, welche Docks bestehen; ob die Spaltprüfung des Assistenten in 8.0.0 in der
Praxis ein schiefes Portal von einer Dock-Reihe unterscheidet, die aus der Linie liegt;
und ob eine Core One das Werk mit einer Dock-Reihe verlassen hat, die so weit aus der
Linie liegt, dass kein Rechtwinkligstellen sie ins Fenster bringt.

## Verwandte Seiten

- [Werkzeug-Offset-Kalibrierung schlägt fehl](offset-sensor-board-failure.md) — es lohnt
  sich, dort zuerst dieselbe Riemeneinstellung auszuschließen
- [Phantom-Werkzeuge und Park-Fehler](tool-detection-ringdown-decay.md) — wenn die
  Dock-Kalibrierung gelingt, das Aufnehmen oder Parken aber weiterhin scheitert
- [Kompatibilität der Druckplatten](../reference/build-plate-compatibility.md) —
  Werkzeuge, die aus ihren Docks gestoßen werden, während die Kalibrierung besteht
- [Input-Shaper-Kalibrierung bricht mit „Measurement failed“ ab](input-shaper-measurement-failed.md)
  — eine weitere Kalibrierung, bei der die Riemeneinstellung die erste Prüfung ist
- [Wen Sie kontaktieren](support-and-warranty-path.md)
