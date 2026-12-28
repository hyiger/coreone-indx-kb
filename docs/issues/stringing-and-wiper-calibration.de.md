---
title:        In den Druck geschleppte Blobs — Düsenwischer und Spülvorgang
confidence:   reported
updated:      2026-12-28
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       unknown
nozzle:       0.4mm reported
firmware:     6.9.0, re-checked against 6.9.1, 6.9.2, 7.0.0, 7.0.1 and 8.0.0 (notes and source); 8.0.2, 8.0.3, 9.0.0, 9.1.0 and 9.2.0 from their notes only; earlier behavior noted throughout
sources:
  - https://help.prusa3d.com/downloads/core-one-indx
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-cleaning-calibration-issues/
  - https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-wiper-vs-indx-offset-sensor/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/a-summary-of-common-indx-problems/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1-beta
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5391
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5496
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5505
  - https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nozzle-cleaning-strange-results/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_nozzle_cleaner_calibration/indx_nozzle_cleaner_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_nozzle_cleaner_calibration/screen_nozzle_cleaner_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/tool_offset_calibration/tool_offset_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/nozzle_cleaner/nozzle_cleaner.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/mapi/calibration_preamble.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5500
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5412
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5477
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.10.1
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/cleaning-nozzle-2/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-review/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5567
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5568
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5563
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5674
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5617
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/maybe-im-becoming-a-convert/
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/nozzle_cleaner/nozzle_cleaner.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/gcode/gcode_loader.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/indx_nozzle_cleaner_calibration/screen_nozzle_cleaner_calibration.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/gui/MItem_hardware.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/wastebin_watcher/wastebin_watcher.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.2/src/feature/wastebin_watcher/wastebin_watcher.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/fcccaa10c62d0e399210bc7aabb14c868e3c5a33
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/596d5330f3a5afde6b6eaefa6f60e9cb12882074
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5410
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5576
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/core-one-indx-blobs-at-color-change-layers-nozzle-wiper-dropping-filament-onto-print/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/
superseded_by:
source_sha:   a0d0a829058c9d7c09c22d7f9e5e9896fc6b4572b45cc8316f32ab8711f4ec1b
---
# In den Druck geschleppte Blobs — Düsenwischer und Spülvorgang

