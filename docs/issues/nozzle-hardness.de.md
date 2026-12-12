---
title:        Düsenhärte und abrasive Filamente
confidence:   reported
updated:      2026-12-12
author:       hyiger
printer:      Core One
toolhead:     INDX
hotend:       CHT high-flow, and plain-bore variants
nozzle:       0.4mm standard
firmware:     6.9.2 and 8.0.0 by source reading, for the hardened-nozzle setting and the error codes; the hardness itself is a property of the part
sources:
  - https://blog.prusa3d.com/prusa-core-one-gen-2-indx-shipping-has-started-complete-printers-open-for-orders_137623/
  - https://help.prusa3d.com/article/unknown-nozzle-36121-core-one-indx_1072730
  - https://help.prusa3d.com/article/unknown-nozzle-36122-core-one-indx_1072738
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Prusa-Error-Codes/yaml/buddy-error-codes.yaml
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/persistent_stores/store_instances/config_store/defaults.hpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/compatibility_checks/gcode_compatibility.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/filament_presets.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/M865.cpp
  - https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake
  - https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/are-you-happy-with-your-indx-purchase/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/so-whats-the-story-on-shipping-now/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/nozzlegate-communications/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/bondtech-nozzle-hardening-debacle-how-does-this-affect-prusa-indx-orders/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/a-summary-of-common-indx-problems/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/missing-profiles-in-slicer-for-non-0-4-nozzles-and-other-materials/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/indx-nozzles/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/hardened-nozzle/
  - https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/bondtech-nozzles-dont-ship/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/prusa-indx-update-shipping-starts-this-week/
  - https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-refund-voucher-doesnt-work-with-free-shipping/
superseded_by:
source_sha:   773b37c649918dfeb610d6b9f06614a6d62799c2cb19f9450e654396f2b5b4e5
---
# Düsenhärte und abrasive Filamente

## Zusammenfassung

Der INDX wurde mit gehärteten Düsen beworben, die für kohlefaser- und glasfasergefüllte
Filamente ausgelegt seien. Die ausgelieferten Düsen sind oberflächenbehandelt und nicht
durchgehärtet, mit einer Härte deutlich unterhalb dessen, was die Branche üblicherweise
unter „gehärtet“ versteht. Wenn Sie einen INDX in der Erwartung gekauft haben, vom ersten
Tag an abrasives Filament verarbeiten zu können, geht das nicht, und der Hersteller hat
ein Entschädigungsangebot veröffentlicht, das auch eine vollständige Rückgabe umfasst.
Betrachten Sie abrasives Filament auf den aktuellen Düsen als deren Verbrauch. Eine
abrasionsbeständige Ersatzdüse ist noch nicht im Handel: E3D hat eine angekündigt,
ausgeliefert wird sie aber noch nicht — siehe *Was kommt* weiter unten.

## Fehlercodes, die hierher führen

| Code | Was der Drucker anzeigt |
|---|---|
| [`36121`](https://help.prusa3d.com/article/unknown-nozzle-36121-core-one-indx_1072730) | Unbekannte Düse |
| [`36122`](https://help.prusa3d.com/article/unknown-nozzle-36122-core-one-indx_1072738) | Unbekannte Düse |

Trotz ihres Namens haben beide Codes nichts mit der Düsenhärte zu tun. Es sind Abfragen
des Werkzeugwechslers zur Werkzeugerkennung: Der Drucker hat ein Werkzeug am Kopf, das er
nicht zuordnen kann, und bittet Sie, das Dock zu wählen, aus dem es stammt, damit er es dort
abstellen kann. So beschreiben sie auch Prusas Hilfeartikel, 36121 bei einer Aufnahme und
36122 nach einer Pause oder einer Einstellungsänderung während des Drucks. Im
Firmware-Quellcode, in 6.9.2 wie in 8.0.0, ist 36121 die Abfrage des Werkzeugwechslers zu
einem unbekannten Werkzeug, ausgelöst etwa, wenn der Kopf ein Werkzeug meldet, während der
gespeicherte Stand des Druckers besagt, dass keines aufgenommen ist; 36122 hat in keinem
Release von 6.9.0 bis 8.0.0 einen Eintrag in der Fehlerliste. Sie sind von derselben Art
wie die Abfragen zu Dock und verlorenem Werkzeug, die auf der Seite zur
[Werkzeugerkennung](tool-detection-ringdown-decay.md) aufgeführt sind, auch wenn diese
Seite die beiden Codes selbst nicht behandelt. Eine
Abweichung zwischen der Druckdatei und den für jedes Werkzeug gespeicherten
Düseneinstellungen, die weiter unten beschriebene Prüfung auf eine gehärtete Düse
eingeschlossen, wird beim Druckstart unter einem eigenen Titel gemeldet, ohne Nummer aus
dieser Liste.

!!! note "Korrigiert am 8. November 2026"
    Frühere Fassungen dieser Seite gaben an, diese Codes würden ausgelöst, wenn die
    montierte Düse nicht zur Deklaration je Werkzeug in der Druckdatei passt. Prusas
    Hilfeartikel und der inzwischen veröffentlichte Firmware-Quellcode widersprechen dem
    beide. Die Codes bleiben hier aufgeführt, damit Leser, die über sie hierher kommen, die
    Korrektur finden.

## Details

### Was versprochen wurde und was ausgeliefert wurde

Das Marketing für die passiven Werkzeuge beschrieb eine Konstruktion aus gehärtetem Stahl
mit einer Abrasionsbeständigkeit, die für Kohlefaser-, Glasfaser- und nachleuchtende
Filamente ohne nennenswerten Verschleiß ausreiche, und führte gehärtete Düsen als
Serienausstattung auf. Diese Formulierung wurde später aus den Shop-Einträgen entfernt,
und der Hersteller veröffentlichte das Eingeständnis, dass die ausgelieferten Düsen
nitrocarburiert sind — eine Oberflächenbehandlung — bei rund 30–32 HRC.

Zum Hintergrund, warum Besitzer darin einen wesentlichen Unterschied sehen und keine
Spitzfindigkeit: Die in den Threads ausführlich vertretene Position der Community ist,
dass „gehärtet“ in dieser Branche üblicherweise etwas im Bereich von 50–60 HRC meint und
dass ein Käufer das Marketing berechtigterweise so verstehen konnte. Eine
Oberflächenbehandlung im unteren Dreißigerbereich liegt einer unbehandelten Edelstahldüse
weit näher als einer gehärteten.

Erschwerend kommt hinzu, dass der High-Flow-Einsatz aus blankem Messing besteht. Selbst
wenn man die Behandlung des Grundkörpers beiseitelässt, werden gefüllte Filamente also die
Strömungsgeometrie erodieren. Und Verkaufsverpackung wie Produktseiten trugen die
ursprüngliche Härte-Aussage noch, als dies öffentlich wurde. Ein Besitzer, dessen
Mitte Juli im Shop des Herstellers bestellte Ersatzdüsen Ende September ankamen,
berichtet, dass sie weiterhin als gehärtet bezeichnet waren.

### Warum vollständig gehärtete Düsen hier tatsächlich schwierig sind

Das lohnt sich zu verstehen, denn es erklärt, warum die Lösung langsam kommt und nicht
bloß vorenthalten wird. Der INDX heizt seine Düsen induktiv. Konventionelles Härten beruht
darauf, Stahl in ein martensitisches Gefüge abzuschrecken, und dieses Gefüge hat eine
deutlich geringere magnetische Permeabilität — es ist ein schlechter magnetischer Leiter
und setzt damit dem schnellen magnetischen Fluss entgegen, auf den induktives Heizen
angewiesen ist. Eine vollständig gehärtete Düse und effizientes induktives Heizen wirken
gegeneinander.

Der Darstellung des Herstellers zufolge ließ sich die geplante vollständig gehärtete
Version nicht zuverlässig fertigen. Besitzer haben angemerkt, dass mindestens ein anderer
induktionsbasierter Werkzeugwechsler durchaus Düsen aus gehärtetem Stahl ausliefert, die
Einschränkung ist also offenkundig nicht absolut — es handelt sich aber um einen realen
technischen Zielkonflikt und nicht um einen rein kommerziellen.

### Was die Verschleißtests des Herstellers ergaben

Am 30. August 2026 veröffentlichte der Hersteller die Ergebnisse seiner Verschleißtests
an den ausgelieferten Düsen, zusammen mit der Ankündigung, dass Gen-2-Maschinen
ausgeliefert werden. Es ist die erste Aussage aus erster Hand darüber, was diese Düsen
tatsächlich aushalten — im Unterschied zu dem, wie sie spezifiziert waren — und sie ist
brauchbarer als alles, was auf dieser Seite davor steht.

Drei Punkte gehen daraus hervor.

**Die Härtefrage ist von Herstellerseite geklärt.** Diese Düsen tragen eine gehärtete
Oberfläche über einem ungehärteten Grundkörper, was der Hersteller darauf zurückführt,
wie Bondtech sie spezifiziert hat. Das ist nichts mehr, was aus Marketingtexten und
deren Rücknahme erschlossen wird; es wird von der Seite, die sie ausliefert, klar
festgestellt.

**Das Drucken nicht abrasiver Materialien ist nicht betroffen.** Alles Ungefüllte
verhält sich wie an einer Standarddüse der Core One, und die Liste des Herstellers ist
breit genug, um sie zu gruppieren: die vier Alltagsmaterialien (PLA, PETG, ABS, ASA);
die Flexiblen (TPU, TPE); die löslichen und Stützmaterialien (PVA, BVOH, HIPS); und die
ungefüllten technischen Kunststoffe — Nylon, PP, PBT, PC und PC-Blends. Wer kein
gefülltes oder abrasives Filament verarbeitet, hat das Problem dieser Seite nicht.

**Für Abrasives gibt es nun eine Standzeit statt einer Warnung.** Je Düse lauten die
derzeitigen Schätzungen des Herstellers:

| Filament | Ungefähre Standzeit je Düse |
|---|---|
| PETG-CF | 10 kg |
| PC-CF | 5 kg |
| stark abrasives Glow-Filament | 0,5 kg |

Er sagt außerdem klar, dass eine Maschine, die ausschließlich stark abrasives Material
verarbeitet, mit dem derzeit Ausgelieferten nicht gut bedient ist.

Zwei Vorbehalte sind mitzunehmen. Der Hersteller bezeichnet dies als derzeitige Werte aus
noch laufenden Tests und stellt eine ausführlichere Darstellung in Aussicht — sie können
sich also ändern. Und er berichtet die Ergebnisse als besser, als seine eigenen ersten
beschleunigten Tests nahelegten, was eine Aussage über jene früheren Tests ist und keine
unabhängige Bestätigung.

### Was jetzt zu tun ist

**Schalten Sie die Einstellung „Düse gehärtet“ am Drucker aus**, im Menü für alle
Werkzeuge. Das ist praktisch von Bedeutung: Ist sie aus, löst der Start einer Datei, die
mit einem Profil für abrasives Material gesliced wurde, am Drucker eine Warnung aus, statt
dass er stillschweigend fortfährt. Es ist die eine Einstellungsänderung, die Sie vor Ihrem
eigenen Muskelgedächtnis schützt.

Da der Firmware-Quellcode für 7.0.0, 7.0.1 und 8.0.0 nun veröffentlicht ist, lässt sich das
am Code prüfen, statt es zu glauben, und für den INDX liest es sich in 8.0.0 genauso wie in
6.9.2. Die
Firmware wird mit allen INDX-Werkzeugen als gehärtet markiert ausgeliefert, weshalb die
Einstellung von Hand ausgeschaltet werden muss; sie ist ein Schalter in den Einstellungen
jedes Werkzeugs und im Eintrag für alle Werkzeuge in derselben Liste. Prusas
INDX-Druckerprofile geben für jedes Werkzeug, das ein Druck verwendet, an, ob dessen
Filamentprofil als abrasiv markiert ist. Deklariert eine Datei das für ein Werkzeug, dessen
Einstellung aus ist, meldet der Drucker es vor dem Druckstart, so streng, wie der Eintrag
„Düse“ unter seinen Hardware-Prüfungen eingestellt ist; dieser steht standardmäßig auf
einer Warnung. Ein als abrasiv markiertes Filament wird beim Laden ebenso gemeldet. Auf dem
INDX trägt keine der eigenen Voreinstellungen der Firmware diese Markierung: Die beiden, die
sie tragen, PPS und PPA, sind ab 7.0.0 nur in die Firmware des Core One und des Core One L
ohne INDX eingebaut, die das Hochtemperatur-Hotend unterstützt (in 6.9.2 in überhaupt keine
Release-Firmware), und
die INDX-Modelle sind in all diesen Releases eigene Builds ohne sie. Auf dem
INDX greift die Prüfung beim Laden daher nur bei einem Filament, das der Besitzer selbst
als abrasiv markiert hat, was die Einstellungen eines benutzerdefinierten oder angepassten
Filaments erlauben, ebenso wie der G-Code-Befehl `M865` für dieselben Filamente; Prusas
Profile 2.5.19 senden keinen solchen Befehl. Das ist eine Lesart des Codes und der
Profile, kein beobachteter Druckstart.

**Behandeln Sie kohlefaser- und glasfasergefülltes Filament als Einsatz auf eigenes
Risiko** und bevorzugen Sie für gefüllte Materialien eine Düse mit glatter Bohrung
gegenüber der High-Flow-Geometrie — die glatte Bohrung hat weniger feine innere Struktur,
die erodieren kann.

**Prüfen Sie das Entschädigungsangebot.** Der Hersteller hat Optionen veröffentlicht, die
ein Shop-Guthaben je Düse, eine geringere Barerstattung je Düse oder die vollständige
Rückgabe des Founders-Edition-Kits gegen volle Erstattung ohne Kosten umfassen. Ansprüche
laufen über das Kontaktformular des Herstellers, mit Ihrer Bestellnummer und der von Ihnen
gewählten Option.

TODO(verify): die Guthaben- und Erstattungsbeträge je Düse und je Kit, die Rückgabefrist
und ob ein montiertes und benutztes Kit noch zurückgegeben werden kann. Jede dieser
Angaben ist ein Betrag oder eine Frist, bei der ein Irrtum den Leser Geld oder eine
versäumte Frist kostet — holen Sie sie aus der aktuellen Erklärung des Herstellers selbst,
nicht von dieser Seite. Unabhängig davon hat Prusa eine verlängerte Rückgabefrist für
Kit-Bestellungen aus der ersten Charge veröffentlicht; TODO(verify) auch deren Länge.

**Wenn Ihr Kit zu Prusas Bestellungen der ersten Chargen gehört, richtet sich der
Anspruch an Prusa.** Prusas Update vom August ging an Kunden, die ihre Kit-Bestellung
schon aufgegeben hatten, und besagt, dass Prusa und nicht der Hersteller deren
Entschädigung abwickelt: Guthaben im Prusa-Shop oder eine geringere Barerstattung,
festgelegt je Kit und gestaffelt nach dessen Werkzeuganzahl. Diese Kunden waren die
ersten Chargen: Prusa öffnete die Kit-Bestellungen erst danach wieder, in seiner
[Ankündigung vom 20. August](https://blog.prusa3d.com/prusa-core-one-gen-2-indx-shipping-has-started-complete-printers-open-for-orders_137623/),
für Besitzer, die die erste Charge verpasst hatten. Das Guthaben kommt als Gutschein per
E-Mail, verschickt in Wellen, die den Versandchargen folgen; ist Ihr Gutschein einige
Tage nach Eintreffen des Kits nicht da, ist Prusas technischer Support der
Ansprechpartner. Bargeld statt Guthaben beantragen Sie bei Prusas Support per Live-Chat
oder E-Mail. Dasselbe Update gab den Bestellungen der ersten Chargen außerdem die
Hardware für das Upgrade auf den Core One+ Gen 2 (neue Riemen, Riemenscheiben und
Elemente zum Ausgleich der Wärmeausdehnung), auf Prusas eigene Kosten.

Ob auch Kits abgedeckt sind, die nach diesem Update bei Prusa bestellt wurden, hat Prusa
nicht veröffentlicht. Ein Besitzer, dessen Bestellung offenbar nach der Frühjahrswelle
lag, fragte Prusas Support nach der Gen-2-Hardware und gibt die Antwort in Prusas
[Thread zu Versand-Updates](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/prusa-indx-update-shipping-starts-this-week/)
wieder: Das kostenlose Upgrade galt allein den Bestellungen aus dem Frühjahr, als
Wiedergutmachung für den verspäteten Versand und für die Düsenhärte, und Bestellungen
ab August, eine zweite Welle, bekommen es nicht kostenlos. Derselbe Besitzer sagt, dass
neue Bestellungen die Gen-2-Hardware inzwischen zusammen mit dem INDX enthalten; ob
deren Kosten im Preis stecken, ist nicht bestätigt. Das muss nicht für jede neue
Bestellung gelten: Prusas Ankündigung vom 20. August nennt getrennte Versionen des
Umrüstkits für den CORE One+ und den CORE One+ (Gen 2), passend zum Drucker zu wählen,
ohne zu sagen, was jede enthält, und ein weiterer Besitzer im Thread zu Versand-Updates
schrieb im August, dass sich der INDX mit oder ohne das Gen-2-Upgrade bestellen ließ.
Die wiedergegebene Antwort sagt nichts über Guthaben oder Bargeld für die späteren
Bestellungen; dieser Teil der Frage bleibt also offen. Vorläufig: die Wiedergabe einer
privaten E-Mail durch einen einzelnen Besitzer.

TODO(verify): Prusas Guthaben- und Barbeträge für jede Kit-Größe, aus Prusas Update vom
August an die Kit-Kunden, wie im Thread „nozzlegate communications“ wiedergegeben.

Bedenken Sie eine Grenze, bevor Sie Prusas Guthaben für Düsen einplanen. Stand Mitte
Oktober ließen sich mit Prusas Shop-Guthaben weder Ersatz- noch Reservedüsen für den
INDX kaufen, weil Prusas Shop sie nicht führte; das sagen Besitzer in drei getrennten
Threads. Einer merkte im August an, dass Prusa sie nicht verkaufe. Ein anderer zählt im
Oktober das nicht einsetzbare Guthaben, neben Einfuhrabgaben, zu den Kosten einer
Düsenbestellung im eigenen Shop des Herstellers.
Später im Monat ergänzt derselbe Besitzer, dass Prusa nach wie vor keine INDX-Düsen
anbiete, und geht, ohne sich dessen sicher zu sein, davon aus, dass sich das Guthaben
nicht beim US-Händler von Prusa einlösen lässt, sodass nur eine Bestellung direkt bei
Prusa mit Versand- und Einfuhrkosten bleibt; das ist allein seine Lesart und nicht
bestätigt. Ein dritter wollte Mitte Oktober das Guthaben für zusätzliche Größen ausgeben
und fand in Prusas Shop keine. Der erste schreibt im Thread
[nozzlegate communications](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/nozzlegate-communications/),
der zweite in einem
[Thread zu langsamen Düsenbestellungen](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/bondtech-nozzles-dont-ship/)
und der dritte in Prusas
[Thread zu Versand-Updates](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/prusa-indx-update-shipping-starts-this-week/).

Der dritte Besitzer erwartet INDX-Düsen in Prusas Shop, sobald der Rückstand der
Vorbestellungen abgearbeitet ist; ob Prusa das gesagt hat, geht aus dem Beitrag nicht
hervor. Der Zeitpunkt, vielleicht im Frühjahr, ist seine eigene Schätzung. Derselbe
Besitzer fragte Prusa außerdem, wie lange der Gutschein gültig bleibt, und gibt die
Antwort wieder: Es gibt eine Frist; prüfen Sie sie, bevor Sie Guthaben für Düsen
zurückhalten, die Prusa vielleicht später führt. Ob für Prusas Gutschein auch die
weiteren, weiter unten beschriebenen Bedingungen des Herstellers gelten, ist nur
teilweise bekannt; siehe den folgenden Bericht. Das ist vorläufig, der Beitrag eines
einzelnen Besitzers und seine Wiedergabe einer privaten Antwort.

TODO(verify): die Gültigkeitsdauer von Prusas Entschädigungsgutschein — von einem
Besitzer in Prusas Thread zu Versand-Updates als Prusas Antwort auf eine Frage
wiedergegeben; eine veröffentlichte Fassung davon ist nicht bekannt.

Prusas Gutschein deckte, wie der des Herstellers, keine Versandkosten, im bisher einzigen
berichteten Fall, dem eines Besitzers, der seinen Ende Oktober einlöste, in einem
[Thread zum Gutschein und zum kostenlosen Versand](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/indx-refund-voucher-doesnt-work-with-free-shipping/).
Dieser Besitzer stieß noch auf ein zweites Hindernis. Prusas Shop bot gerade eine Aktion
mit kostenlosem Versand ab einem Mindestbestellwert, und mit der Eingabe des Gutscheins
kehrten die Versandkosten zurück; der Besitzer schloss daraus, dass der Teil der
Bestellung, den der Gutschein bezahlte, nicht zu diesem Mindestwert zählte. Prusas
Support, per Live-Chat erreicht, löste das noch am selben Tag, indem er den Wert des
Gutscheins um die Versandkosten erhöhte. Der Versand wurde trotzdem gesondert berechnet,
und der Gutschein deckte nur die Ware; im Ergebnis entsprach das dem kostenlosen Versand
also im Wert, nicht aber in der Form. Ein Vertreter von Prusa hatte im Thread an den
Support verwiesen und ergänzt, dass mehrere Gutscheine auf einer Bestellung dazu führen
können, dass ein Angebot ein anderes verdrängt; dieser Besitzer hatte nur einen
verwendet. Von dem Gutschein blieb nach der Bestellung ein kleiner Rest, und der Beitrag
sagt nicht, was daraus wurde; ob Prusas Gutschein wie der des Herstellers mit einer
einzigen Bestellung aufgebraucht ist, ist daher nicht berichtet. Vorläufig: ein
Besitzer, eine Bestellung.

**Wie ein Anspruch beim Hersteller abläuft, nach Angaben von Besitzern, die einen
gestellt haben.** Sein Kontaktformular hat keine offensichtlich passende Kategorie;
Besitzer berichten, unter dem allgemeinen Anfragetyp „Sonstiges“ eingereicht zu haben.
Rechnen Sie mit einer sofortigen automatischen Eingangsbestätigung und danach mit
Wartezeit — ein Besitzer berichtet, eine Woche zuvor geschrieben und eine Bestätigung
erhalten zu haben, aber immer noch ohne inhaltliche Antwort zu sein. Ein anderer hat an
dem Tag eingereicht, an dem dies geschrieben wurde, und berichtet weitgehend dasselbe.
Reichen Sie also früh ein, führen Sie eine eigene Aufzeichnung darüber, was Sie
beantragt haben, und deuten Sie Schweigen nicht als Ablehnung.

Sie können auch eine **Mischung** aus Guthaben und Barerstattung beantragen statt
ausschließlich das eine. Mindestens ein Besitzer hat das getan, weil er genug Guthaben
wollte, um eine wirklich gehärtete Düse zu kaufen, sobald es eine gibt.

**Lesen Sie die Gutscheinbedingungen, bevor Sie sich auf Guthaben festlegen.** Das den
Besitzern der Founders Edition angebotene Shop-Guthaben wird als Gutschein ausgegeben,
und am 24. September teilte der Hersteller mindestens zwei Besitzern per E-Mail die
daran geknüpften Bedingungen mit — vorläufig: Diese beiden geben ihre privaten E-Mails
in einem einzigen Thread wieder, und eine veröffentlichte Fassung dieser Bedingungen ist
nicht bekannt. Der Gutschein deckt keine Versandkosten. Er wird in einer einzigen
Bestellung eingelöst, und was diese Bestellung davon nicht aufbraucht, verfällt. Einer
der beiden ergänzt, dass er vor der Mehrwertsteuer vom Preis abgezogen wird, sodass nach
seinem Verständnis die Steuer nur auf den Rest anfällt, und dass er nach einer festen
Frist verfällt. Diese Bedingungen sprechen gegen den oben beschriebenen gemischten Weg:
Guthaben, das für eine gehärtete Düse zurückgehalten wird, muss auf einmal und vor
Ablauf ausgegeben werden — für ein Teil, für das es noch keinen Erscheinungstermin gibt.

TODO(verify): die Gültigkeitsdauer des Gutscheins — von einem Besitzer im Thread
„nozzlegate communications“ als Antwort des Herstellers wiedergegeben; eine
veröffentlichte Fassung davon ist nicht bekannt.

Ein Besitzer verlangte nach Bekanntwerden dieser Bedingungen eine Barerstattung und
berichtet, der Hersteller habe sofort zugestimmt; andere im Thread kündigen an, nun
ebenfalls Bargeld zu verlangen. Der Beitrag sagt nicht, ob dieser Besitzer zuvor schon
Guthaben beantragt hatte; ob sich eine bereits eingereichte Wahl für Guthaben noch ändern
lässt, ist daher nicht geklärt. Zwei dort gestellte Fragen blieben unbeantwortet: ob
dieselben Bedingungen für Guthaben auf bei Prusa gekaufte Kits gelten und ob eine
Barerstattung auf das ursprüngliche Zahlungsmittel zurückfließt. Die oben wiedergegebene
Gültigkeitsfrist von Prusas Gutschein und der Bericht eines Besitzers, dass der
Gutschein keine Versandkosten deckte, beide aus jeweils einem anderen Thread,
beantworten die erste Frage nur zum Teil.

!!! note "Shop-Guthaben kauft Düsen, die Sie vielleicht noch nicht nutzen können"
    Wissenswert, bevor Sie Guthaben statt Bargeld wählen: Prusas Slicer-Profile bieten für
    den INDX nur für einige Größen eine Düsenvariante an, und für eine Größe ohne Variante
    existiert kein Profil zum Drucken. Prusas
    [Profilpaket 2.5.19](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini)
    deklariert für jedes INDX-Druckermodell vier Varianten, High-Flow 0.4mm, 0.6mm und
    0.8mm sowie 0.25mm ohne High-Flow, jede mit eigenen Drucker- und Druckprofilen; keine
    andere Größe ist auswählbar. Ein Besitzer, der genau vor dieser Entscheidung stand, als
    es nur die erste davon gab, hat es unumwunden gesagt — die betreffende Person hatte
    andere Größen nie ausprobiert, weil es keine Profile dafür gab, was
    Guthaben-für-mehr-Düsen zu einer schwächeren Option machte, als es aussah.
    Besitzer sagten das Ende Oktober und Anfang November noch immer, einer von ihnen mit
    fünf weiteren Größen zur Hand, im Thread zu Ersatzdüsen und in einem
    [Thread mit der Frage, ob Besitzer mit dem INDX zufrieden sind](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/are-you-happy-with-your-indx-purchase/).
    Siehe [fehlende Slicer-Profile](missing-slicer-profiles.md).

    Die Lieferung zog sich bis Anfang Oktober, und das ungleichmäßig; seither geht es
    schneller. Zwei Besitzer, die Mitte Juli Ersatzdüsen im Shop des Herstellers
    bestellt hatten, berichten, dass diese erst Ende September versandt bzw. geliefert
    wurden, im
    [Thread zu Ersatzdüsen](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/indx-nozzles/).
    In einem
    [späteren Thread](https://forum.prusa3d.com/forum/prusa-indx-hardware-firmware-and-software-help/bondtech-nozzles-dont-ship/)
    warteten Anfang Oktober zwei Besitzer, die Mitte September bestellt hatten, nach
    rund drei Wochen noch immer. Dem einen teilte der Hersteller mit, die Düsen müssten
    erst noch montiert werden, dem anderen nach einem Support-Ticket, die Bestellung
    stehe zur Kommissionierung an und werde innerhalb von etwa einer Woche versandt;
    ein dritter Besitzer hatte unterdessen Düsen mit glatter Bohrung innerhalb von drei
    Tagen erhalten. Danach wurden beide wartenden Bestellungen versandt: die mit dem
    Ticket Anfang der folgenden Woche, wie vom Hersteller geschätzt, mit Zustellung
    einen Tag später, und die erste Mitte Oktober, rund einen Monat nach der Bestellung.
    Im Oktober aufgegebene Bestellungen gingen nach Angaben dreier weiterer Besitzer dort
    innerhalb von ein bis zwei Wochen hinaus, und eine davon enthielt eine Düse mit
    glatter Bohrung. Mitte Oktober sagten zwei Besitzer dort, die 0.4mm- und
    0.6mm-Düsen seien offenbar gut verfügbar. Zwei spätere Berichte, beide ohne
    Bestelldatum, weisen in beide Richtungen: Ein weiterer Besitzer dort sagte Ende
    Oktober, seine Lieferung habe rund drei Wochen gebraucht, und er warte vor dem Einsatz
    noch auf Profile; und im Thread zu Ersatzdüsen berichtete ein anderer von einer
    Bestellung, die innerhalb weniger Tage versandt wurde und wenige Tage später in den USA
    ankam, wobei Einfuhrzölle die Kosten erhöhten. Anfang November hatte ein weiterer
    Besitzer, in einem
    [Thread zu Prusas Versand](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/so-whats-the-story-on-shipping-now/),
    die Versandbestätigung des Herstellers für separat bestellte 0.25mm- und 0.6mm-Düsen,
    wiederum ohne Bestelldatum. Der erste der wartenden Besitzer hält
    weiterhin Düsen mit glatter Bohrung für den Grund der Verzögerungen und hatte
    gewarnt, dass der Shop Düsen als vorrätig anzeigen kann, die nicht versandbereit
    sind; ein Muster nach Typ ist nicht belegt. Die Erklärungen des Herstellers gibt
    jeweils ein einzelner Besitzer wieder. Als der erste wartende Besitzer seine Düsen
    erhielt, fand er kein PrusaSlicer-Profil dafür, wie oben beschrieben.

    Auch die äußere Oberfläche der Düsen unterschied sich zwischen Lieferungen, nach
    Angaben zweier Besitzer in diesem Thread. Eine Mitte Oktober erhaltene Düse wirkte
    glatt, was ihr Besitzer für einen überarbeiteten Grundkörper hielt; ein anderer
    Besitzer beschreibt zwei um Anfang Oktober erhaltene als rau strukturiert. Über das
    Aussehen hinaus sagt keiner, was sich geändert hat, und nichts im Thread deutet auf
    eine Änderung am Stahl oder an dessen Härte hin. Vorläufig: ein einziger Thread.

Beachten Sie, dass die Angemessenheit der Entschädigung umstritten ist. Mindestens ein
Besitzer hat die Rechnung durchgeführt und kam zu dem Ergebnis, dass das angebotene
Guthaben einen deutlich geringeren Aufschlag darstellt als der Aufpreis für gehärtet
gegenüber Standard im Shop des Herstellers selbst und bei anderen Düsenherstellern. Das
ist eine Berechnung aus der Community und keine Angabe des Herstellers, aber es ist
vernünftig, das vor der Annahme einer Option selbst zu prüfen.

### Was kommt

Zwei Ersatzdüsen von anderen Herstellern als Bondtech sind in Arbeit. Keine ist im
Handel, und für keine gibt es einen veröffentlichten Preis.

**E3D.** Die Beteiligung von E3D war spätestens Ende Juli 2026 öffentlich: Ein Besitzer
verlinkte im
[Thread zum Härtungsdebakel der Düsen](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/bondtech-nozzle-hardening-debacle-how-does-this-affect-prusa-indx-orders/)
einen Beitrag vom eigenen Konto von E3D, und andere dort verstanden ihn so, dass
Bondtech nun mit E3D an den Düsen arbeitet. Ende August machte E3D es offiziell: Das
Unternehmen entwickelt eine abrasionsbeständige Variante für den INDX, kann aber noch
keinen Erscheinungstermin nennen. Ein Besitzer gab diese Erklärung im nozzlegate-Thread
wieder, und in einem
[anderen Thread](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/hardened-nozzle/)
weist ein weiterer Besitzer darauf hin, dass Bondtech über dieselbe Zusammenarbeit
berichtet. Auf einer Fachmesse in den USA Ende September sprach ein Besitzer mit einem
Ingenieur von E3D und berichtete Folgendes. Das ist vorläufig — die Notizen eines
einzelnen Besitzers aus einem Gespräch, in einem einzigen Thread, keine veröffentlichte
Spezifikation:

- ein möglicher Zeitrahmen von Januar (vermutlich 2027), nur vorsichtig in Aussicht
  gestellt;
- zunächst 0.4mm- und 0.6mm-High-Flow-CHT-Düsen;
- eine Ganzstahlkonstruktion aus mehreren Stahllegierungen, damit das induktive Heizen
  weiterhin funktioniert, mit einem Heatbreak aus Titan und einer Beschichtung, die der
  Besitzer als „obsidian“ notierte, vermutlich Obxidian von E3D (der Besitzer war
  unsicher, ob sich der Name auf die Beschichtung oder auf die Düse selbst bezog);
- bei Erscheinen gleichzeitig erhältlich bei E3D selbst, bei Prusa und bei Bondtech;
- laut dem Ingenieur kein Problem mit dem Wirbelstrom-Offsetsensor. Der erste Beitrag
  des Besitzers sagte das Gegenteil und wurde noch am selben Tag als Diktierfehler
  korrigiert; wenn Sie diese erste Fassung zitiert sehen, ist es die zurückgenommene.

Derselbe Besitzer berichtet, dass laut Mitarbeitern von E3D Bondtechs eigener
INDX-Vorführdrucker auf der Messe mit der Düse von E3D bestückt war. Trifft das zu,
existiert das Teil in funktionsfähiger Form, ausgeliefert wird es aber noch nicht. Die
zuerst genannten Größen sind ausschließlich High-Flow; eine Variante mit glatter Bohrung
wurde nicht erwähnt.

**Diamant.** Ein Drittanbieter von Diamantdüsen hat eine INDX-kompatible Variante
bestätigt. Bemerkenswert ist, dass der Diamant dotiert wird, damit er für den
Wirbelstrom-Offsetsensor erkennbar bleibt — eine vollständig nichtleitende Spitze wäre für
diesen Sensor unsichtbar, was eine reale konstruktive Randbedingung für jede Ersatzdüse
darstellt. Der Zeitrahmen wurde in Monaten und nicht in Wochen beschrieben, und
Konkreteres ist in den Threads seither nicht aufgetaucht.

!!! note "Zwei getrennte Defekte werden häufig zusammen mit diesem diskutiert"
    Eine Reihe von Düsen wurde bereits verstopft ausgeliefert, und unabhängige Zerlegungen
    fanden Bearbeitungsspäne im Inneren — in einem Fall ein Stahlspan in der Mischkammer,
    in einem anderen Rückstände quer über dem Austrittskanal. Das ist ein Fertigungsfehler,
    kein Verschleiß- oder Härteproblem, und der Hersteller tauscht betroffene Düsen aus.
    Daneben gibt es eine separate, zu klein ausgeführte Bohrung der Filamentführung, die
    das Entladen betrifft; sie ist auf
    [einer eigenen Seite](filament-guide-bore-unload-failure.md) behandelt.

## Verifikation

`reported` (gemeldet) — dies ist das am besten belegte Thema im gesamten Material. Die
beiden Hauptthreads, [nozzlegate communications](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/nozzlegate-communications/)
und [Bondtech nozzle hardening debacle](https://forum.prusa3d.com/forum/prusa-indx-general-discussion-announcements-and-releases/bondtech-nozzle-hardening-debacle-how-does-this-affect-prusa-indx-orders/),
umfassen zusammen mehrere hundert Beiträge von rund fünfzig verschiedenen Teilnehmern, und
beide zitieren den ursprünglichen Marketingtext, das veröffentlichte Eingeständnis des
Herstellers und dessen Entschädigungserklärung direkt.

Stark belegt: die Marketingaussage und ihre Entfernung, die Natur als
Oberflächenbehandlung und der Härtewert, der Messingeinsatz, Existenz und Aufbau des
Entschädigungsangebots sowie die Erklärung über Induktion und Permeabilität — all das
erscheint in den Threads als zitiertes Material des Herstellers und nicht als
Schlussfolgerung von Besitzern. Dasselbe gilt dafür, dass Prusa die Entschädigung für
seine Kit-Bestellungen der ersten Chargen abwickelt, die Gen-2-Upgrade-Hardware
eingeschlossen, zitiert aus Prusas Update vom August an diese Kunden; dass die
Kit-Bestellungen erst nach diesem Update wieder öffneten, in getrennten Versionen für den
CORE One+ und den CORE One+ (Gen 2), ist Prusas eigene Ankündigung.

Ebenfalls aus erster Hand: die Bedeutung der Codes 36121 und 36122, aus Prusas
Hilfeartikeln dazu und der Fehlerliste im Firmware-Quellcode, und das Verhalten der
Einstellung für gehärtete Düsen, aus einer Lesart des Quellcodes von 6.9.2 und 8.0.0 und
von Prusas
[Profilpaket 2.5.19](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff/blob/main/PrusaResearch/2.5.19.ini).
Die Firmware-Belege sind die
[Fehlerliste](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Prusa-Error-Codes/yaml/buddy-error-codes.yaml),
der [Werkzeugwechsler](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/lib/Marlin/Marlin/src/module/prusa/toolchanger_indx.cpp),
die [Standardwerte der Einstellungen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/persistent_stores/store_instances/config_store/defaults.hpp),
die [Prüfungen beim Druckstart](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/feature/compatibility_checks/gcode_compatibility.cpp),
die [Filament-Voreinstellungen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/common/filament_presets.cpp)
mit den [Build-Optionen](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/ProjectOptions.cmake),
die PPS und PPA aus den INDX-Builds heraushalten, gleichermaßen in 6.9.2, 7.0.1 und 8.0.0,
sowie der [Befehl `M865`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v8.0.0/src/marlin_stubs/M865.cpp),
der die Abrasiv-Markierung nur bei einem benutzerdefinierten oder angepassten Filament ändert.
Eine Lesart zeigt, was der Code prüft, nicht, was ein Drucker nachweislich getan hat.

!!! note "Warum hier Härtewerte stehen, andere Zahlen aber nicht"
    Diese Website hält Kalibrierwerte, Temperaturen und Druckeinstellungen zurück, bis ein
    Mensch sie an der Hardware verifiziert hat. Ein Härtewert ist eine andere Art von Zahl:
    Er ist eine veröffentlichte Materialeigenschaft und kein Wert, den jemand in einen
    Slicer oder an einer Bohrmaschine einstellt; ein Irrtum darüber führt also in die Irre,
    statt Hardware zu beschädigen. Der niedrigere Wert ist das vom Hersteller selbst
    veröffentlichte Eingeständnis; der höhere ist die Branchenkonvention, an der Besitzer
    ihn messen, und keine Spezifikation eines ausgelieferten Teils. Beide sind belegt.
    Bitte entfernen Sie sie nicht — ohne sie lässt sich die zentrale Aussage dieser Seite
    nicht überprüfen.

    Die am 30. August ergänzten Angaben zur Standzeit der Düsen fallen unter dieselbe
    Begründung. Eine Verschleißschätzung in Kilogramm je Düse ist kein Wert, den jemand
    irgendwo einstellt; sie ist die veröffentlichte Angabe des Herstellers dazu, wann ein
    Verschleißteil aufgebraucht ist, und sie ist auf die Ankündigung belegt, aus der sie
    stammt.

Schwächer: Der Härtewert, den ein Käufer hätte erwarten „dürfen“, ist eine Konvention der
Community und kein veröffentlichter Standard. Die Rechnung zur Angemessenheit der
Entschädigung ist die Berechnung eines einzelnen Besitzers. Die Gutscheinbedingungen
stammen aus zweiter Hand, von zwei Besitzern in einem einzigen Thread aus E-Mails des
Herstellers wiedergegeben, die Behandlung der Mehrwertsteuer und der Verfall nur von
einem der beiden. Der Zeitplan für die Diamantdüse ist eine Absichtserklärung eines
Drittanbieters. Dass E3D eine INDX-Düse entwickelt, ist in drei Threads belegt, aber
jedes Detail dazu — Zeitrahmen, Größen, Aufbau, Sensorverträglichkeit, Vertriebswege,
die Vorführung am Messestand — beruht auf den Notizen eines einzelnen Besitzers aus
einem Gespräch auf einer Messe. Langsame Lieferungen von Ersatzdüsen bis Anfang Oktober
berichten vier Besitzer in zwei Threads, einer dieser Threads enthält aber auch eine
schnelle Lieferung, und die Gründe des Herstellers für die Verzögerungen gibt jeweils ein
einzelner Besitzer wieder. Der seither schnellere Versand und die veränderte äußere
Oberfläche der Düsen beruhen auf Besitzern in diesem einen späteren Thread. Eine
schnelle Lieferung im Thread zu Ersatzdüsen und eine dreiwöchige im späteren Thread,
beide ohne Bestelldatum, lassen sich weder vor noch nach Anfang Oktober einordnen; die
Versandbestätigung für zwei Größen von Anfang November, in einem Thread zu Prusas Versand,
stammt von einem einzelnen Besitzer und ist ebenfalls undatiert. Die
Bezeichnung „gehärtet“ an gelieferten Ersatzdüsen stammt aus einem einzigen Thread. Dass
sich mit Prusas Guthaben keine INDX-Düsen kaufen ließen, weil Prusas Shop sie nicht
führte, beruht auf drei Besitzern in drei getrennten Threads, nicht auf einer Aussage
von Prusa: für August auf dem Besitzer vom August, für Mitte Oktober auf zwei Besitzern.
Die Erwartung, dass Prusa sie später führen wird, stammt von einem einzelnen Besitzer
und nicht erkennbar von Prusa; die Gültigkeitsfrist von Prusas Gutschein ist dessen
Wiedergabe. Dass sich das Guthaben nicht beim US-Händler von Prusa einlösen lasse, ist
die vorsichtig geäußerte Annahme eines einzelnen Besitzers. Dass Prusas Gutschein keine
Versandkosten deckte und, nach der Lesart dieses Besitzers, nicht zu einem Mindestwert
für kostenlosen Versand zählte, ist der Bericht eines einzelnen Besitzers über eine
einzige Bestellung. Dass die kostenlose Gen-2-Hardware nur den Frühjahrsbestellungen
galt, ist die Wiedergabe einer privaten Antwort von Prusas Support durch einen anderen
Besitzer, und dass neue Bestellungen diese Hardware enthalten, ist dessen eigene
Beobachtung; dass sich der INDX mit oder ohne das Upgrade bestellen ließ, ist der
Beitrag eines weiteren Besitzers vom August.

Wo die Quellen sich widersprechen: Besitzer sind sich deutlich uneins darüber, ob die
Entschädigung angemessen ist und wie groß die praktische Auswirkung der Härte für jemanden
tatsächlich ist, der wenig Abrasives druckt. Beide Positionen werden in den Threads in
gutem Glauben vertreten. Diese Seite bezieht in der kommerziellen Frage bewusst keine
Position — nur in der technischen Tatsache, dass diese Düsen nicht im herkömmlichen Sinne
gehärtet sind.

## Verwandte Seiten

- [Zu kleine Bohrung der Filamentführung](filament-guide-bore-unload-failure.md)
- [Wen Sie kontaktieren](support-and-warranty-path.md) — der Weg für Ansprüche und Rückgaben
- [Werkzeug-Offset-Kalibrierung](offset-sensor-board-failure.md) — warum die
  Leitfähigkeit der Düse für den Sensor wichtig ist