!!! tip "Vor allem anderen auf 6.9.0 oder neuer aktualisieren"
    Firmware 6.9.0 hat die **automatische Kalibrierung des Düsenreinigers** eingeführt —
    das ist in Prusas eigenen Release Notes bestätigt und nicht nur aus Anwenderberichten
    abgeleitet. Dieselbe Version hat den Spülpunkt in Y verschoben und lässt die Düse im
    Reiniger wieder aufheizen, wenn ein Druck fortgesetzt wird. Anwender beschreiben
    zusätzlich einen überarbeiteten Wischpfad und geänderte Spülmengen. Im
    Firmware-Quellcode bedeutet „automatisch“ die Lage des Reinigers in X und Y, die die
    Wägezelle durch Antasten ermittelt. Die Höhe des Silikons wird weiterhin von Hand mit
    einer Schraube eingestellt — siehe den Warnhinweis unter *Tiefer als man denkt*.

    Drei Anwender berichten unabhängig voneinander von einem dramatischen Unterschied —
    saubere Werkzeugwechsel über Drucke mit gemischten Materialien hinweg, einer braucht
    keinen Brim mehr, um Verunreinigungen in der ersten Schicht aufzufangen, und — am
    aussagekräftigsten — der Anwender, der den ursprünglichen Beschwerde-Thread eröffnet
    hat, berichtet, dass 6.9.0 sowohl das Ausschwitzen als auch die Reinigung weitgehend
    beruhigt hat. Dabei blieb es nicht. Wochen später, noch auf 6.9.0, schlug beim
    selben Anwender ein Druck mit einem anderen Filament fehl, und danach ließ sich die
    Werkzeugkalibrierung nicht mehr bestehen, was für ihn neu war; nachdem er die
    Maschine zurückgesetzt und jedes Werkzeug neu kalibriert hatte, war auch das
    Ausschwitzen wieder da. Anschließend bestanden nach seinem Bericht alle
    Kalibrierungen auf einem 6.9.1-Build, ohne dass klar wurde, auf welchem; Prusas 6.9.1
    lag zu diesem Zeitpunkt nur als Beta vor. Siehe
    [Werkzeug-Offset-Kalibrierung](offset-sensor-board-failure.md).

    Der größte Teil des unten beschriebenen manuellen Vorgehens existiert nur, weil diese
    Kalibrierung früher von Hand erledigt wurde, schlecht und ohne jede Möglichkeit zu
    sehen, was man tut. Wenn Sie etwas Älteres als 6.9.0 einsetzen, aktualisieren Sie und
    testen Sie erneut, bevor Sie Zeit in manuelle Ausrichtung investieren. Die Höhe ist
    die Ausnahme: Sie bleibt in jeder Version bis einschließlich 8.0.0 ein manueller
    Schritt, und deren Assistent verlangt den Schraubenschritt noch mit denselben Worten
    wie der von 6.9.0.

    Die Release Notes der stabilen Version 6.9.1 nennen keine Änderung am Wischer oder am
    Spülvorgang. Die Beta hat für den Reiniger eine Sache geändert: Das Bett fährt während
    der Nozzle-Cleaner-Kalibrierung gegebenenfalls nach unten und lässt Platz für eine
    Hand oder einen Schraubenschlüssel. Die Notes der stabilen Version wiederholen das
    nicht, aber die stabile Version baut auf der Beta auf: Im Firmware-Repository fügt sie
    dem Beta-Tag
    [15 Commits](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1-beta...v6.9.1)
    hinzu, von denen keiner den Düsenreiniger betrifft. Das ergibt sich aus der
    Release-Historie, nicht aus den Notes. 6.9.2, erschienen am 2026-10-07, ändert daran
    nichts: Es ist 6.9.1 plus die Filament-Presets für PVA und BVOH, die die Notes zu
    6.9.1 angekündigt, aber nicht mitgeliefert hatten, und sonst nichts, was einen INDX
    erreicht ([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.1...v6.9.2)).

    Firmware 7.0.0 vom 15. Oktober 2026 (laut
    [Prusas Download-Seite](https://help.prusa3d.com/downloads/core-one-indx)) enthält
    zwei Zeilen zum Reiniger. Die eine verspricht eine
    verbesserte Reinigung durch den Nozzle Wiper, ohne zu sagen, was sich geändert hat;
    die Notes kennzeichnen sie als bereits in
    [6.10.1](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.10.1)
    ausgeliefert, einer Firmware für den XL und XL+, nicht für den INDX. Der Quellcode, den
    Prusa am 3. November veröffentlicht hat, zeigt, dass sie einen INDX überhaupt nicht
    erreicht: Nozzle Wiper ist der Name, den die Firmware dem Wischer-Zubehör von Druckern
    ohne INDX gibt, dessen Code für den INDX nicht gebaut wird, und genau dort steckt die
    Arbeit an 7.0.0. Die eigenen Reinigungssequenzen des INDX sind in den Git-Tags v6.9.2
    und v8.0.0 dieselben. Die andere Zeile verlegt das Laden und Entladen von Filament an
    Positionen, die den kalibrierten Reiniger-Offset berücksichtigen; im Quellcode liegen
    beide Positionen über dem Abfallbehälter, wo die Park- und Spülpunkte diesen Offset
    bereits nutzten. Inzwischen hat ein INDX-Anwender über das Wischen unter 7.0.0
    berichtet, und mit PETG findet er es schlechter als unter 6.9.0, nicht besser (siehe
    *Rückstände nach der Reinigung vor der Kalibrierung* weiter unten). Das ist ein
    Einzelbericht, und der Quellcode enthält keine Änderung am Wischen des INDX in 7.0.0,
    die das erklären würde; dazwischen liegt die kühlere Kalibrierung aus 6.9.1, die er
    verantwortlich macht.

    Firmware 8.0.0 vom 22. Oktober 2026 (laut derselben Seite) enthält zwei Zeilen, die den
    Reiniger berühren, und die ausführlicheren Notes, die Prusa am 3. November auf GitHub
    gestellt hat, fügen eine dritte hinzu. Flexible Filamente werden beim Reinigen der Düse
    jetzt weniger stark verlangsamt; die Notes auf GitHub weiten das auf jede
    Extruderbewegung aus, die die Firmware mit einem als flexibel gekennzeichneten Filament
    ausführt, vom Laden und Spülen bis zu Werkzeugwechseln und Reinigung. Das Bett fährt bei
    Kalibrierungen, für die man mit der Hand in den Drucker greifen muss, weiter nach unten,
    was sich wie eine Fortsetzung der oben beschriebenen Änderung aus der 6.9.1-Beta liest,
    und die Notes auf GitHub nennen sie: Dock Calibration, Nozzle Cleaner Calibration und
    die Prüfung Gantry Squareness. Die dritte Zeile verspricht eine genauere Kalibrierung
    des Düsenreinigers; im Quellcode referenziert der Assistent jetzt präzise, bevor die
    Wägezelle den Reiniger antastet, auf dieselbe Weise, wie der Drucker referenziert, wenn
    er die gespeicherten Offsets später anwendet
    ([Commit](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/fcccaa10c62d0e399210bc7aabb14c868e3c5a33)).
    Keine davon betrifft die Wischerhöhe, die Reinigungstemperatur, die Reihenfolge von
    Spülen, Abkühlen und Wischen oder die Spülmenge, und der Quellcode bestätigt das (siehe
    *Verifizierung*). Die ersten INDX-Anwender, die das Wischen unter 8.0.0 beschreiben,
    sahen Spülmaterial auf dem Druck; einer von ihnen, nach eigener Vermutung auf 8.0.0,
    meint, dass ein anderes Ausrichten der Düse bei der Kalibrierung das meiste davon
    behoben habe. Ihre Berichte
    stehen unter *Tiefer als man denkt* weiter unten.

    Mehrere Anwender haben nach der Reinigung, die zu Beginn eines Drucks läuft, noch
    Material an der Düse gefunden, meist PETG und PCTG, und einer findet es unter 6.9.2 und
    7.0.0 häufiger als unter 6.9.0. Sie führen das teils auf die Reihenfolge dieser
    Reinigung, teils auf ihre Temperatur zurück, und beides hat sich bis 8.0.0 nicht
    geändert. Das ist unter *Rückstände nach der Reinigung vor der Kalibrierung* weiter
    unten dargestellt.

## Zusammenfassung

Auf Firmware vor 6.9.0 war die häufigste Beschwerde über die Druckqualität des INDX,
dass Filament aus dem Spülbereich herausgeschleppt und auf dem Druck abgelegt wird —
Blobs, Pickel und Fäden, die zu Druckbeginn und bei Werkzeugwechseln auftreten. Die
Ursache ist meist nicht das Filament: Es ist die Position der Düse relativ zum
Silikon-Wischblock während des Spülens. Dass sie *im* Spülmaterial sitzt statt frei
davon, ist der Grund, weshalb ein Blob an der Düse haften bleibt und auf das Werkstück
mitfährt.

## Details

### Was tatsächlich passiert

Bei einem Werkzeugwechsel spült der Kopf in den Behälter und zieht sich dann auf dem Weg
zum Werkstück am Silikonblock an der Vorderseite vorbei zurück. Anwender beschreiben
durchgängig denselben Ablauf: Das Spülen findet statt, die Düse schleppt auf dem Rückweg
einen Teil davon mit, sitzt kurz darin und trägt es dann auf das Druckblech. Es zeigt
sich beim ersten Werkzeug eines Drucks und erneut bei den folgenden Wechseln.

Die Abhängigkeit vom Material schließt eine einzelne einfache Ursache aus. PLA-Drucke
kommen oft sauber durch, PETG und ABS nicht. Ausschwitzen erklärt den PETG-Fall
plausibel, aber ein Anwender wies ausdrücklich darauf hin, dass auch ABS Blobs bildet,
was Ausschwitzen allein nicht erklärt — die Haftung des Spülmaterials an der Düsenwand
ist ebenso wichtig wie die Menge, die ausschwitzt.

### Die Pellets lesen — die beste Diagnose auf dieser Seite

Die Form des verworfenen Spülmaterials zeigt Ihnen, wo Sie stehen, ganz ohne Messung:

- **Kompakte Pellets in Reiskorngröße** — das klassische „gute“ Ergebnis.
- **Lange Würmer, Kaulquappen oder aneinanderhängende Stränge** — das Spülmaterial zieht
  sich in die Länge, statt sauber abzureißen.

Eine kleine Änderung der Y-Position kippt zwischen diesen beiden Ergebnissen. Diese
Empfindlichkeit ist das Nützlichste, was man vor dem Justieren wissen kann, denn sie
bedeutet, dass Sie ein schmales Fenster suchen und kein breites.

TODO(verify): die Größenordnung der Y-Anpassung, die ein Anwender als Unterschied
zwischen Reiskörnern und Würmern angegeben hat. Sie liegt bei einem kleinen Bruchteil
eines Millimeters und ist maschinenspezifisch, wird hier also zurückgehalten statt als
Zielwert veröffentlicht.

!!! note "Welche Pelletform tatsächlich besser ist, ist umstritten"
    Die Community-Wissensdatenbank hat den Wechsel von kompakten Pellets zu
    fadenförmigen Enden aus der 6.6.2-Zeit als Rückschritt festgehalten. Ein Anwender im
    Forum-Thread argumentierte später gegenteilig — Würmer könnten Absicht gewesen sein,
    weil ein Wurm die Düse davon abhält, sich in die Oberseite eines Blobs zu setzen,
    sich leichter löst und weniger Schaden anrichtet, wenn er doch auf den Druck gelangt.
    Beide Lesarten stehen in den Quellen. Ein späterer Bericht liefert einen weiteren
    Datenpunkt, ohne die Frage zu entscheiden: Bei demselben Anwender, der im Warnkasten
    weiter unten zitiert wird, kam das Spülmaterial als aneinandergereihte Würmer heraus,
    und einige davon landeten auf dem Bett. Behandeln Sie
    die Pelletform als *empfindlichen Hinweis darauf, dass sich Ihre Ausrichtung verändert
    hat*, was sie mit Sicherheit ist, und nicht als Zielgröße, auf die hin optimiert wird.

### Die eigentliche Schwierigkeit ist, dass man es nicht sehen kann

Anwender sind sich einig, dass die Schwierigkeit in der Sicht liegt, nicht in der
Beurteilung. Der Wischer sitzt an einer Stelle, die man während des Spülens nicht
einsehen kann, und Anwender haben zu Zahnarztspiegeln gegriffen. Zwei Techniken sind im
Umlauf:

- **Von hinten beleuchten.** Stellen Sie eine Lichtquelle hinter den Behälter und
  justieren Sie, bis das Licht gerade eben hinter der Düse verschwindet. Das ergibt eine
  wiederholbare visuelle Referenz dort, wo direkte Beobachtung keine liefert.
- **Während eines Drucks justieren.** Ab 6.6.3 gibt es im Tune-Menü des Druckers den
  Eintrag *Nozzle Cleaner Y Offset*, der bei laufendem Druck erreichbar ist, sodass Sie
  die Position ändern und die Wirkung sofort am nächsten Pellet sehen können. Frühere
  Firmware bot die X- und Y-Reinigungsoffsets auf dieselbe Weise an. Beachten Sie, dass
  diese nur während eines Drucks erreichbar sind, was Absicht ist — man braucht einen
  laufenden Druck, um überhaupt etwas beurteilen zu können.

TODO(verify): Richtung und Größenordnung eines brauchbaren Nozzle Cleaner Y Offset.
Dieser Wert ist tatsächlich maschinenspezifisch — die Community-Wissensdatenbank hält
fest, dass Anwender mit Offsets in **entgegengesetzten Richtungen** Erfolg melden, es
gibt also keinen korrekten Wert zu veröffentlichen. Ermitteln Sie Ihren eigenen anhand
der Pelletform.

### Tiefer als man denkt

Die nützlichste Erkenntnis aus der Zeit vor 6.9.0, und die mit der klarsten Bestätigung
aus erster Hand, betrifft Z und nicht Y. Die Arbeitsposition liegt **tief** — die Düse
steckt tatsächlich im Silikon, statt es nur leicht zu streifen.

Ein Anwender schloss, dass ein Vergraben der Düse im Silikon diese abdichtet und die
Bildung eines abschließenden Blobs verhindert, testete es und meldete zurück, dass das
seine ABS-Blobbildung **vollständig behoben** hat — beim ersten Werkzeug ebenso wie bei
jedem späteren Wechsel. Die Community-Wissensdatenbank hält unabhängig davon einen
systematischen Höhentest fest, der zum selben Ergebnis kommt: Die Arbeitsposition liegt
tiefer als die Faustregel vom leichten Kontakt, die viele annehmen.

Wenn Sie von Hand kalibrieren, irren Sie lieber zu tief als zu flach.

TODO(verify): der nominale Spaltwert, dem diese Erkenntnis widerspricht, sowie jede
gemessene Tiefe. Beides wird hier nicht veröffentlicht — die handlungsrelevante Form ist
eine Richtungsangabe („tiefer als nur berührend“), die keine Zahl benötigt.

!!! warning "Eine offene Frage zur automatischen Kalibrierung"
    Vor dem Erscheinen von 6.9.0 äußerte ein Anwender die Sorge, dass eine automatische
    Routine, die auf *gerade eben berührend* kalibriert, genau die Blobbildung
    wiederherstellen könnte, die das Vergraben der Düse behoben hatte. Frühe Berichte zu
    6.9.0 sind gut und zeigen das nicht, aber niemand hat bestätigt, auf welche Tiefe die
    automatische Routine tatsächlich abzielt. Wenn Sie aktualisieren und die Blobbildung
    zurückkehrt, nachdem sie zuvor durch mehr Tiefe behoben war, ist das der erste
    Verdacht.

    Der Firmware-Quellcode grenzt die Frage ein. Der automatische Teil des Assistenten
    Nozzle Cleaner Calibration misst, wo der Reiniger in X und Y sitzt; die Tiefe stellt
    er nicht ein. Die Höhe ist ein einmaliger manueller Schritt im selben Assistenten,
    der Sie auffordert, die Düse in die Mitte der V-Nut im Silikon zu setzen, und dann
    anzeigt: „Turn the adjustment screw counterclockwise until it touches the silicone.“
    Die eigenen Schritte des Assistenten sind von 6.9.0 bis 8.0.0 dieselben, geändert hat
    sich nur, wie er vor dem Messen referenziert und wie weit er das Bett absenkt; in allen
    diesen Versionen ist die Tiefe also das, was dieser Schraubenschritt hinterlässt, und das Kriterium, das der Assistent nennt,
    ist Berührung, nicht Vergraben. Das ist eine Lesart des Codes; niemand hat berichtet,
    das Ergebnis auf der Hardware mit der tieferen Einstellung verglichen zu haben, die
    Frage bleibt also offen.

    Das ist wichtig, weil man die Notes zu 6.9.0 so lesen kann, als richte sich der
    Reiniger jetzt vollständig selbst ein. Ein Anwender, der 6.9.0 erwähnte und dessen
    Spülmaterial nicht als Reiskörner herauskam und den Behälter schnell füllte, nahm
    genau das an und sagte, die Kalibrierung frage nicht mehr nach dem Wischer; eine
    Antwort riet, das Wischerpad mit seiner Schraube anzuheben
    ([Thread](https://forum.prusa3d.com/forum/prusa-indx-how-do-i-print-this-printing-help/nozzle-cleaning-strange-results/)).
    Die Antwort war unsicher, in welche Richtung zu drehen ist, und die vermutete Richtung
    passt nicht erkennbar zu der des Assistenten; richten Sie sich nach dem Assistenten und
    beobachten Sie, wie sich der Block bewegt. Der Anwender hat sich nicht wieder
    gemeldet, und ob jeder Einrichtungsweg den Assistenten durchläuft, ist nicht geklärt.

    Ein späterer Anwender, Firmware nicht angegeben, berichtet von Problemen durch zu wenig
    Kontakt. Beim Vorspülen blieb Material an der Rückseite seiner Düse hängen und fiel
    während des Drucks auf das Bett; nachdem er die Höhe des Wischers so eingestellt hatte,
    dass er die Düse sicher berührte, verlief zumindest das Vorspülen sauber, und jede neue
    Kalibrierung des Wischers brachte ihm ein anderes Spülergebnis. Sein Wischer hatte
    die Düse zuvor nicht zuverlässig berührt, was nicht dasselbe ist wie ein auf gerade
    eben berührend eingestellter Wischer; das ist also ein einzelner Bericht dafür, dass
    mehr Kontakt hilft. Er sagt nichts darüber aus, ob die automatische Routine zu kurz
    greift.

    Ein weiterer Anwender schreibt Mitte Oktober, mit nicht genannter Firmware, aber noch
    vor seinem Wechsel auf 7.0.0, dass seine anfänglichen Fäden und Blobs deutlich
    nachließen, nachdem er die Höhe so eingestellt hatte, dass die Düse kräftig in das Pad
    drückt
    ([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-review/)).
    Von ihm stammt auch die frühere Antwort oben, die zum Anheben des Pads riet; dafür
    kommt damit keine unabhängige zweite Stimme hinzu. Eine Woche später schrieb derselbe
    Anwender, er habe das Pad deutlich nach oben neu eingestellt, so hoch es ging, sodass
    das Silikon die Düse rundum umschließt, und danach sei ein sechsfarbiger PLA-Druck aus
    ungetrocknetem Filament mehrerer Marken, mit dem generischen Profil, nahezu ohne Fäden
    herausgekommen
    ([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/maybe-im-becoming-a-convert/)).
    Er ist nicht sicher, dass es allein am Pad lag, sagt, die Einstellung werde nach
    Augenmaß ohne ablesbare Skala vorgenommen, und fragt, warum die Wägezelle sie nicht
    übernimmt. Jener Thread nennt keine Firmware; im früheren Thread hatte er am
    16. Oktober geschrieben, er habe gerade 7.0.0 installiert. `provisional` — ein
    Anwender in zwei Threads, nur eine Richtungsangabe, und wie der vorige zeigt dies
    nicht, ob die automatische Routine zu kurz greift.

    Inzwischen weisen andere Anwender in einem separaten Thread in dieselbe Richtung. Ende
    Oktober fand ein INDX-Anwender unter 8.0.0, mit neuem PLA, auf jeder Schicht mit
    Werkzeugwechsel Blobs auf der Außenfläche und sah, wie der Reiniger hin und wieder einen
    Blob aufnahm und auf oder neben dem Teil ablegte, obwohl er die Wischerkalibrierung
    bereits durchgeführt hatte
    ([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/core-one-indx-blobs-at-color-change-layers-nozzle-wiper-dropping-filament-onto-print/)).
    Von den Anwendern, die antworteten, fragte einer nur, wie man Spüllinien hinzufügt; die
    übrigen drei zeigen auf Höhe oder Andruck des Reinigers: den Reiniger etwas anheben,
    weil seine Position nach der Erfahrung des einen sehr empfindlich ist; dafür sorgen,
    dass der Wischer fest genug gegen die Düse drückt, um sie sauber zu wischen; und den
    Reiniger anheben, was dem dritten zusammen mit einer Änderung der Kühlung im Slicer
    zuverlässige Drucke beschert. Der Fragesteller hat sich nicht wieder gemeldet. Der Rat,
    dem Wischer mehr Kontakt mit der Düse zu geben, ist damit `reported`, von mehreren
    Anwendern über mehrere Threads hinweg, aber als Rat:
    Nichts davon ist ein Vorher-nachher-Test, und nichts davon vergleicht das
    Berührungskriterium des Assistenten an einer Maschine mit einer tieferen Einstellung.

    Ein neuer Anwender, der im November im Haupt-Thread schrieb und nach eigener Vermutung
    8.0.0 installiert hat, bemerkte vorn am Abfallbehälter Kerben für X und Y und richtete
    die Düse für die Kalibrierung an der für X aus statt an der Stelle, die seine Fotos als
    die von Prusa bezeichnen
    ([Thread](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-cleaning-calibration-issues/)).
    Fast alle seine Reinigungsprobleme, auch auf den Druck verschlepptes Spülmaterial, seien
    damit verschwunden, schreibt er und schließt die Aussage mit einem Fragezeichen; seine
    Fotos zeigen, wie sich das Spülmaterial verändert. Welchen Schritt des Assistenten er
    meint, sagt er nicht. `provisional` — ein Einzelbericht.

!!! note "Ab 9.1.0 braucht die Kalibrierung des Düsenreinigers ein Werkzeug mit 0.4-mm-Düse"
    Prusas [Notes zu 9.0.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.0.0),
    deren Änderungen die Core One INDX mit
    [9.1.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.1.0)
    erreichen, sagen, dass die Kalibrierung des Düsenreinigers jetzt immer ein Werkzeug
    verwendet, dessen Düse auf 0.4 mm eingestellt ist: das aktuelle Werkzeug, wenn es
    passt, sonst das erste aktivierte, das passt. Ist bei keinem Werkzeug eine
    0.4-mm-Düse eingestellt, startet die Kalibrierung nicht und meldet das. Ein
    Besitzer, dessen acht Werkzeuge alle 0.25-mm-Düsen tragen, hat das als Fehler
    gemeldet ([#5674](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5674)):
    Vor 9.1.0 konnte er mit dem Werkzeug kalibrieren, das gerade im ersten Platz saß,
    und er kalibriert oft neu, jedes Mal, wenn er den Behälter leert. Die Notes
    stellen es als beabsichtigte Änderung dar. Am 18. Dezember bestätigte ein
    Prusa-Entwickler im Issue, dass das Absicht ist: Der Reiniger ist auf die
    0.4-mm-Düse geformt, diese Größe ist daher die eine Referenz, und die damit
    eingestellte Höhe passt für die anderen Durchmesser, während andere Größen anders in
    der V-Nut sitzen und sie verfälschen können. Jedes Werkzeug mit eingestellter
    0.4-mm-Düse genügt, nicht nur das erste. Er sagte auch, ein erneutes Kalibrieren
    nach jedem Leeren des Behälters sollte nicht nötig sein; ein weiterer Kommentator
    antwortet, ohne das bekomme er Fäden und Blobs, mit 0.25-mm-Düsen deutlicher. Die
    Anforderung und ihr Grund sind Herstellerangaben; die Beschwerden sind einzelne
    Berichte, `provisional`.

    Dieselben beiden Notes ändern, für wie voll der Drucker den Reiniger hält. Er
    zählt Spülvorgänge jetzt überall mit, wo sie stattfinden, gewichtet einen
    Spülvorgang stärker als einen Werkzeugwechsel, skaliert den Abfall eines
    Werkzeugwechsels mit dem Düsendurchmesser und zeigt den Füllstand in Prozent.
    Prusa weist darauf hin, dass die Erinnerung zum Leeren des Reinigers deshalb
    früher kommen kann als bisher. Das ist Buchführung, keine Änderung an den
    Reinigungsbewegungen: Keine der beiden Notes nennt eine Änderung am Wischen selbst
    oder an seiner Temperatur.

### Behelfslösungen ohne Kalibrierung

- **Drucken Sie einen Skirt oder Brim.** Mehrere Anwender berichten, dass das die
  anfänglichen Verunreinigungen auffängt, bevor sie das Werkstück erreichen. Es ist die
  billigste Abhilfe, und beim Anwender, der den Haupt-Thread eröffnet hat, hat sie
  funktioniert. Einer merkt an, dass sich Brims mühsam vom Druckblech lösen lassen.
- **Verwenden Sie einen Reinigungsturm statt des Spülbehälters.** Der G-Code für den
  Werkzeugwechsel verzweigt danach, ob ein Reinigungsturm verwendet wird, sodass ein
  Reinigungsturm die Sequenz der Spülstation vollständig umgeht. Ein Anwender druckte
  einen durch Blobs verdorbenen ABS-Auftrag mit einem minimalen Reinigungsturm erneut
  und berichtete, er sei sehr sauber geworden, bei geringfügig längerer Druckzeit.

    Der Kompromiss hängt vom Material ab und lohnt es, richtig getroffen zu werden: Ein
    Reinigungsturm eignet sich für mehrere Farben **desselben** Materials, wo es nur
    darum geht, den Fluss zu stabilisieren. Bei **unterschiedlichen** Materialien, die
    nicht miteinander verbinden, hat der Spülbehälter den klaren Vorteil, denn ein Turm
    aus Materialien, die nicht aneinander haften, fällt auseinander.

    TODO(verify): das reduzierte Spülvolumen, das für den minimalen Reinigungsturm
    verwendet wurde, und der Standardwert, von dem aus es reduziert wurde. Das sind
    Slicer-Einstellungen und werden zurückgehalten.

- **Ergänzen Sie periodische Wischvorgänge** bei Drucken mit nur einer Düse und bei
  klebrigen Filamenten.

!!! note "9.2.0 ändert, wann die Düse gereinigt wird, und zwei Bewegungen am Reiniger"
    Prusas [Notes zu 9.2.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v9.2.0),
    zum stabilen Release vom 17. Dezember 2026, führen drei Änderungen für den INDX auf.
    Beim Druckstart läuft die gründliche Reinigung vor der
    Werkzeug-Offset-Kalibrierung jetzt, solange die Düse noch heiß ist, gefolgt von
    einem kurzen Wischen nach dem Abkühlen; vorher wurde erst nach dem Abkühlen
    gereinigt, was manches Material an der Spitze ließ. Wird ein Druck direkt nach
    einem Spülvorgang abgebrochen, fährt der Kopf beim Homing nicht mehr mit
    aufgenommenem Werkzeug durch den Reiniger
    ([#5656](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5656)). Und das Bett
    senkt sich jetzt frei von der Düse, bevor der Kopf in den Reiniger hinein- oder aus
    ihm herausfährt, wo die Düse die Platte zerkratzen konnte, etwa nach dem Mesh Bed
    Leveling oder bei Werkzeugwechseln in der ersten Schicht
    ([#5666](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5666)). Prusa hat
    beide Issues geschlossen. Das stammt aus den Notes; der Quellcode wurde nicht
    gelesen, und kein Besitzerbericht zur neuen Reinigung wird hier angeführt,
    `provisional`. Die Schilderungen unten beschreiben Firmware vor 9.2.0.

### Rückstände nach der Reinigung vor der Kalibrierung

Die Werkzeug-Offset-Kalibrierung läuft zu Beginn eines Drucks, und bevor sie ein
Werkzeug vermisst, reinigt sie dessen Düse. Laut Firmware-Quellcode spült diese
Reinigung heiß, kühlt mit eingeschaltetem Bauteillüfter ab und wischt die Düse dann
vollständig, in dieser Reihenfolge von 6.9.0 bis 8.0.0 (siehe *Verifizierung*). Was dieses Wischen übersteht, sitzt noch an der
Düse, wenn sie vermessen wird.

Auf einem 6.9.1-Build fand ein Anwender PLA, das zu langen Fäden ausgezogen an der Düse
hing, woraufhin das Antasten der Düsen scheiterte; mit 6.9.0 lief es anscheinend
besser, er vermutete aber seine eigene Wischereinstellung oder einen Fehler der
Wägezelle. Ein zweiter Anwender, auf der Beta, fand nach dem Wischen noch PETG an der
Düse, genug, um die Bettnivellierung scheitern zu lassen, rechnet der Beta aber an, die
meisten seiner PETG-Kalibrierprobleme behoben zu haben. Beides sind Einzelberichte.

Ein Bericht an den Hersteller zur Beta, ebenfalls mit PETG, macht die Reihenfolge dieser
Reinigung verantwortlich
([#5505](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5505)): Die Düse wird
nach dem Spülen und vor dem eigentlichen Wischen abgekühlt, sodass das Spülmaterial
Zeit hat, fest zu werden, und nicht vollständig entfernt wird; die Kalibrierung
scheitert dann an den Resten. Der Melder wünscht sich, dass das Wischen vor dem
Abkühlen kommt. Laut Quellcode läuft die Firmware tatsächlich in dieser Reihenfolge ab,
und die Reihenfolge ist in 6.9.0 und im Stand des Git-Tags v8.0.0 dieselbe. Geändert hat die Beta, wie weit die Düse vor
diesem Wischen abkühlt: Ihre Notes senken die Temperatur der
Werkzeug-Offset-Kalibrierung, und der Quellcode wendet das auf genau dieses Abkühlen
an; die stabile 6.9.1 behält das bei.

Ob das mehr Reste hinterlässt oder dieselben Reste stärker ins Gewicht fallen lässt,
ist nicht geklärt. Ein INDX-Anwender sagt inzwischen, dass beides zutrifft; es ist ein
einzelner Bericht, im Oktober zu 6.9.2 und 7.0.0 eingereicht
([#5567](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5567)). Mit PETG und
dem Standard-Start-G-Code fand er unter 6.9.0 hin und wieder PETG an der Düse, bevor
sie angetastet wurde, unter 6.9.2 und 7.0.0 dagegen oft, und unter 7.0.0 fotografierte
er direkt nach der Reinigungsroutine einen großen Klumpen erstarrtes PETG an Spitze und
Seite der Düse. Die Rückkehr zu 6.9.0 verringerte das Problem deutlich, ohne es zu
beseitigen. Seine Erklärung: Bei der niedrigeren Kalibriertemperatur ist übrig
gebliebenes PETG vollständig fest, verfälscht die Messung deshalb stärker, und der
Z-Offset fällt zu hoch aus. Das ist der Vergleich eines einzelnen Anwenders an einer
Maschine, kein kontrollierter Test, und die Erklärung stammt von ihm.

Ein anderer Anwender wendet sich in einem separaten Issue
([#5500](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5500)) gegen dieselbe
Reihenfolge wie #5505: Die Düse solle nicht in ihrem Spülmaterial sitzen, während sie
abkühlt, sondern schon beim Abkühlen gereinigt werden, weil das Material bis zum Wischen
an der Spitze fest geworden ist. Die Beschwerde über die Reihenfolge stützt sich damit
auf zwei Berichte in zwei Issues. Ob der Melder von #5505 unabhängig vom PETG-Bericht
oben ist, wurde nicht geprüft, und ob ein Wischen vor dem Abkühlen hilft, ist nicht
getestet. #5505 wurde am 8. Dezember 2026 wegen Inaktivität automatisch geschlossen,
ohne Antwort von Prusa, was nichts über eine Korrektur sagt. Der Melder von #5500
schrieb Ende November, sein Fehler trete unter 8.0.3 weiterhin auf, aber sehr viel
seltener; die Notes zu 8.0.3 nennen keine Änderung an der Reinigung.

Andere gehen die Sache von der Temperaturseite an. Im Oktober stellte ein Anwender im
Forum fest, dass die automatische Reinigung weit unterhalb der Drucktemperatur läuft,
nach seiner Einschätzung zu kühl, um PETG weich genug zum Abwischen zu machen, und regte
an, sie stattdessen bei der Temperatur des geladenen Materials laufen zu lassen
([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/cleaning-nozzle-2/)).
Derselbe Anwender reichte diesen Vorschlag anschließend als Verbesserungswunsch beim
Hersteller ein
([#5568](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5568)); Thread und
Anfrage sind also eine Stimme, nicht zwei. Weder Thread noch Anfrage sagen, welche
Firmware der Anwender verwendet. In der Anfrage beschreibt er, was er den Drucker tun
sieht: auf Drucktemperatur heizen, spülen, wegfahren, abkühlen und dann die Düse in
mehreren Richtungen durch die Bürste führen, was zur Lesart des Quellcodes passt. Bei
klebrigen Materialien wie PETG und PCTG, so schreibt er, bleiben Stücke an der Spitze
hängen und lösen sich als Klumpen auf den Druck, sobald die Düse wieder auf
Drucktemperatur ist. Er wünscht sich eine Reinigungstemperatur, die sich nach dem
geladenen Material richtet, oder ersatzweise eine Einstellung im Menü, und ergänzt im
Thread, dass PETG nicht immer abging, selbst bei der wärmeren Temperatur, mit der
frühere Firmware reinigte. Der Melder von #5567 nennt unabhängig davon ein heißeres
Reinigen als eine mögliche Abhilfe, neben einer Reinigung der Düse vor der Kalibrierung
und einer Kalibriertemperatur, die sich nach dem Filament richtet. Ein Kommentator
von #5568 widerspricht: Das Material solle weich sein, nicht flüssig, und die
niedrigere Temperatur liege näher an dem, was er selbst wählen würde.

Drei spätere Kommentatoren von #5568 stellen sich hinter die Anfrage. Einer, ein
INDX-Anwender, der eigene verwandte Anfragen eingereicht hat, findet PETG bei der
Reinigungstemperatur nahezu fest und würde sie nur so weit unter der Drucktemperatur
halten, dass nichts ausschwitzt. Ein anderer, dessen Drucke mit PETG beginnen, findet die
Düse vor jedem Druck schlecht gereinigt, nach der Filamentwechsel-Routine des Druckers
aber sauber, die nach seiner Schilderung heißer läuft; das vergleicht zwei verschiedene
Routinen, nicht eine Reinigung bei zwei Temperaturen. Ein dritter findet, dass PLA sich
gut reinigen lässt, PCTG aber nicht: Wird nicht vor Beginn jedes Drucks ein Klumpen von
Hand von der Düse entfernt, scheitert die Prüfung des Z-Offsets, auch bei einer frischen
Düse. Die letzten beiden nennen weder Maschine noch Firmware, auch wenn die Anfrage den
INDX betrifft.

Die Rückstände selbst sind damit `reported`, und inzwischen von mehreren Anwendern: Die
Melder von #5567 und #5568 und zwei dieser Kommentatoren stellen fest, dass die kühle
Reinigung klebriges PETG oder PCTG zurücklässt, und die beiden Beschwerden über die
Reihenfolge beschreiben dasselbe. Die Ursachen, die sie anführen, sind nicht geklärt.
Dass ein heißeres Reinigen das behebt, ist an der Reinigung selbst nicht getestet; der
Vergleich eines Anwenders mit der Filamentwechsel-Routine weist in diese Richtung, und ein
Kommentator hält dagegen. In der Firmware hat sich nichts bewegt: Im Stand des Git-Tags
v8.0.0 kühlt die Reinigung weiterhin auf dieselbe gedeckelte Temperatur ab, in derselben
Reihenfolge, wie im Stand von v6.9.2.

Ein Forum-Thread, dessen Titel einer beim Reinigen zu kalten Düse die Schuld gibt,
handelt von einer anderen Reinigung und wiegt für #5568 weniger, als sein Titel vermuten
lässt. Ein INDX-Anwender auf 8.0.0 stellte fest, dass sich TPU am Extruder verhedderte,
sobald der Druck nach der ersten Schicht wieder zu diesem Werkzeug wechselte, und beim
Spülen fast nichts herauskam
([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/solved-tpu-tangling-at-the-extruder-after-indx-tool-changes-the-nozzle-was-too-cold-during-cleaning/)).
Er führte es auf den Werkzeugwechsel-Block des Profils zurück, nicht auf die Firmware:
Vor dem Schritt im Reiniger senkt dieser Block die Düse auf eine niedrigere
Auswurftemperatur ab (siehe *Werkzeugwechsel* auf der Seite
[kommentiertes Profil](../gcode/indx-profile-gcode.md)), und der Schub, der das Filament im
neuen Werkzeug arretiert, läuft bei dieser Temperatur, sodass das weiche TPU gegen
Kunststoff ausknickte, der noch nicht geschmolzen war. Diese Temperatur nur für flexible
Filamente anzuheben und eine Pause einzulegen, sobald die Düse wieder Drucktemperatur hat,
damit das Filament durchwärmt, bevor es wieder hineingeschoben wird, habe das behoben,
berichtet er, wobei er gleichzeitig mehrere andere Einstellungen nur für flexible
Filamente änderte und sie nicht einzeln ausprobierte. Das stützt #5568 nicht: Jene Anfrage
betrifft die Reinigung innerhalb der Werkzeug-Offset-Kalibrierung, die die Firmware
steuert, während diese hier im Profil sitzt, wo ein Anwender sie bearbeiten kann, und der
Fehler ist ausknickendes Filament, nicht Rückstand an der Spitze. Gemeinsam ist beiden
eine Reinigung deutlich unterhalb der Drucktemperatur. `provisional` — ein Anwender,
mehrere Änderungen auf einmal.

TODO(verify): die Kalibrier- und Reinigungstemperaturen vor und nach 6.9.1, die
höheren Reinigungstemperaturen, die in #5567, #5568 und dem Forum-Thread vorgeschlagen
werden, sowie die angehobene Auswurftemperatur und die Dauer der Pause, die der
TPU-Anwender verwendete. Keine davon wird hier veröffentlicht.

Der Melder von #5567 weist außerdem darauf hin, dass Prusas Start-G-Code die
Werkzeug-Offset-Kalibrierung vor der eigenen Düsenreinigung des Drucks ausführt, und
schlägt vor, zuerst zu reinigen. Der Start-G-Code, den diese Website wiedergibt, hat
diese Reihenfolge: `G427` steht vor dem Bett-Leveling und vor den `G12`-Zeilen der
Reinigungsstation, die das erste Werkzeug vorspülen (siehe
[kommentiertes Profil](../gcode/indx-profile-gcode.md)). Die eigene Reinigung je
Werkzeug, oben beschrieben, läuft weiterhin innerhalb von `G427`; gewünscht ist eine
zusätzliche Reinigung davor.

Eine ältere Anfrage geht es vom anderen Ende des Drucks her an
([#5410](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5410)): Ein
INDX-Anwender bittet darum, nach Abschluss eines Drucks jedes Werkzeug aufzuheizen und
abzuwischen, weil PETG-Düsen mit Rückständen ringsum geparkt werden. Ein zweiter Anwender
unterstützte das im August, und Ende Oktober schlug der INDX-Kommentator von #5568 oben
vor, das zu erledigen, während das Bett am Ende abgesenkt wird. Derselbe Kommentator hat
auch um eine Möglichkeit gebeten, eine Düse während eines Drucks von Hand zu reinigen
([#5576](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5576)): Eine Pause lässt
die Werkzeuge angedockt, kalt und unerreichbar, deshalb soll sie anbieten, ein Werkzeug
aufzunehmen, aufzuheizen und zu warten. Beide Anfragen sind offen, unbeantwortet und
nicht erprobt.

Der Melder von #5500 fügt hinzu, dass 6.9.0 und 6.9.1 beide mehr spülen als nötig,
sodass nach dem Wischen oft noch Material an der Düse hängt, und dass die Firmware das
im Slicer eingestellte Spülvolumen nicht verwendet. Zwei spätere Kommentatoren dort
melden dasselbe Problem, einer auf einem Gen 2 mit vier Werkzeugen, einer, bei dem ASA
noch stärker haftet, ohne zu sagen, welche der Beschwerden sie meinen. Anwender in einem
Forum-Thread von Ende Oktober, die das Issue nicht erwähnen, beschreiben weitgehend
dasselbe. Einer findet, dass das erste Spülen eines Werkzeugs im Druck groß ausfällt und
teilweise an der Düse bleibt, weil der Wischer es nicht entfernen kann, und dann auf der
ersten Schicht landet; deshalb druckt er mit jedem Werkzeug zuerst eine kurze Linie, die es
auffängt. Ein anderer stimmt zu, dass das erste Spülen Material rund um die Düse verteilt,
wo es sich nicht zuverlässig reinigen lässt, und fragt sich, warum es so groß ist
([Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/core-one-indx-blobs-at-color-change-layers-nozzle-wiper-dropping-filament-onto-print/)).
Keiner sagt, ob er das Spülen innerhalb der Kalibrierung meint oder das beim ersten
Wechsel eines Werkzeugs. Der Quellcode klärt einen Teil davon für die Kalibrierung: Dort
ist das Spülen die eigene Sequenz der Firmware, in den Git-Tags v6.9.2 und v8.0.0
dieselbe, mit einer eingebauten Menge, in die keine Slicer-Einstellung einfließt (die
Firmware lässt die Sequenz allerdings durch eine Makrodatei auf dem USB-Laufwerk ersetzen;
siehe *Verifizierung*), während das Spülen bei einem Werkzeugwechsel im Werkzeugwechsel-G-Code
des Profils berechnet wird. Ob eine der beiden Mengen größer ist als nötig, kann der
Quellcode nicht beurteilen. Die Beschwerde, dass ein frühes Spülen Material an der Düse
zurücklässt, ist damit `reported`, von Anwendern in zwei separaten Quellen; dass das
Spülen zu groß ist, ist ihre Einschätzung. Zu Fehlern beim Antasten allgemein siehe
[Ausschwitzen beim Antasten und Kalibrieren](oozing-during-probing-and-calibration.md).

### Bevor Sie den Wischer verantwortlich machen

- **Schließen Sie zuerst Ausschwitzen und Fehler beim Antasten aus.** Wenn sich Material
  beim Antasten statt bei Werkzeugwechseln ansammelt, siehe
  [Ausschwitzen beim Antasten und Kalibrieren](oozing-during-probing-and-calibration.md).
- **Prüfen Sie, ob der Silikonblock fest montiert ist.** Wenn er sich beim Reinigen
  leicht verschiebt, bleibt keine noch so gute Kalibrierung konsistent.
- **Wenn die Ergebnisse zwischen den Werkzeugen uneinheitlich sind**, verdächtigen Sie
  eher die Werkzeug-Offsets als den Wischer — Werkzeuge, die geringfügig unterschiedlich
  zum Block zum Stehen kommen, erzeugen genau dieses Symptom. Siehe
  [Werkzeug-Offset-Kalibrierung](offset-sensor-board-failure.md).
- **Trocknen Sie das Filament.** Der INDX gilt Berichten zufolge als
  feuchtigkeitsempfindlicher als der Nextruder, den er ersetzt.
- **Ein einzelner Blob an der Stelle, an der ein Druck fortgesetzt wurde,** hat eine
  andere Ursache. Ein Anwender auf 6.6.3 führte Blobs nach einem Spool Join darauf
  zurück, dass die Düse ausschwitzte, während das Bett auf Druckhöhe zurückfuhr, und
  meldete das dem Hersteller
  ([#5391](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5391)). Der Bericht
  wurde Ende September 2026 automatisch wegen Inaktivität geschlossen, ohne eine Antwort
  von Prusa darin; die Schließung sagt also nichts über eine Behebung aus. Derselbe
  Anwender meldete dasselbe Problem für ein gewöhnliches Pausieren und Fortsetzen,
  ebenfalls auf 6.6.3, und bat darum, dass Spülen und Wischen erst kommen, wenn das Bett
  wieder an seinem Platz ist
  ([#5412](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5412)). 6.9.0 heizt
  die Düse beim Fortsetzen nun im Reiniger wieder auf. Ein zweiter Anwender, der seinen
  Bericht nach dem Erscheinen von 6.9.0 einreichte
  ([#5477](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5477)), beschreibt ein
  Fortsetzen, das zuerst das Werkzeug aufnimmt und über dem Silikon vorspült und erst
  danach das Bett hochfährt, sodass die vorgespülte Düse während dieser Wartezeit
  ausschwitzt und der Blob auf dem Werkstück landet. Eine Firmware-Version nennt er
  nicht; ob das Wiederaufheizen aus 6.9.0 hilft, ist also weiterhin nicht geklärt. Er
  bittet darum, das Bett hochzufahren, bevor das Werkzeug aufgenommen und vorgespült
  wird, und zwei weitere Anwender haben ergänzt, dass auch bei ihnen nach einer Pause
  Blobs entstehen. Anfang Oktober wurde #5412 als veraltet markiert — derselbe
  automatische Schritt, der der Schließung von #5391 vorausgegangen war; einer dieser
  beiden Anwender meldete, dass das Problem weiterhin auftritt, und die Markierung wurde
  wieder entfernt. Anfang Dezember wurden beide Anfragen als veraltet markiert, und
  bei jeder meldeten sich Anwender, um sie offen zu halten. Ein dritter Anwender hat
  dieselbe Beschwerde als Fehler gemeldet, unter 8.0.0
  ([#5617](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5617)):
  Beim Fortsetzen wird das Werkzeug aufgenommen und vorgefördert, während das Bett
  noch auf dem Weg nach oben ist, die Düse tropft in der Wartezeit nach, und der Druck
  zeigt an der Stelle des Wiedereinstiegs eine Lücke. Auch die Notes zu 8.0.2, 8.0.3,
  9.0.0 und 9.1.0 nennen keine Änderung an dieser Reihenfolge; 9.1.0 beginnt lediglich,
  den Spülvorgang beim Fortsetzen auf den Füllstand des Reinigers anzurechnen.
  Beide Anfragen sind weiterhin offen und ohne Antwort von Prusa, und
  weder die Notes zu 7.0.0 noch die zu 8.0.0 nennen eine Änderung an diesem Ablauf: Die
  nächstliegenden Einträge in 7.0.0 beheben einen zusätzlichen Blob beim Fortsetzen
  nach einem Stromausfall, als bereits in 6.9.0 enthalten gekennzeichnet, das Fortsetzen
  mit kaltem Werkzeug nach einem Filamentwechsel an einem anderen Werkzeug und einen
  Versatz in Z nach einem Spool Join bei sofortigem Filamentende. Keiner davon ändert
  die Reihenfolge von Bettfahrt, Aufnehmen und Vorspülen, nach der #5412 und #5477
  fragen. Ab 7.0.0 hält ein Ablauf die gewünschte Reihenfolge ein: Hält der Drucker
  während eines Drucks an, um den Abfallbehälter leeren zu lassen, fährt er das Bett über
  dem Behälter hoch, wartet, bis es dort angekommen ist, und heizt erst dann die Düse auf
  und spült sie über dem Reiniger vor, bevor er zum Druck zurückfährt. Die
  ausführlicheren Notes zu 7.0.0 auf GitHub beschreiben diesen Halt mit eigenen
  Bildschirmen, und der
  [Quellcode](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/wastebin_watcher/wastebin_watcher.cpp)
  bestätigt das. Im Stand des
  [Git-Tags v6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.2/src/feature/wastebin_watcher/wastebin_watcher.cpp)
  heizte derselbe Halt bereits über dem Behälter auf, begann damit aber, während das Bett
  noch hochfuhr, und spülte die Düse überhaupt nicht vor. Das betrifft nur den Halt zum Leeren des
  Behälters; die Reihenfolge eines gewöhnlichen Fortsetzens hat diese Seite noch nicht
  gegen den inzwischen öffentlichen Quellcode geprüft. Eine Behelfslösung ist nicht bestätigt: Ein Kommentator schlug für Aufträge
  mit Pause einen kleinen Reinigungsturm vor, hatte das aber nicht ausprobiert.
  `reported` — zwei Anwender führen den Blob in separaten Issues auf das Ausschwitzen
  während der Bettfahrt zurück.

### Temperaturen, Retraktion und Fluss

In der Community besteht Einigkeit, dass mehrere Werte der Standardprofile nicht gut zur
High-Flow-Düsengeometrie dieses Werkzeugkopfs passen, die Wärme effizienter überträgt als
das, was viele Anwender bisher gewohnt sind — die allgemeine Richtung ist daher kühler
statt heißer, bei Retraktionswerten, die stark maschinenspezifisch sind.

**Auf dieser Seite erscheinen keine Werte.** Jede Temperatur, jede Retraktionsdistanz,
jeder Extrusionsmultiplikator und jeder Pressure-Advance-Wert, der in den Quellen
besprochen wird, wird zurückgehalten, bis er auf Hardware verifiziert ist.

TODO(verify): Standard-Temperaturbereiche gegenüber den von der Community bevorzugten je
Material; Retraktionsbereiche und die Profilstandards, von denen sie abweichen; der
reduzierte Extrusionsmultiplikator, der für mindestens ein gefülltes Material berichtet
wird; und die nach Düsendurchmesser aufgeschlüsselte Pressure-Advance-Tabelle, die als
Start-G-Code-Schnipsel kursiert. Genau diese Zahlen richten Schaden am Drucker eines
Fremden an, wenn sie falsch sind, und sie sind der Grund, weshalb dieser Abschnitt
bewusst leer ist.

## Verifizierung

`reported` (gemeldet) — mehrere unabhängige Anwender, in zwei eigenen Threads, über rund
zwei Monate Firmware-Änderungen hinweg, wobei das Firmware-Verhalten selbst
herstellerseitig bestätigt ist.

Die Änderungen in 6.9.0 sind in
[Prusas eigenen Release Notes](https://help.prusa3d.com/downloads/core-one-indx)
dokumentiert, die die automatische Kalibrierung des Düsenreinigers, die Verschiebung des
Spülpunkts und das Wiederaufheizen der Düse beim Fortsetzen benennen. Das hebt die
Kernaussage dieser Seite von einer Schlussfolgerung der Anwender auf eine vom Hersteller
dokumentierte Tatsache.

Die Hauptquelle ist
[Probleme bei Düsenreinigung und -kalibrierung](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-cleaning-calibration-issues/),
ein Thread mit 88 Beiträgen und siebzehn Teilnehmern von Ende Juli bis Mitte September
2026, mit einem weiteren Beitrag im November. Er enthält die Symptomberichte, die Klagen
über die fehlende Sicht, die Anpassungen im Tune-Menü, das Reinigungsturm-Experiment, das
Ergebnis unter 6.9.0, die späteren Einzelberichte zur Wischerhöhe und zu 6.9.1 sowie den
Bericht vom November über das Ausrichten bei der Kalibrierung unter 8.0.0. Ein großer Teil der späteren
Beiträge dreht sich um die Werkzeug-Offset-Kalibrierung, die
[eine eigene Seite](offset-sensor-board-failure.md) hat.

Die Nachprüfung gegen 6.9.1: Die
[Notes der stabilen Version](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1)
nennen einen Assistenten zum Rechtwinkligstellen der Gantry und eine Korrektur beim
Referenzieren, und keines von beiden betrifft den Reiniger.
Dass das Bett während der Nozzle-Cleaner-Kalibrierung nach unten fährt, steht nur in den
[Notes der Beta](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.1-beta).
Keine der beiden widerspricht etwas auf dieser Seite. Das
[Release 6.9.2](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.9.2)
fügt die Presets für PVA und BVOH hinzu und sonst nichts, was einen INDX erreicht; keine
der unten zitierten Quelldateien unterscheidet sich zwischen den Git-Tags v6.9.1 und
v6.9.2, die folgende Lesart gilt also auch für 6.9.2.

Die Nachprüfung gegen 7.0.0 begann
[allein mit den Notes](https://help.prusa3d.com/downloads/core-one-indx) und stützt sich
nun auch auf den Quellcode: Prusa hat das
[7.0.0-Tag](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.0) mit
ausführlicheren Notes am 3. November veröffentlicht. Von den beiden im Hinweis oben
beschriebenen Einträgen zum Reiniger erreicht der zum Nozzle Wiper den INDX nicht. Die
[Build-Optionen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake)
der Firmware geben dem INDX seinen eigenen Düsenreiniger und den leichteren Wischer nur
Druckern ohne INDX, und Nozzle Wiper ist der
[Menüname](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/gui/MItem_hardware.hpp)
dieses leichteren Wischers. Der andere Eintrag steckt im
[Park-Code](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/mapi/parking.cpp),
der ab 7.0.0 den kalibrierten Reiniger-Offset auf die Lade- und Entladepositionen über
dem Abfallbehälter anwendet. Weder die Notes noch der Quellcode ändern die Wischerhöhe
oder die Reihenfolge von Spülen, Abkühlen und Wischen. Die Notes nennen keine Änderung an
der Reihenfolge von Bettfahrt und Vorspülen beim gewöhnlichen Fortsetzen, um die #5412
und #5477 bitten; diese Seite hat diese Reihenfolge im Quellcode nicht nachgeprüft, und
der unter *Bevor Sie den Wischer verantwortlich machen* beschriebene Ablauf beim Leeren
des Abfallbehälters ist die einzige gefundene Stelle, die das Bett zuerst hochfährt, und
das erst ab 7.0.0.
Inzwischen hat ein INDX-Anwender PETG gemeldet, das unter 7.0.0 nach dem Wischen an der
Düse blieb ([#5567](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5567)).

Die am 19. Oktober 2026 auf derselben Download-Seite veröffentlichte Firmware 7.0.1
führt eine einzige Korrektur auf, für ein Hängenbleiben beim Start, und berührt nichts
auf dieser Seite; ihr
[Tag](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v7.0.1) ändert keine
der hier gelesenen Dateien.

Auch die Nachprüfung gegen 8.0.0 begann
[allein mit den Notes](https://help.prusa3d.com/downloads/core-one-indx) und hat nun das
[8.0.0-Tag](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v8.0.0) als
Grundlage. Von ihren drei Zeilen in der Nähe des Reinigers, im Hinweis oben beschrieben,
stammt das tiefere Bett aus einem
[Commit](https://github.com/prusa3d/Prusa-Firmware-Buddy/commit/596d5330f3a5afde6b6eaefa6f60e9cb12882074),
mit dem der Assistent bei der gemeinsamen Kalibrier-Vorbereitung eine Höhe für den Zugriff
mit der Hand anfordert, und die genauere Kalibrierung aus dem dort beschriebenen präzisen
Referenzieren. Keine der drei ändert die Wischerhöhe, die Reinigungstemperatur, die
Reihenfolge von Spülen, Abkühlen und Wischen oder die Reihenfolge beim Fortsetzen.

Was die automatische Kalibrierung abdeckt und was nicht, sowie die Reihenfolge von
Spülen, Abkühlen und Wischen bei der Reinigung je Werkzeug zu Beginn eines Drucks, sind
aus dem Firmware-Quellcode im Stand des Git-Tags v6.9.1 gelesen: aus der
[Kalibrierroutine](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_nozzle_cleaner_calibration/indx_nozzle_cleaner_calibration.cpp),
ihren [Bildschirmen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/indx_nozzle_cleaner_calibration/screen_nozzle_cleaner_calibration.cpp),
der [Werkzeug-Offset-Kalibrierung](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/tool_offset_calibration/tool_offset_calibration.cpp),
die die Reinigung ausführt, und den [Sequenzen des Reinigers](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/feature/nozzle_cleaner/nozzle_cleaner.cpp).
Die eigenen Schritte des Assistenten, darunter der Schraubenschritt, und die Wisch- und
Spülbewegungen des Reinigers sind gegenüber dem Git-Tag 6.9.0 unverändert. Unverändert
sind sie auch im Stand des Git-Tags v8.0.0
([Vergleich](https://github.com/prusa3d/Prusa-Firmware-Buddy/compare/v6.9.2...v8.0.0)):
Die
[Reinigersequenzen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/nozzle_cleaner/nozzle_cleaner.cpp)
des INDX unterscheiden sich von v6.9.2 nur in einem Block für einen anderen Drucker, der
[Schraubenschritt](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/indx_nozzle_cleaner_calibration/screen_nozzle_cleaner_calibration.cpp)
lautet wie zuvor, und die Reinigung je Werkzeug in der
[Werkzeug-Offset-Kalibrierung](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/tool_offset_calibration/tool_offset_calibration.cpp)
durchläuft dieselben Schritte bei denselben Temperaturen. Das Spülen innerhalb dieser
Reinigung ist eine eingebaute Menge in der Spülsequenz der Firmware, und keine
Slicer-Einstellung erreicht sie. Sie ist ein Vorgabewert, kein fester Wert: Der
[G-Code-Lader](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/gcode/gcode_loader.cpp)
der Firmware sucht zuerst auf dem USB-Laufwerk in einem Ordner `macros/nozzle_cleaner`
nach einer Datei `purge_clean.gcode` und führt stattdessen diese aus, wie bei jeder
Sequenz des Reinigers, und greift nur dann auf die eingebaute zurück, wenn dort keine
solche Datei liegt. Dieser Weg ist im Stand des Git-Tags v6.9.2 derselbe; er ist aus dem
Quellcode gelesen, nicht an einem Drucker ausprobiert. Das weiter
abgesenkte Bett während des Assistenten, das die Notes der Beta erwähnen, stammt aus einer
[Kalibrier-Vorbereitung](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v6.9.1/src/common/mapi/calibration_preamble.cpp),
die der Assistent mit anderen Kalibrierungen teilt, nicht aus dem Assistenten selbst. Die
Werkzeug-Offset-Kalibrierung hat sich dagegen geändert: Die Beta hat die Temperatur
gesenkt, auf die die Reinigung je Werkzeug vor dem eigentlichen Wischen abkühlt — das ist
eine der beiden Kalibriertemperaturen, die ihre Notes senken; die andere gilt dem XY-Scan.
Der Quellcode zeigt, was die Firmware tut, nicht wie gut das Ergebnis auf einer bestimmten
Maschine funktioniert.

Die Verbesserung durch 6.9.0 ist von drei Anwendern **unabhängig bestätigt**: Einer
berichtet von sauberen Werkzeugwechseln bei einem gemischten TPU/PETG-Druck und erneut
bei einem vierfarbigen PETG-Druck; ein zweiter berichtet separat, das Ergebnis sei
deutlich sauberer und er brauche keinen Brim mehr, um Verunreinigungen aufzufangen; und
der Anwender, der den Thread eröffnet hat — die Person mit dem schwersten Fall — hat
seither bestätigt, dass 6.9.0 das Ausschwitzen und die Reinigung für ihn weitgehend
gelöst hat. Der letzte davon ist der stärkste einzelne Datenpunkt auf dieser Seite, weil
hier der ursprüngliche Beschwerdeführer seinen eigenen Bericht abschließt. Das ist die
stärkste Aussage auf dieser Seite. Sie hat eine Einschränkung, die im Hinweis ganz oben
steht: Wochen später, nach einem fehlgeschlagenen Druck, traten beim selben Anwender
unter 6.9.0 Fehler bei der Werkzeugkalibrierung auf, die bei ihm neu waren, und das
Ausschwitzen kehrte zurück, nachdem er die Maschine zurückgesetzt und jedes Werkzeug
neu kalibriert hatte.

Die Erkenntnis „die Düse vergraben“ stammt aus
[Düsenwischer vs. INDX-Offset-Sensor](https://forum.prusa3d.com/forum/prusa-indx-assembly-and-first-prints-troubleshooting/nozzle-wiper-vs-indx-offset-sensor/),
wo ein Anwender die Hypothese aufstellt, sie testet und das bestätigte Ergebnis im selben
Thread meldet — Hypothese und Ergebnis von derselben Person, was schwächer ist als zwei
unabhängige Berichte, aber stärker als eine unbelegte Behauptung. Die
[Zusammenfassung häufiger Probleme](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/a-summary-of-common-indx-problems/)
hält einen separaten systematischen Höhentest fest, der zum selben Ergebnis kommt.

Wo die Quellen sich widersprechen: ob die Änderung der Pelletform ein Rückschritt oder
eine beabsichtigte Verbesserung war, wie im Text vermerkt. Die Quellen stehen einander
direkt entgegen, und keine von beiden ist bestätigt.

Ausdrücklich **nicht** auf diese Seite übernommen: eine Behauptung im Thread, dass die
Einstellung für das Mindestspülvolumen des Reinigungsturms trotz ihres Namens auch das
Volumen des Spülbehälters steuert. Der Anwender, der sie gepostet hat, sagte offen, dass
er sie mit einem KI-Assistenten nachvollzogen und nicht die Firmware gelesen habe, und
riet den Lesern, sie mit Vorsicht zu genießen. Sie wird hier als Hinweis zum Nachprüfen
festgehalten, nicht als Handlungsempfehlung.

Ebenfalls nicht übernommen: ein Problem mit dem dynamischen Lüfterprofil für Überhänge,
das in der Community-Wissensdatenbank beschrieben wird. Es taucht in keinem anderen
Thread des Forum-Korpus auf, und es ist ein Kühlungsproblem und keines des Wischers — es
gehört auf eine eigene Seite mit `provisional`, wenn jemand es bestätigen kann.

Ebenso wenig ein Bericht an den Hersteller, wonach der Wischpfad der Firmware in Y
durchgehend neben der Mitte des Silikonpads landet
([#5496](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5496)). Er klingt nach
der Frage zum Nozzle Cleaner Y Offset weiter oben, betrifft aber einen Core One+ (Gen 2)
ohne INDX mit eigenem Wischer-Zubehör, auf der Nicht-INDX-Firmware 6.8.1. Ein zweiter
Anwender hat ihn inzwischen bestätigt, ebenfalls auf einem Gen 2 ohne INDX. Prusas
Entwickler nahmen sich der Sache im Oktober an: Laut dem ersten, der antwortete, wischt
die Firmware an jener Maschine an einer von Hand in der Firmware festgelegten Position,
und ein anderer bat die Anwender, die Riemeneinstellung des Druckers zu prüfen. Nach dem
Update auf 7.0.0 fand der Melder das Wischen noch immer außermittig. Kein INDX-Anwender
hat dort dasselbe gemeldet. Der INDX misst dagegen, wo sein Reiniger sitzt (siehe die
Auswertung des Quellcodes weiter oben); dass sich der Bericht deshalb nicht übertragen
lässt, ist der Schluss dieser Seite, nicht der der Entwickler. Der Bericht belegt keinen
systematischen Y-Fehler am INDX, und die Lesart, dass der Y-Offset maschinenspezifisch
ist, bleibt bestehen.

Ebenfalls nicht übernommen ist ein späterer Gen-2-Bericht, nach dem das Wischen in der
Luft stattfindet, deutlich oberhalb des Wischers
([#5563](https://github.com/prusa3d/Prusa-Firmware-Buddy/issues/5563)), weil er von
Maschinen stammt, die keinen INDX haben oder keinen erwähnen, und kein INDX-Anwender ihn
gemeldet hat. Laut dem Melder hat die Maschine keinen INDX. Fünf Anwender haben seither
ergänzt, dass sie das ebenfalls sehen, alle auf 8.0.0 und auf einem Gen 2, einer davon
seit dem Update von 6.8.1: Einer nennt Prusas Wischer-Zubehör und eine MMU3, die anderen
erwähnen keinen INDX. Im November beschrieb der Besitzer einer Core One ohne INDX in
einem Kommentar zu #5567 dasselbe Wischen oberhalb des Wischers. Im Quellcode ist der
Wischer dieser Maschinen das Zubehör Nozzle Wiper, dessen Code 7.0.0 überarbeitet hat und
der für den INDX nicht gebaut wird (siehe die Nachprüfung gegen 7.0.0 oben); ob diese
Überarbeitung hinter den Berichten steckt, ist nicht geklärt.
Einer der Anwender fand später heraus, dass das Wischen wieder auf dem Wischer landet,
wenn das Hotend während des Homings nicht aufheizt, ein Tipp aus einem Forumsthread
über eine Core One ohne INDX, die ständig Kollisionen erkennt, wo man die Wägezelle oder
ihre Verkabelung verdächtigt. Ein zweiter Anwender bestätigt, dass dieselbe Änderung
das Problem behoben hat. Das passt eher zu einem falschen Auslösen der Wägezelle, während die
Heizung aufwärmt, dem Muster unter [Rauschen der Wägezelle](loadcell-emi-noise.md), als
zu einem falsch platzierten Wischer, aber niemand im Issue hat das geprüft, und es
stammt weiterhin von Gen-2-Maschinen ohne INDX.

Bis zum 9. Dezember 2026 war das Issue auf über zwanzig Kommentare gewachsen, weiterhin
ohne einen INDX-Besitzer und ohne Antwort von Prusa darin. Anwender berichten dasselbe
Wischen in der Luft unter 8.0.2 und unter 8.0.3-beta; einer sagt, es sei verschwunden,
als er von 8.0.2 zu 8.0.0 zurückging, wo andere es sehen, und einer sieht es bei manchen
Drucken und bei anderen nicht. Ein weiterer Anwender bestätigt, dass es aufhört, wenn
das Hotend während des Homings und des Wischens nicht heizt. Der Anwender, der diesen
Tipp zuerst weitergegeben hatte, schrieb später, Prusas Support habe seinen Fehler auf
Störungen im Hauptkabel des Kopfes zurückgeführt und ein neues geschickt, und damit
seien sowohl sein langsames Z-Homing als auch das Wischen in der Luft verschwunden,
unter 8.0.2. Das ist eine Maschine, ohne INDX, aber es ist das erste geprüfte Ergebnis,
das auf das [Signal der Wägezelle](loadcell-emi-noise.md) statt auf den Wischer-Code
deutet. Auf den INDX wird es weiterhin nicht übertragen.

## Verwandte Seiten

- [Ausschwitzen verdirbt Bett-Antastung und Werkzeugkalibrierung](oozing-during-probing-and-calibration.md)
  — Material am falschen Ort, aber beim Antasten statt bei Werkzeugwechseln
- [Werkzeug-Offset-Kalibrierung schlägt fehl](offset-sensor-board-failure.md) — die
  Ursache, die zu vermuten ist, wenn die Wischerergebnisse zwischen den Werkzeugen
  abweichen
- [Phantom-Werkzeuge und Fehler beim Ablegen](tool-detection-ringdown-decay.md) — der
  andere Bereich, den 6.9.0 verändert hat, dort möglicherweise zum Schlechteren
- [Diagonale Streifenbildung über Druckwände hinweg](diagonal-banding.md) — die andere
  Seite zur Druckqualität. Wenn Ihr Defekt ein regelmäßiges Muster auf den Wänden ist und
  keine einzelnen Blobs, die auf dem Werkstück landen, liegt es am Extruder und nicht am
  Wischer.
- [Werkzeugkopf kollidiert mit fertigen Teilen](complete-individual-objects-collision.md)
  — ebenfalls Schaden rund um einen Werkzeugwechsel, aber mechanisch statt
  materialbedingt. Wenn Teile angestoßen oder aufgerissen statt verschmutzt werden, lesen
  Sie stattdessen dort.
