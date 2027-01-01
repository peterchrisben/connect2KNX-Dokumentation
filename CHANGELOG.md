# Changelog

## Version 1.5

### Build 272 (02.01.2027)

#### Geändert (connect2KNX Device)
- **Werte gleich nach „Änderungen übernehmen“:** Das Device vergleicht jetzt jede Zeile mit dem, was zuletzt auf dem Bus war. Was im Gerät anders steht oder noch nie auf dem Bus war, wird einmal gesendet; stimmt alles überein, geht kein Telegramm raus. Bisher blieb „Wert“ bei einem neuen Device auf „Nie“, bis sich am Gerät etwas änderte.
- Werte, die einem KNX-Gerät gehören (KNX → Symcon), werden bei einem Unterschied abgefragt. Auslöser, Szenen und Stopp werden nie von selbst gesendet.
- „Nach einem Neustart von Symcon“ gilt nur noch für den Neustart. Bisher galt die Einstellung auch nach geänderten Einstellungen.
- Derselbe Vergleich läuft nach einem Modul-Update, auch nach diesem: Werte, die noch nie auf dem Bus waren, gehen dabei einmal raus.

#### Behoben (connect2KNX Group Address)
- Nach einer neuen Adresse oder einem anderen Datentyp zählt der alte „Wert“ nicht mehr als Wert der neuen Adresse, auch nicht beim Speichern einer Szene.

### Build 271 (01.01.2027)

#### Behoben (connect2KNX Device)
- **Formular öffnet wieder schneller:** Seit „Auswahl und Standard“ (Build 262) las es die Variablen des Geräts für jede Zeile mehrfach neu ein und hielt viele unsichtbare Felder bereit. Jetzt einmal je Formular, und nur so viele Felder wie nötig. Auf dem Bus ändert sich nichts.
- **Weniger Arbeit im Betrieb:** Auch bei jeder Wertänderung wurden die Variablen des Geräts für jede verbundene Zeile neu gelesen. Jetzt nur einmal.

#### Behoben (connect2KNX Address Book, Fenster „Gruppenadresse wählen“)
- Nach einer neuen Suche ist keine Zeile mehr markiert. Bisher blieb eine Zeile grau, und ein Klick auf sie bewirkte nichts.

### Build 270 (01.01.2027)

#### Behoben (alle Module mit „Name dieser Instanz“)
- **Ein neuer Name zählt als Änderung:** Beim Eintippen erscheint jetzt der Balken „Änderungen übernehmen“, wie bei jeder anderen Einstellung. Der Name gilt zusammen mit allem anderen, beim Verwerfen bleibt der alte.
- Das Feld ändert sich beim Tippen nicht mehr von selbst: Ein Leerzeichen am Ende verschwindet nicht, und ein geleertes Feld bleibt leer. Wird es leer übernommen, bleibt der bisherige Name.

### Build 269 (01.01.2027)

#### Geändert (connect2KNX Address Book)
- Die Bereiche sind durchnummeriert, „Für die ETS exportieren“ steht am Ende.

#### Geändert (connect2KNX Presence)
- Zeiten unter einer Minute stehen überall in Sekunden, z. B. „15 s“ statt „0:15 min“.

### Build 268 (01.01.2027)

#### Neu (connect2KNX Presence)
- **Was dieser Melder macht:** Der Überblick zeigt in einer Tabelle, was der eingestellte Melder tut, z. B. „Keine Bewegung innerhalb 5:00 min (Nachlauf) → Spots AUS“. Mit den eigenen Namen und Zeiten, und nur was benutzt wird.

#### Geändert (connect2KNX Address Book)
- „Instanzen finden“: Die Spalte „Name“ ist breiter.

#### Dokumentation (connect2KNX Presence)
- Licht von Hand geschaltet: genauer beschrieben, was ohne Taster-Eingang gilt.

### Build 267 (01.01.2027)

#### Neu (connect2KNX Address Book)
- **Instanzen finden:** Ein eigener Bereich listet alle Instanzen von connect2KNX auf, mit Art, Ort im Objektbaum, Gruppenadressen und ID. Per Schalter kommen die KNX-Instanzen von Symcon dazu. Suche nach Name, Ort, Adresse oder ID, Öffnen per Knopf.

#### Neu (alle Module mit Adressfeldern)
- **„Ins Adressbuch …“ direkt am Feld:** Fehlt eine eingetragene Adresse im Adressbuch, lässt sie sich dort mit einem Klick anlegen. Name und Datentyp sind schon ausgefüllt, eine Beschreibung ist optional.
- „Auswählen“ beginnt mit der Adresse aus dem Feld, wenn sie im Adressbuch fehlt.

#### Geändert (alle Module mit Adressfeldern)
- Der Namensvorschlag für neue Adressen ist überall derselbe, am Feld wie unter „Fehlende Adressen“, und folgt der Vorgabe im Adressbuch.

#### Geändert (connect2KNX Clock)
- „Zeit anfordern“ steht jetzt auch im Adressbuch mit 1.017, wie am Feld. Bisher stand dort 1.001.

### Build 266 (01.01.2027)

#### Behoben (connect2KNX Group Address)
- In Build 265 wurde das Modul nicht geladen. Im Device und in Appliance kam dadurch beim Übernehmen und bei Telegrammen der Fehler „Call to undefined function C2KGA_Setup()“ oder „C2KGA_Show()“.

### Build 265 (01.01.2027)

#### Geändert (alle Module)
- **Name dieser Instanz:** Ein neuer Name gilt jetzt erst mit „Änderungen übernehmen“, wie alles andere im Formular. Mit „Änderungen verwerfen“ bleibt der alte. Das gilt auch für Namen aus dem Adressbuch. Vorschläge suchen trotzdem gleich nach dem neuen Namen.

#### Geändert (connect2KNX Device)
- **Auswahl:** Die neue Spalte „Funktion“ sagt in wenigen Worten, wofür eine Variable da ist, z. B. „Per Taster fahren – hoch und runter mit dem Jalousie-Taster“. Die Variable steht am Ende, mit ihrer ID.
- **Alle Variablen und Feintuning:** Jede Zeile hat ihre Nummer, auch wenn sie nicht ausgewählt ist, und die Liste ist danach sortiert. Die Spalte heißt jetzt „Schnell einr. #“.
- **Standard:** Es steht dabei, ob schon gespeichert ist oder ob noch „Änderungen übernehmen“ fehlt.
- Ändert sich nur die Reihenfolge der Liste, geht dafür nichts auf den Bus.

### Build 264 (01.01.2027)

#### Geändert (connect2KNX Address Book, Device)
- Standards für „Schnell einrichten“: Überall steht jetzt auch die Uhrzeit, zu der gespeichert wurde.

### Build 263 (01.01.2027)

#### Neu (connect2KNX Device)
- **Nummern:** Jede Variable hat eine feste Nummer, überall dieselbe: in der Auswahl, an der Überschrift unter „Schnell einrichten“ und in der Liste. Die Auswahl ist in derselben Reihenfolge und nennt Überschrift und Adressfelder mit denselben Worten. Lücken zeigen, dass es noch mehr gibt.
- **Standard woanders geändert:** Vorhandene Devices zeigen es oben unter „Schnell einrichten“ an, mit den Variablen, um die es geht. „Dieses Device an den Standard anpassen“ oder „So lassen“. Von selbst ändert sich nichts.

#### Geändert (connect2KNX Device)
- Unter „Auswahl und Standard“ steht, ob das Device dem Standard entspricht oder davon abweicht. Knöpfe gibt es nur, wenn sie etwas tun: „Standard durch dieses Device ersetzen“ und „Dieses Device an den Standard anpassen“.
- Beim Anpassen bleibt alles mit Gruppenadresse oben stehen.
- Die Spalte „oben“ heißt jetzt „Schnell einrichten“ und nennt die Nummer.

#### Geändert (alle Module)
- Das Adressbuch steht mit seinem eigenen Namen und der Nummer da, z. B. »KNX-Adressbuch« (12345).

#### Behoben (connect2KNX Device)
- Dieselbe Gruppenadresse zweimal bei einer Variable, z. B. bei „Schalten“ und „Rückmeldung“: Jetzt gibt es einen Hinweis an beiden Feldern. Bei verschiedenen Datentypen wird sie nicht übernommen, bisher meldete das erst der Überblick.

### Build 262 (01.01.2027)

#### Neu (connect2KNX Device)
- **„Schnell einrichten“ selbst zusammenstellen, mit jedem Gerät:** Unter „Auswahl und Standard“ hat jede Variable einen Haken. Anhaken, und ihre Adressfelder erscheinen sofort oben. Was das Modul des Geräts vorschlägt, ist schon angehakt.
- **Als Standard speichern:** Ein Device einmal fertig einrichten, und jedes neue Device mit dem gleichen Gerät zeigt dieselben Felder, mit Datentypen und Einstellungen aus dem Zahnrad. Nur die Gruppenadressen fehlen noch. Der Standard gilt je Modul und Geräteart.
- „Standard übernehmen“ holt ihn in ein vorhandenes Device. Gruppenadressen, ihre Datentypen und ihre Richtung bleiben.
- Spalte „oben“ in der Liste: ✓ = steht auch unter „Schnell einrichten“.

#### Neu (connect2KNX Address Book)
- Bereich „Standards für „Schnell einrichten““: zeigt alle gespeicherten Standards, einzeln löschbar.

#### Geändert (connect2KNX Device)
- Die Liste heißt jetzt „Alle Variablen und Feintuning“ und ist zugeklappt, sobald oben etwas steht.
- In vorhandenen Devices stehen Variablen mit Gruppenadresse jetzt von selbst auch oben. Auf dem Bus ändert sich nichts.

### Build 261 (01.01.2027)

#### Neu (connect2KNX Device)
- **„Schnell einrichten“ bei Antrieben:** dazu kommen Lamellen, Beschattung und Automatik mit Rückmeldung und unter „Zur Anzeige“ „Fährt gerade“, „Geschlossen“ und „Störung“.
- Lamellen gibt es in beiden Zählweisen. Zählt das Modul 0 % = zu, dreht connect2KNX den Wert auf dem Bus um, wie bei der Position.
- Gezeigt wird nur, was der Antrieb hat und sein Modul nennt. AUF/AB, Stopp und Position bleiben, wie sie sind.

#### Dokumentation
- SCHNITTSTELLE.md: Tabelle für Antriebe, Klarstellungen zu „nichts gewählt“ und zur Wiedergabe.

### Build 260 (31.12.2026)

#### Neu (connect2KNX Device)
- **„Schnell einrichten“ beim Musik-Player:** Ganz oben steht jetzt die Lautstärke, zuerst „wie Licht dimmen, lang drücken“.
- **Je Taste eine Gruppenadresse:** Play, Pause, Stopp, nächster und voriger Titel. Bisher ging das nur im Zahnrad unter „Feste Werte“. Bereits dort eingetragene Tasten stehen jetzt auch oben.
- **Stumm, Favorit und Quelle** mit Rückmeldung.
- Einzelne Tasten, Stumm, Favorit und Quelle erscheinen, sobald das Modul des Players sie nennt.

#### Geändert (connect2KNX Device)
- „Play/Pause/Stopp“ heißt jetzt „alle Befehle auf einer Adresse“ und steht zusammen mit den Tasten unter „Wiedergabe“.
- „Vorgeben“ heißt jetzt „in % setzen“, „in kW setzen“, „in °C setzen“, je nach Gerät.

#### Dokumentation
- SCHNITTSTELLE.md: Kapitel „Musik-Player“, Klarstellungen zu `values` und `active_phases` nach den ersten Rückmeldungen.

### Build 259 (31.12.2026)

#### Behoben (connect2KNX Device)
- **Hilfe in „Schnell einrichten“:** Bei einer Wallbox stand die Erklärung zu Jalousie-Tastern, solange noch keine Adresse gespeichert war. Jetzt richtet sich die Hilfe immer nach dem gewählten Gerät, auch wenn man im offenen Formular ein anderes wählt.

#### Neu (connect2KNX Device)
- Die Hilfe erklärt „Wählen“ (welche Zahl was bedeutet) und beim Musik-Player „lauter/leiser“.

### Build 258 (31.12.2026)

#### Neu (connect2KNX Device)
- **„Schnell einrichten“ für Wallboxen und Klimaanlagen.** Wallbox: Laden erlaubt, Soll-Ladeleistung, Soll-Ladestrom, Lademodus, Phasenwahl, Ladelimit. Klimaanlage: Ein/Aus, Betriebsart, Solltemperatur, Lüfterstufe, Lamellen, Sonderbetrieb. Jeweils zum Steuern und als Rückmeldung.
- **„Zur Anzeige“:** darunter stehen die Werte, die das Gerät nur meldet, z. B. Fahrzeug verbunden, Aktuelle Ladeleistung, Zählerstand oder Raumtemperatur.
- Gezeigt wird nur, was das Gerät hat. Dafür muss sein Modul die neuen Rollen nennen. Bis dahin ändert sich nichts.

#### Geändert (connect2KNX Device)
- Beim Musik-Player heißt „Fürs Display“ jetzt „Zur Anzeige“.
- Die Hilfe in „Schnell einrichten“ erklärt nur noch, was es bei diesem Gerät gibt.

### Build 257 (31.12.2026)

#### Entfernt (connect2KNX Device)
- Abschnitt 4 „Als EIN/AUS melden“ aus Build 256 gibt es im Device nicht mehr. Ein Device verbindet Werte mit dem Bus, wie sie sind. Aus einer Zahl mehrere Meldungen zu machen, gehört in ein eigenes Modul. Wer den Abschnitt schon ausprobiert hat: Die Adressen daraus und ihre Group Addresses verschwinden beim nächsten Übernehmen, archivierte bleiben stehen.

### Build 256 (31.12.2026)

#### Neu (connect2KNX Device)
- **Als EIN/AUS melden:** neuer Abschnitt 4 im Zahnrad, bei allen Zahlen, auch nur lesbaren. Eine Variable meldet auf bis zu 8 Gruppenadressen EIN oder AUS. Beispiel: Ein Fenstergriff mit drei Zuständen wird zu zwei Kontakten für einen Jalousieaktor (geschlossen 0/0, gekippt 0/1, offen 1/1).
- **Zustände** werden je Adresse mit Schaltern gewählt. Die Tabelle „Das geht auf den Bus“ zeigt sofort, was bei welchem Zustand rausgeht.
- **Messwerte** haben „EIN ab“, „AUS bis“, „EIN nach“, „AUS nach“ und „Bei EIN senden“ wie die Schwellwerte der Weather Station. Beispiel: Trockner läuft, solange er mehr als 10 W braucht.
- **Name der Group Address:** für jede dieser Adressen im Zahnrad einstellbar, mit „Name der Gruppenadresse übernehmen“.

#### Geändert (connect2KNX Group Address, Variable)
- Bei EIN/AUS steht in der Visualisierung jetzt „Ein“ und „Aus“ statt „An“ und „Aus“, wie überall sonst.

### Build 255 (30.12.2026)

#### Neu (connect2KNX Presence)
- Abschnitt 6, „Von Hand eingeschaltet“: dritte Auswahl **„schaltet nach einer festen Zeit aus“**, 10 Sekunden bis 4 Stunden ab dem Einschalten. Ist dann noch jemand da, geht das Licht nach dem Nachlauf aus.

### Build 254 (30.12.2026)

#### Geändert (connect2KNX Presence)
- **Abgleich mit dem Bus:** Presence sendet Leseanfragen nur noch nach dem Speichern, einem Start oder einem Update, je Gruppenadresse einmal. Bisher fragte es den Status der Leuchten auch dann ab, wenn eine Rückmeldung nicht zum eigenen Befehl passte. Jetzt wartet es kurz auf eine neue Meldung.
- **Kommt keine Antwort,** bleibt der letzte bekannte Zustand. Bisher galten Rollläden, Helligkeit und die Einträge aus Abschnitt 5 nach dem Speichern als unbekannt, bis eine Antwort kam.
- Die Doku hat dazu einen eigenen Abschnitt, die Hilfe im Formular einen kurzen Satz.

#### Geändert (connect2KNX Presence, Device, Variable)
- Fragt das Modul von selbst ab, steht oben im Formular jetzt „Abgleich (Leseanfrage)“. Per Knopf ausgelöst heißt es weiter „Leseanfrage“.

### Build 253 (30.12.2026)

#### Achtung (connect2KNX Presence)
- Abschnitt 5: Die Auswahl „erst, wenn das vorbei ist“ gibt es nicht mehr. Wer sie benutzt hat, bekommt „nach letzter Bewegung“: Das Licht geht dann nach dem Nachlauf aus, auch wenn z. B. der Fernseher noch läuft. Auch „Später alles ausschalten“ und „Bei genug Tageslicht ausschalten“ warten nicht mehr darauf.

#### Neu (connect2KNX Presence)
- **Licht ausschalten nach fester Zeit:** In Abschnitt 5 lässt sich je Eintrag einstellen, dass Licht, das schon an ist, nach 0 bis 300 Sekunden ausgeht, bei 0 sofort. Von Hand eingeschaltetes Licht bleibt an.
- Die Spalte „Info“ im Objektbaum zeigt alle Melder mit ihrer Gruppenadresse, dahinter die Leuchte bzw. die Anzahl der Leuchten.

#### Neu (connect2KNX Presence, Weather Station, Aktoren, Variable, Scene Actuator)
- **Name der Gruppenadresse übernehmen:** Knopf neben dem Namen. Er setzt den Namen aus dem Adressbuch ein. Zu sehen ist er nur, wenn die eingetragene Adresse dort einen Namen hat.

#### Behoben (alle Module mit Auswahl einer Variable oder Instanz)
- Leert man die Auswahl einer Variable oder Instanz mit dem Papierkorb, zählt sie jetzt als leer. Bisher kam in Presence das Feld für die Gruppenadresse nicht zurück, und andere Module meldeten „#1 ist keine Variable“. Schon gespeicherte Einträge sind damit in Ordnung.

### Build 252 (30.12.2026)

#### Behoben (alle Module)
- Traf ein Modul-Update genau in die Verarbeitung eines Werts, konnte ein „Fatal error“ (json_decode) im Log stehen. Das wird jetzt abgefangen. Einzelne Warnungen „InstanceInterface is not available“ sind beim Update weiter möglich und harmlos.

### Build 251 (30.12.2026)

#### Neu (connect2KNX Appliance, Address Book)
- **Hilfe zu diesem Abschnitt:** am Ende jedes Abschnitts, mit Knopf zur passenden Stelle der Doku. Damit haben alle Module diese Hilfe.

#### Geändert (connect2KNX Appliance)
- Die langen Erklärungen über den Tabellen entfallen.
- „Nicht ausgeführte Befehle ins Symcon-Log schreiben“ erscheint nur, wenn sich ein Wert mit Gruppenadresse vom Bus steuern lässt.
- Im Zahnrad heißt der Rahmen „Erklärung“ jetzt „Hilfe zu diesem Wert“ und hat einen Knopf in die Doku.

#### Geändert (connect2KNX Address Book)
- Die verschiedenen Kästen mit Erklärungen und Anleitungen sind in der Hilfe des jeweiligen Abschnitts zusammengefasst.
- Namen für neue Gruppenadressen: Die Beispiele sind gleich sichtbar.

### Build 250 (30.12.2026)

#### Neu (connect2KNX Scene, Scene Actuator)
- **Hilfe zu diesem Abschnitt:** am Ende jedes Abschnitts, mit Knopf zur passenden Stelle der Doku. Die langen Erklärungen in den Formularen entfallen.
- Scene Actuator: Die Szenen-Adresse hat ein ✕ zum Leeren.

#### Geändert (connect2KNX Scene)
- Zu welchem Szenen-Aktor die Szene gehört, steht jetzt gleich unter dem Namen statt unten in „Erweitert“.
- „Speichern vom Bus erlauben“ heißt jetzt „Speichern per Taster benutzen“. Die Einstellung bleibt, wie sie ist.
- Der Hinweis, dass vom Bus nichts ankommt, erscheint in Abschnitt 2 nur, wenn der Schalter an ist.

### Build 249 (30.12.2026)

#### Neu (connect2KNX Clock)
- **Hilfe zu diesem Abschnitt:** am Ende jedes Abschnitts, mit einer kurzen Erklärung je Feld und Knopf zur passenden Stelle der Doku.
- Jedes Adressfeld hat ein ✕ zum Leeren.

#### Geändert (connect2KNX Clock)
- Die langen Erklärungen zwischen den Feldern entfallen, die Schalter sind kürzer beschriftet. Am Verhalten ändert sich nichts.

#### Geändert (connect2KNX Presence)
- „Leuchten, die schon an sind“ steht jetzt in einer Zeile mit „Bei Bewegung“ und „Nach dem Nachlauf“.
- Das Feld ist ausgeblendet, wenn nur KNX-Szenen laufen. Dort hat es keine Wirkung.

### Build 248 (30.12.2026)

#### Neu (connect2KNX Presence)
- **Nur Rollläden:** In Abschnitt 4 lässt sich bei „Helligkeit kommt von“ jetzt „nur Rollläden“ wählen. Das Licht geht nur an, wenn alle eingetragenen zu sind. Eine Helligkeit ist dafür nicht nötig.

#### Geändert (connect2KNX Presence)
- Bei „nicht benutzt, immer einschalten“ werden eingetragene Rollläden nicht mehr abgefragt. Sie waren dort schon bisher ohne Wirkung.

### Build 247 (30.12.2026)

#### Neu (connect2KNX Variable)
- **Hilfe zu diesem Abschnitt:** am Ende jedes Abschnitts, mit einer kurzen Erklärung je Feld und Knopf zur passenden Stelle der Doku.

#### Geändert (connect2KNX Variable)
- Die langen Erklärungen zwischen den Feldern entfallen. Unter dem Datentyp bleibt die kurze Warnung, dass Ändern die Gruppenadressen leert.
- Eingeblendet wird nur, was mit Datentyp und Richtung auch wirkt. Die Status-Adresse gibt es bei „in beide Richtungen“. Steht bei „nur Gerät → KNX“ schon eine drin, bleibt sie sichtbar und wirkt weiter.
- Der letzte Abschnitt nennt in der Überschrift nur, was es darin gibt, z. B. „Erweitert: Umrechnung“ bei „nur KNX → Gerät“.

#### Behoben (connect2KNX Variable)
- Bei „nur KNX → Gerät“ konnte eine alte Status-Adresse, die nichts bewirkt, trotzdem einen Fehler melden.
- Leerte ein anderer Datentyp die Status-Adresse, verlangte der Überblick nach dem Übernehmen weiter eine.

### Build 246 (30.12.2026)

#### Geändert (Switch Dim, RGBW und Tunable White Actuator)
- **Treppenlicht mit Schalter:** Der Abschnitt ist jetzt aufgebaut wie Sperre, Nachtbetrieb, Störmeldung und Zähler: oben „Treppenlicht benutzen“, darunter die Gruppenadresse und die Einstellungen.

#### Achtung (Switch Dim, RGBW und Tunable White Actuator)
- **Wer das Treppenlicht schon benutzt, muss den Schalter einmal einschalten.** Bis dahin bewirkt es nichts, auch nicht über „Hört auch auf“. Adresse und Einstellungen bleiben erhalten, der Überblick weist darauf hin.

### Build 245 (30.12.2026)

#### Neu (connect2KNX RGBW Actuator, Tunable White Actuator)
- **Hilfe zu diesem Abschnitt:** wie beim Schalt-/Dimmaktor, am Ende jedes Abschnitts, mit Knopf zur passenden Stelle der Doku.

#### Geändert (connect2KNX RGBW Actuator, Tunable White Actuator)
- Die langen Erklärungen zwischen den Feldern entfallen.
- Eingeblendet wird nur, was wirkt: Leuchtdauer und Warnung erst mit einer Adresse beim Treppenlicht, jede Dimmzeit nur, wenn sich dieser Wert per Taster dimmen lässt, die Einstellungen zur Lampe nur mit der passenden Lampen-Variable.
- Tunable White: Mit Dim2Warm entfallen die Felder, die dann nichts bewirken. „Helligkeit über die Farbtemperatur“ gibt es nur, wenn Kaltweiß und Warmweiß als Kanäle benutzt werden.
- Am Verhalten ändert sich nichts, eingestellte Werte bleiben gemerkt.

### Build 244 (30.12.2026)

#### Neu (connect2KNX Switch Dim Actuator)
- **Hilfe zu diesem Abschnitt:** Am Ende jedes Abschnitts steht ein zugeklappter Kasten mit einer kurzen Erklärung je Feld, mit Knopf zur passenden Stelle der Doku.

#### Geändert (connect2KNX Switch Dim Actuator)
- Die langen Erklärungen zwischen den Feldern entfallen.
- Eingeblendet wird nur, was wirkt: Leuchtdauer und Warnung erst mit einer Adresse beim Treppenlicht, Warnzeit und Warnhelligkeit nur mit „Vor dem Ausschalten warnen“, „Dimmwert melden“ nur mit „Status Dimmwert“, „Höchstwert Lampe“ nur mit einer Lampe. Eingestellte Werte bleiben gemerkt.

#### Achtung (connect2KNX Switch Dim Actuator)
- **Schaltaktor:** Die „Übergangszeit“ gibt es hier nicht mehr, er schaltet immer sofort. Bisher ging das Licht erst nach dieser Zeit aus. Wer das braucht, nimmt „AUS verzögern um“.

#### Geändert (alle Module)
- Adressfelder stehen enger untereinander. Ausgeblendete Hinweise darunter nahmen bisher Platz weg.

### Build 243 (30.12.2026)

#### Neu (connect2KNX Device)
- **Schnell einrichten:** Bei Geräten mit connect2KNX-Schnittstelle stehen über der Liste jetzt Funktionen statt Variablen, z. B. „AUF/AB, lang drücken“, „Stopp, kurz drücken“ oder „Titel“, je mit Feld und Auswahl aus dem Adressbuch. Die Gruppenadresse landet von selbst in der richtigen Zeile, und die Zeile wird aktiv. Gibt es für Antriebe (Markise, Rollladen, Fenster) und Musik-Player.
- **Spalte „wofür“:** zeigt bei Geräten mit Schnittstelle, was man am Bus mit einer Variable macht.
- Geräte ohne Schnittstelle sehen aus wie bisher.

#### Geändert (alle Module)
- Beim Hinweis „wird bereits verwendet“ entfällt der Satz „Empfohlen ist eine eigene Gruppenadresse je Funktion“. Die Stellen stehen weiter da.

### Build 242 (29.12.2026)

#### Neu (connect2KNX Weather Station)
- **„Eigene Messwerte“ und „Schwellwerte“ mit Zahnrad:** Jede Zeile hat ihr eigenes Fenster, in dem alle Felder untereinander stehen. Gruppenadressen lassen sich dort aus dem Adressbuch auswählen, mit Name daneben, Prüfung des Datentyps und ✕ zum Leeren.
- Ein eigener Messwert steht gleich bei den Schwellwerten zur Wahl, ohne vorher zu übernehmen. Wird er umbenannt, folgen die Schwellwerte, die ihn benutzen.

#### Geändert (connect2KNX Weather Station)
- Ein anderer Datentyp bei einem eigenen Messwert leert die Gruppenadresse, wenn der Wert damit anders auf den Bus käme.
- Vorhandene Einträge bleiben erhalten.

### Build 241 (29.12.2026)

#### Neu (connect2KNX Weather Station)
- **Hilfe zu diesem Abschnitt:** Am Ende jedes Abschnitts steht ein zugeklappter Kasten mit einer kurzen Erklärung je Feld, mit Knopf zur passenden Stelle der Doku.
- Jedes Adressfeld hat ein ✕ zum Leeren.

#### Geändert (connect2KNX Weather Station)
- Die langen Erklärungen zwischen den Feldern entfallen.
- Eingeblendet wird nur, was wirkt: der Abstand für „In Betrieb“ erst mit einer Adresse dafür, „Quelle liefert“ erst mit einer Quelle, die Grenzen für Tag/Nacht erst mit einer Adresse dafür. Eingestellte Werte bleiben gemerkt.

#### Dokumentation
- Weather Station: gleiche Überschriften wie im Formular.

### Build 240 (29.12.2026)

#### Behoben (alle Module direkt am KNX-Gateway)
- **Tausende Meldungen beim Modul-Update** („InstanceInterface is not available“): Wollte eine Instanz genau in dem Moment senden, in dem Symcon die Module neu lädt, wiederholte sich der Versuch jede Millisekunde, bis sie wieder da war. Jetzt wird das Senden nur noch einmal angestoßen. Kommt der Anstoß nicht durch, holt ihn ein langsamer Timer nach etwa drei Sekunden nach. An den Telegrammen selbst ändert sich nichts.

### Build 239 (29.12.2026)

#### Neu (connect2KNX Device)
- **Hilfe zu diesem Abschnitt:** Am Ende jedes Bereichs und jedes Abschnitts im Zahnrad steht ein zugeklappter Kasten mit einer kurzen Erklärung je Feld. Der Knopf „In der Doku lesen“ öffnet die passende Stelle der Dokumentation.

#### Geändert (connect2KNX Device)
- Die langen Erklärungen zwischen den Feldern entfallen. Unter dem Datentyp bleibt die kurze Warnung, dass Ändern die Gruppenadressen leert.
- Im Zahnrad stehen nur noch die Abschnitte, die es bei der Variable gibt. Bisher standen auch unmögliche da, mit einem Satz, warum es nicht geht. Der steht jetzt in der Hilfe von Abschnitt 1.
- Unter den Test-Knöpfen steht nur noch etwas, wenn einer ausgegraut ist.

#### Dokumentation
- Device: gleiche Überschriften wie im Formular, je Abschnitt eine eigene Stelle.

### Build 238 (29.12.2026)

#### Geändert (alle Module)
- **Zustände besser erkennbar:** In allen Texten der Formulare und in der Dokumentation stehen Zustände jetzt groß geschrieben, z. B. EIN und AUS. Bisher ging „Ein“ im Satz leicht unter. Eingestellte Werte, Gruppenadressen und Variablen bleiben, wie sie sind.
- Namensvorschläge für neue Gruppenadressen enden entsprechend auf „Status EIN/AUS“. Vorhandene Namen ändern sich nicht.

#### Geändert (connect2KNX Presence)
- Hilfe zu „Licht von Hand geschaltet“: Was bei EIN und was bei AUS passiert, steht jetzt in eigenen Zeilen.

#### Behoben (connect2KNX Device)
- Die Liste, der Überblick und die Zeile ganz oben zählten verbundene Variablen unterschiedlich. Jetzt nennen alle dieselbe Zahl, dazu wie viele zurzeit nicht im Gerät sind.

### Build 237 (29.12.2026)

#### Behoben (connect2KNX Device)
- War eine Variable im Gerät abgewählt, stand im Überblick ein roter Hinweis, ihre Group Address werde nicht mehr benutzt und sei archiviert, mit einem Knopf zum Löschen. Beides stimmte nicht.
- Ein offenes Formular zeigte weiter „zurzeit nicht im Gerät“, auch wenn die Variable schon wieder da war. Jetzt aktualisiert es sich von selbst. Noch nicht übernommene Änderungen an der Liste bleiben dabei stehen.

### Build 236 (29.12.2026)

#### Geändert (connect2KNX Device)
- **Variable im Gerät abgewählt:** Das ist kein Fehler mehr. Die Zeile zeigt „zurzeit nicht im Gerät“, Gruppenadressen und Group Addresses bleiben erhalten.
- **Variable wieder ausgewählt:** Das Device erkennt sie am Ident, auch mit neuer ID, und arbeitet nach etwa drei Sekunden von selbst weiter. Das Formular muss dafür nicht mehr geöffnet werden.
- Passt der Datentyp nicht mehr zur neuen Variable, bleibt die Zeile gesperrt, mit einem Hinweis im Überblick.

### Build 235 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Gruppenadresse oder Variable:** Ist eines gültig ausgefüllt, verschwindet das andere Feld. Gespeichert wird nur eins von beiden.
- **Hinweise nennen den Abschnitt,** in dem etwas fehlt, und der Abschnitt trägt ein ⚠.

#### Geändert (connect2KNX Presence)
- Eingeblendet wird nur noch, was mit der aktuellen Auswahl auch wirkt. Abgeschaltete Funktionen heißen überall „nicht benutzt“, und ausgeblendete Werte wirken nicht im Hintergrund weiter.
- „Leuchten, die schon an sind“ steht jetzt in Abschnitt 3.
- Beim Taster-Eingang steht der Hinweis zur eigenen Adresse direkt unter dem Adressfeld.

#### Behoben (connect2KNX Presence)
- Wiederholt ein anderes System kurz nach dem Einschalten dasselbe Ein auf der Schalt-Adresse, galt die Leuchte als von anderer Stelle eingeschaltet und blieb nach dem Nachlauf an.

### Build 234 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Hilfe zu diesem Abschnitt:** Am Ende jedes Abschnitts steht ein zugeklappter Kasten mit einer kurzen Erklärung je Feld. Der Knopf „In der Doku lesen“ öffnet die passende Stelle der Dokumentation.

#### Geändert (connect2KNX Presence)
- Die langen Erklärungen zwischen den Feldern entfallen, das Formular ist übersichtlicher.

#### Dokumentation
- Presence: Für jeden Abschnitt des Formulars gibt es jetzt eine eigene Überschrift.

### Build 233 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Von Hand erkennen:** „gar nicht“ (Vorgabe), „über einen Taster-Eingang“ mit eigener Adresse oder „über den Status der Leuchten“ (wie bisher).
- **Leuchten, die schon an sind:** Was jemand anderes eingeschaltet hat, z. B. die Abendbeleuchtung, wird nicht mehr angefasst (einstellbar).
- **Später alles ausschalten** (optional): nach längerer Zeit ohne Bewegung auch andere Leuchten ausschalten.

#### Geändert (connect2KNX Presence)
- „Von Hand ausgeschaltet“: Statt sofort bei der nächsten Bewegung schaltet das Licht jetzt nach einer kurzen Pause wieder automatisch, Vorgabe 10 Sekunden.

#### Behoben (connect2KNX Presence)
- Leuchten, die eine Zeitschaltung oder Szene eingeschaltet hatte, gingen nach dem Nachlauf aus, weil jede Änderung am Status als „von Hand“ galt.

### Build 232 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Zahnrad mit Adressbuch** für Melder, Rollläden und „Nicht einschalten, solange …“: Gruppenadresse mit „Auswählen“, darunter die Variable. Das Feld für die KNX-Instanz entfällt, dafür wird die Variable darunter gewählt.
- **„Nachlaufzeit startet“ je Melder:** „bei jedem Ein“ (Vorgabe) oder „erst beim Aus“. Alle Melder zusammen wirken weiter wie einer.
- **Hinweise zu Meldern** im Formular und in der Doku.
- **Bei genug Tageslicht ausschalten** (optional, ab Werk aus), mit eigener Schwelle und Wartezeit.

#### Geändert (connect2KNX Presence)
- **Nachlaufzeit in Sekunden** statt Minuten, daneben steht die Zeit als „3:20 min“. In der App in 10-Sekunden-Schritten.
- Texte im Zahnrad der Leuchte und bei „Licht von Hand geschaltet“ klarer.

#### Behoben (connect2KNX Presence)
- Eine voreingestellte Nachlaufzeit außerhalb des erlaubten Bereichs wurde ohne Hinweis angepasst. Jetzt wird das rot gemeldet.

#### Achtung
- Die Nachlaufzeit einmal neu eintragen. Wer Melder über das Feld „KNX-Instanz“ eingetragen hatte, wählt dort jetzt die Variable.

### Build 231 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Eigener Abschnitt „Was passiert“:** Je Leuchte steht dort, was bei Bewegung und nach dem Nachlauf geschieht (ein, aus, Dimmwert, bleibt), ganz ohne Tageszeiten. Auch eine KNX-Szene lässt sich hier wählen. Die Nachlaufzeit steht jetzt ebenfalls dort.

#### Geändert (connect2KNX Presence)
- Bei den Leuchten wird nur noch eingetragen, womit geschaltet wird.
- Aus „Tageszeiten“ wird **„Zu bestimmten Zeiten anders (optional)“**: Ausnahmen mit „von … bis …“ oder „solange Nacht bzw. Tag gemeldet ist“. Danach gilt von selbst wieder „Was passiert“. Treffen mehrere zu, gilt die obere.

#### Achtung
- Tageszeiten aus Build 230 einmal neu eintragen. Melder und Leuchten bleiben erhalten.

### Build 230 (29.12.2026)

#### Neu (connect2KNX Presence)
- **Mehrere Melder und bis zu 6 Leuchten**, KNX und Funk gemischt, Leuchten auch mit Dimmwert.
- **Tageszeiten:** je nach Uhrzeit oder gemeldetem Tag/Nacht etwas anderes schalten, auch mit eigener Nachlaufzeit. Je Leuchte „bleibt, wie sie ist“, „aus“, „ein“ oder Dimmwert, getrennt für „bei Bewegung“ und „nach dem Nachlauf“ (Orientierungslicht).
- Statt der Leuchten lässt sich eine **KNX-Szene** starten. Zur Auswahl stehen die Szenen unter unseren Szenen-Aktoren.
- Wechselt die Tageszeit, während Licht an ist: bei der nächsten Bewegung, sofort oder erst, wenn niemand mehr da war.

#### Achtung
- Melder und Licht sind jetzt Listen. Wer das Modul in Build 229 schon eingerichtet hat, trägt beides einmal neu ein.

### Build 229 (29.12.2026)

#### Neu
- **connect2KNX Presence: virtueller Präsenz-/Bewegungsmelder.** Problem: Nachlaufzeit und Helligkeit stecken im KNX-Melder, für jede Änderung braucht man die ETS. Lösung: Der echte Melder liefert nur die Bewegung, geschaltet wird in Symcon.
  - In der App: Automatik, Nachlaufzeit, Helligkeitsschwelle, Licht und der letzte Grund, z. B. „nicht eingeschaltet: zu hell (120 lx)“. Voreingestellt wird alles im Formular.
  - Melder und Licht jeweils an KNX oder als Variable in Symcon, z. B. Z-Wave-Melder an einem KNX-Aktor.
  - Helligkeit aus einer allgemeinen Quelle; sind alle Rollläden zu, gilt der Raum als dunkel.
  - „Nicht einschalten, solange …“, je Eintrag wählbar auch für das Ausschalten.
  - Von Hand geschaltetes Licht: wählbar, ob der Melder es wieder ausschaltet bzw. einschaltet.

### Build 228 (29.12.2026)

#### Neu (connect2KNX Device, Schnittstelle für Module)
- **Fenster, Rollläden und Markisen:** Module können jetzt sagen, dass eine Variable eine Öffnung, ein Fahrbefehl oder ein Stopp ist (Rollen `opening`, `up_down`, `stop`).
  - **Öffnung:** Problem: Ein Fenster zählt meist 0 % = zu, ein Rollladen auf dem KNX-Bus 0 % = offen. Lösung: Im Zahnrad gibt es das Feld „Zählweise auf dem Bus“. Vorgabe ist wie beim Rollladen, aus 30 % Öffnung werden 70 %. Wer den Wert unverändert möchte, stellt um.
  - **Fahrbefehl:** Vorschlag 1.008, 0 = auf / öffnen, 1 = ab / schließen.
  - **Stopp:** Vorschlag 1.007, jedes Telegramm hält an. Er geht nur vom Bus zum Gerät (umstellbar) und wird nie abgefragt, sonst könnte eine Antwort den Antrieb anhalten.
- Für bestehende Zeilen mit Gruppenadresse ändert sich nichts.

### Build 227 (29.12.2026)

#### Geändert (connect2KNX Device, connect2KNX Appliance)
- **„Aktiv“ geht nur noch mit Gruppenadresse.** Problem: Der Haken ließ sich auch ohne Adresse setzen, dann passten die Haken nicht zu den Group Addresses darunter. Lösung: Ohne Adresse springt er sofort zurück. Mit der ersten Adresse geht er wie bisher von selbst an, ohne Adresse geht er aus, jetzt auch im Appliance. Beim Öffnen steht eine Zeile ohne Adresse ohne Haken da, gespeichert wird das mit „Änderungen übernehmen“.

### Build 226 (29.12.2026)

#### Behoben (alle Module direkt am KNX-Gateway)
- **Eigene Antworten auf Leseanfragen galten als fremde Telegramme.** Problem: Das Gateway meldet jedes eigene Telegramm zurück. Bei Antworten wurde das nicht erkannt: Oben stand „empfangen“ bei Adressen, die nur senden, und bei Adressen in beide Richtungen ging der Wert als Befehl ans Gerät. Lösung: Auch eigene Antworten und Leseanfragen werden erkannt und übergangen.
- Eigene Telegramme werden jetzt auch dann erkannt, wenn sie in der Warteschlange lagen, das Modul gerade beschäftigt war oder das Gateway erst im zweiten Versuch geantwortet hat.

### Build 225 (28.12.2026)

#### Geändert (connect2KNX Appliance)
- **Wecker als Text:** Problem: „1:17 h“ passt nicht zu einem Wecker, aus 3 Minuten wurde „0:03 h“. Lösung: „Wecker Restzeit“ bietet „3 min“, „noch 3 min“ und „2:30 min“ (alle 10 Sekunden neu), „Wecker“ bietet „3 min“ und „2:30 min“. Wer den Wecker schon als Text nutzt, bekommt jetzt „3 min“.
- Das Feld heißt „Form des Textes (Beispiel)“. „noch 1:17 h“ gibt es nur noch bei Zeiten, die herunterzählen, nicht mehr bei Dauer, Gesamtlaufzeit und Nachgardauer.
- Die Texte im Filter sind eindeutiger.

#### Behoben (connect2KNX Appliance)
- **Filter „Unverändert seit“ konnte einen Wert ganz blockieren.** Problem: Die Wartezeit begann bei jeder Änderung von vorn. Zählte ein Wert schneller, z. B. die Restzeit in Sekunden, ging nie etwas auf den Bus. Lösung: Bei Zeiten, Prozent und Temperaturen heißt der Filter jetzt „Wartezeit“, danach geht der aktuelle Wert raus. Springt er vorher zurück, wird nichts gesendet. Bei Zuständen und Ein/Aus bleibt es wie bisher.

#### Geändert (connect2KNX Device)
- Musik-Player: Nennt das Modul zu Play, Pause usw. eigene Texte (`values`), nimmt das Device diese, auch wenn die Steuerung im Modul gerade gesperrt ist.

### Build 224 (28.12.2026)

#### Neu (connect2KNX Appliance)
- **Wecker am Gerät** (z. B. Backofen), im Bereich „3 · Zusätzliche Werte“. Problem: Home Connect liefert nur die eingestellte Zeit, sie zählt nicht herunter, und beim Ablauf steht dort nur eine 0. Lösung, beides einzeln wählbar:
  - **Wecker Restzeit:** zählt herunter, als Minuten, Sekunden oder Text. Wird der Wecker verstellt, beginnt er mit der neuen Zeit.
  - **Wecker abgelaufen:** Ein, solange er klingelt, Aus nach dem Quittieren. Wird er von Hand gelöscht, kommt nichts. Mit „Mindestens auf Ein“ bleibt das Ein auf Wunsch länger stehen.

#### Geändert (connect2KNX Appliance)
- „Wecker“ hat jetzt eine Erklärung im Zahnrad.
- Bereich 3 heißt „Zusätzliche Werte (optional)“ und sagt, dass man dort anhakt, was gebraucht wird.

### Build 223 (28.12.2026)

#### Neu (connect2KNX Address Book)
- **„Wo verwendet? …“ zeigt den Pfad im Objektbaum.** Problem: Die Instanz ließ sich öffnen, aber man sah nicht, wo sie liegt. Lösung: Unter der Liste steht der Pfad der markierten Zeile, bei nur einer Stelle sofort. Aufgeklappt steht dort die Objekt-ID zum Kopieren, für die Suche „ID“ oben im Objektbaum.

### Build 222 (28.12.2026)

#### Geändert (connect2KNX Scene)
- **Status-Adresse als eigene Seite im Assistenten.** Problem: Wert, Status-Adresse und Pause standen zusammen auf einer Seite, die gewählte Gruppenadresse nur klein darüber. Lösung: Seite 3 fragt nur, was gesendet wird. Seite 4 „Status-Adresse (optional)“ erklärt, wofür sie da ist. Wird sie nicht gebraucht: Feld leer lassen und „Weiter“.
- Die gewählte Gruppenadresse steht auf beiden Seiten als eigenes Feld mit Name und Datentyp.
- Bei Szenennummern und Auslösern entfällt die Seite, dort gibt es keinen Zustand zum Speichern.

### Build 221 (28.12.2026)

#### Neu (connect2KNX Scene)
- **Adressbuch bei den KNX-Schritten.** Im Zahnrad steht neben Gruppenadresse und Status-Adresse **„Auswählen“**, im Assistenten neben der Status-Adresse. Es öffnet das gleiche Fenster wie bei den anderen Geräten und bietet nur an, was zum Datentyp des Schritts passt. Bei der Status-Adresse sucht es mit dem Namen der Gruppenadresse vor. Eingetragen wird nur, was man auswählt.
- **Spalte „Speichern“:** „Status-Adresse fehlt“, wenn ein KNX-Schritt keine hat und Symcon den Wert der Gruppenadresse auch sonst nicht kennt. Beim Speichern bliebe dort meist der alte Wert, weil auf einer Schaltadresse normalerweise niemand antwortet.

#### Geändert (connect2KNX Scene)
- Hat eine Adresse im Adressbuch einen anderen Datentyp als der Schritt, steht das rot daneben, und sie wird mit „OK“ nicht übernommen.

### Build 220 (28.12.2026)

#### Geändert (connect2KNX Scene)
- **Liste der Schritte übersichtlicher.** Problem: Adresse, Name und Wert standen zusammen in einem Satz. Lösung: eigene Spalten für **Art** (KNX, Variable, Skript, KNX-Szene), **Ziel**, **Gruppenadresse** (mit Status-Adresse, wenn eingetragen) und **Wert**. Bei Variablen steht das Gerät davor, z. B. „Sonos › Lautstärke (15027)“.
- „Beim Speichern übernehmen“ heißt kurz **„Speichern“**: „ja“ oder „–“ mit dem Grund.
- Die Standard-Pause steht als „0,5 s (Standard)“ in der Liste.

### Build 219 (28.12.2026)

#### Geändert (connect2KNX Device)
- **Liste der Variablen übersichtlicher,** aufgebaut wie im connect2KNX Appliance. Problem: „nur lesbar“ ging hinter dem Namen unter, und die Adressen standen mit viel Text in einer Spalte.
  - **steuerbar:** „ja“ oder „–“ (nur lesbar). Der Zusatz hinter dem Namen entfällt.
  - **jetzt:** der Wert beim Öffnen des Formulars, bei Auswahl und Zustand mit der Zahl davor („3 · Lädt“).
  - **Gruppenadresse** (bisher „Mit KNX verbunden“): kurz mit Pfeil, z. B. „⇄ 31/1/4 · Dimmen → 9/3/245“. Die Adresse ohne Namen ist der Wert, ohne Adresse bleibt das Feld leer. „zuletzt …“ entfällt.
  - **Leseanfragen:** lässt sich direkt in der Liste an- und abhaken, nur direkt am Gateway.

### Build 218 (28.12.2026)

#### Behoben (connect2KNX Device)
- **Feste Werte per Taster.** Problem: Ändert ein Gerät seine Auswahl, etwa Voreinstellungen je nach Betriebsart, standen im Zahnrad Gruppenadressen unter dem falschen Namen, und eine neue Adresse konnte den falschen Wert auslösen. Lösung: Zugeordnet wird nach dem Wert, nicht mehr nach der Reihenfolge. Ein Wert mit Adresse bleibt immer sichtbar, auch wenn das Gerät ihn gerade nicht anbietet. Schon eingerichtete Taster lösen weiter dasselbe aus.
- **Gelöschte und neu angelegte Variablen.** Problem: Legt ein Gerät eine Variable neu an, war die Zeile gesperrt und die Gruppenadressen mussten neu eingetragen werden. Lösung: Beim Öffnen des Formulars findet das Device die Variable wieder, gespeichert wird mit „Änderungen übernehmen“.

#### Geändert (connect2KNX Device, nur für Module mit connect2KNX-Schnittstelle)
- **Einheiten:** Schreibweisen wie „Minuten“ oder „Std.“ werden erkannt, dazu MWh, ms und °F. Eine unbekannte Einheit wird nicht mehr geraten, dann wählt man den Datentyp selbst.
- **Betriebszeiten,** die immer weiter zählen, bekommen einen Zähler mit 4 Byte (12.100 s, 12.101 min, 12.102 h).
- **Auswahl und Zustand:** Eine Zahl, die der Datentyp nicht kann (z. B. −1 bei 5.010), wird nicht mehr gesendet. Bisher kam eine falsche Zahl an. Das Zahnrad sagt, welche Werte es betrifft.
- **Dauer mit festen Werten:** Das Zahnrad zeigt, welche Werte das Gerät kennt.
- **Hinweis „Das Gerät gibt jetzt … an“** kommt nur noch, wenn der eingetragene Datentyp nicht mehr passt, dafür jetzt auch bei geänderter Einheit (kW → W).
- Prozentwerte über 100 brauchen vom Modul nur noch die Obergrenze.

#### Dokumentation
- SCHNITTSTELLE.md: Rollentabelle nach Variablentyp, Schreibweise der Einheiten, Prüfliste für Module, Rückfragen der ersten Module eingearbeitet. EMS-ESP Gateway ist in der Liste ergänzt.

### Build 217 (27.12.2026)

#### Neu (connect2KNX Device, nur für Module mit connect2KNX-Schnittstelle)
- Module müssen keinen KNX-Datentyp mehr nennen. connect2KNX erkennt jetzt selbst: Dauer in Sekunden, Minuten oder Stunden (neue Rolle `duration`), Prozentwerte über 100 und Temperaturdifferenzen in K. Steht Einheit oder Obergrenze nicht in der Darstellung der Variable, kann das Modul sie mit `unit` und `max` angeben.

#### Dokumentation
- SCHNITTSTELLE.md: „Welche Rolle nehme ich?“ gibt für jede Art von Variable genau eine Angabe vor. Samsung Klima ist als weiteres Modul mit Schnittstelle eingetragen.

### Build 216 (27.12.2026)

#### Neu (connect2KNX Scene, connect2KNX Scene Actuator)
- **Szene speichern mit dem Taster.** Ein langer Druck am Szenen-Taster (DPT 18.001) nimmt den aktuellen Zustand in die Schritte der Szene auf. Dafür in der Szene unter „2 · Speichern per Taster“ den Schalter „Speichern vom Bus erlauben“ einschalten, ab Werk ist er aus. Geht direkt am KNX-Gateway.
- **Knopf „Aktuellen Zustand speichern“:** Ein Fenster zeigt je Schritt Alt und Neu und woher der neue Wert kommt. Gespeichert wird erst dort.
- **KNX-Werte:** Kennt Symcon die Gruppenadresse, kommt der Wert von dort, sonst per Leseanfrage. Ohne Antwort bleibt der alte Wert. Neu ist je KNX-Schritt eine freiwillige Status-Adresse.
- Die Liste der Schritte zeigt, was beim Speichern übernommen wird. „Status“ meldet „Per Bus gespeichert am … um …“.

### Build 215 (27.12.2026)

#### Geändert (connect2KNX Device)
- Problem: Bekam ein Modul die connect2KNX-Schnittstelle erst nach dem Einrichten, behielten auch Zeilen ohne Gruppenadresse ihren alten Datentyp. Lösung: Sie übernehmen beim nächsten Öffnen des Formulars den Vorschlag des Geräts. Zeilen mit Gruppenadresse und selbst gewählte Datentypen bleiben, wie sie sind.

#### Behoben (connect2KNX Device)
- Zahnrad: Leerzeile unter der Werteliste entfernt.

#### Dokumentation
- SCHNITTSTELLE.md: Abschnitt „Welche Rolle nehme ich?“, EMS-ESP als weiteres Modul mit Schnittstelle.

### Build 214 (27.12.2026)

#### Neu
- **Datentyp 20.105 (Betriebsart Klima/Heizung)** in connect2KNX Device, connect2KNX Variable und im Address Book.

#### Neu (connect2KNX Device, nur für Module mit connect2KNX-Schnittstelle)
- **Betriebsart von Klimaanlagen nach KNX-Standard.** Problem: Jedes Modul zählt anders, eine 1 vom Bedienpanel heißt bei einem Gerät Heizen, beim anderen Kühlen. Lösung: Sagt das Modul, was seine Zahlen bedeuten, übersetzt das Device in beide Richtungen auf 20.105. Im Zahnrad lässt sich auf 5.010 umstellen, dann gehen die Zahlen des Geräts unverändert auf den Bus.
- **Werte, die der Datentyp nicht kann.** Problem: 5.010 kennt nur 0 bis 255, eine −1 kam als 0 an. Lösung: Das Modul kann dafür eine freie Zahl nennen, das Device setzt sie in beide Richtungen um.
- Die Group Address einer Betriebsart mit 20.105 zeigt Namen statt Zahlen und ist eine Auswahl.

#### Geändert (connect2KNX Device)
- Die Werteliste im Zahnrad zeigt immer die Zahlen, die beim gewählten Datentyp auf den Bus gehen, und wechselt sofort mit. Der Satz darüber heißt jetzt „Auf dem Bus die Zahlen des Geräts:“.

#### Dokumentation
- SCHNITTSTELLE.md: neue Rolle `climate_mode` mit dem Feld `modes`, neues Feld `bus`. Vorhandene Module müssen nichts anpassen.

### Build 213 (26.12.2026)

#### Geändert (connect2KNX Address Book)
- **Formular klarer gegliedert:** je Aufgabe ein Rahmen. Export: Inhalt, Datei, Anleitung für die ETS. Import: Datei einlesen, Änderungen, Anleitung, Liste leeren. Problem: Lange Texte und Knöpfe standen durcheinander, auf den ersten Blick war nichts zu erkennen. Lösung: Erklärungen sind kürzer und zugeklappt, was wichtig ist, bleibt sichtbar.
- Fehlende Adressen (verwendet, aber nicht im Adressbuch) haben einen eigenen Rahmen, der nur erscheint, wenn welche fehlen.
- „Namen für neue Gruppenadressen“ zeigt ein Beispiel in der Überschrift, „Gruppenadressen“ die Anzahl.

#### Behoben (connect2KNX Address Book)
- Problem: Im Zahnrad einer Adresse ohne Datentyp stand rot „Aktueller Wert „–“ ist nicht verfügbar“, und nach der Auswahl „ohne Datentyp“ fehlte der Strich in der Liste. Lösung: Im Zahnrad ist gleich „ohne Datentyp“ ausgewählt, der Strich in der Liste bleibt.

### Build 212 (26.12.2026)

#### Geändert (connect2KNX Appliance)
- **„Richtung“ statt Haken „Steuern“**, gleich wie im connect2KNX Device: „KNX ↔ Symcon“ ist die Vorgabe, „Symcon → KNX“ sendet nur. Die Auswahl steht im Zahnrad steuerbarer Werte, in der Tabelle zeigt der Pfeil, was gilt. **Achtung:** Steuerbare Werte mit Gruppenadresse lassen sich nach dem Update sofort vom Bus schalten. Wer nur anzeigen will, stellt „Symcon → KNX“ ein.
- Start/Stopp und Pause/Weiter wirken, sobald eine Gruppenadresse eingetragen und die Zeile aktiv ist.
- **Leseanfragen beantworten ist ab Werk wieder ein**, auch bei vorhandenen Instanzen – wie in allen anderen Modulen.

### Build 211 (26.12.2026)

#### Behoben (connect2KNX Appliance)
- Problem: Wurde eine Status-Adresse eingetragen, wechselte die vorhandene Group Address im Objektbaum auf diese Adresse, und die Wert-Adresse stand als „… (Befehl)“ weiter hinten. Lösung: Wie beim connect2KNX Device behält die Wert-Adresse ihre Instanz und ihre Variable, der Status kommt als „… (Status-GA)“ direkt darunter dazu.

### Build 210 (26.12.2026)

#### Geändert (connect2KNX Appliance)
- **Leseanfragen beantworten ist ab Werk aus**, auch bei vorhandenen Instanzen. Wer Werte vom Bus abfragt, setzt den Haken *Leseanfragen* beim jeweiligen Wert. Gesendet wird weiter bei jeder Änderung.
- Zahnrad: Die beiden Schalter stehen untereinander, der Text zum Filter „Unverändert seit“ ist klarer.

### Build 209 (26.12.2026)

#### Geändert (connect2KNX Appliance)
- **„Leseanfragen beantworten“ und „Steuern vom Bus erlauben“ gelten je Wert** statt für das ganze Gerät. Problem: Die Schalter saßen in Bereich 1, zugeklappt fand sie niemand. Lösung: Beide sind Haken in der Tabelle und stehen auch im Zahnrad. Ab Werk ist Antworten ein und Steuern aus. Wer das Steuern schon benutzt hat, setzt die Haken neu.
- Neue Spalte „steuerbar“ direkt nach dem Wert: „ja“, wenn Home Connect ihn ändern lässt, sonst „–“.
- Eine Adresse, die gerade ohne Funktion ist, steht ohne Pfeil da statt mit „ruht“.

### Build 208 (26.12.2026)

#### Neu (connect2KNX Appliance)
- **Alles steuern, was Home Connect ändern lässt**, nicht nur Ein/Aus und Programm: zum Beispiel Kindersicherung, Temperatur, Drehzahl, Stärke oder Füllmenge. Die Spalte „Steuern“ zeigt je Wert, ob es geht (ja / –).
- **Gewähltes Programm** als eigener Wert, Nummer oder Name. Es ersetzt „Programm wählen“ und bringt die Rückmeldung mit; „sofort starten“ steht im Zahnrad.

#### Geändert (connect2KNX Appliance)
- **Eine Gruppenadresse genügt zum Senden, Antworten und Schalten**, wie beim connect2KNX Device. Problem: Build 207 verlangte für Befehle eigene Adressen. Lösung: Wer trennen will, trägt zusätzlich eine Status-Adresse ein, dann sendet und antwortet nur diese. Die Adressen aus „Steuern vom Bus“ in Build 207 bitte neu eintragen.
- **Neue Aufteilung:** Bereich 2 zeigt alle Werte von Home Connect, Bereich 3 die Werte, die das Modul selbst bildet. Eingetragene Adressen und Einstellungen bleiben erhalten.
- „Leseanfragen beantworten“ und „Steuern vom Bus erlauben“ stehen zusammen in Bereich 1. War das Steuern schon erlaubt, sind nach dem Update auch die vorhandenen Adressen steuerbarer Werte scharf.
- Wird ein Befehl nicht ausgeführt, geht sofort der echte Wert auf den Bus. Kommen mehrere Werte schnell hintereinander, zählt der letzte.

#### Behoben (connect2KNX Appliance)
- Problem: Meldete ein Gerät kurz „Unknown“ als Programm, bekam das eine Nummer und stand in der Liste. Lösung: Es gilt als kein Programm (0).

### Build 207 (26.12.2026)

#### Neu (connect2KNX Appliance)
- **Steuern vom Bus:** Start/Stopp und Pause/Weiter (eine Adresse oder zwei getrennte), Programm wählen (auf Wunsch mit sofortigem Start) und Ein/Aus, wo Home Connect es schalten lässt. Ab Werk aus, der Schalter „Steuern vom Bus erlauben“ gibt es frei.
- Die Tabelle sagt, ob ein Befehl gerade möglich ist und woran es sonst liegt, darunter steht das Ergebnis des letzten Befehls. Nicht ausgeführte Befehle kommen auf Wunsch ins Log von Symcon.
- Neue Werte: Innenbeleuchtung bei allen Geräten, beim Kaffeevollautomaten Heißwassertemperatur und Name des eigenen Getränks.

#### Geändert (connect2KNX Appliance)
- Bereich „Von Home Connect noch nicht übernommen“: OptionSlotUsed, OptionBaseBeverage, OptionBaseProgram und OptionProgramName stehen dort nicht mehr, sie sind bewusst weggelassen.

### Build 206 (26.12.2026)

#### Neu (connect2KNX Appliance)
- **Filter „Mindeständerung“** bei Fortschritt, Zeiten und Temperaturen, Vorgabe 0 = aus. Problem: Ein Kaffeevollautomat meldet den Fortschritt fast jede Sekunde, rund 65 Telegramme je Kaffee. Anfang und Ende gehen immer raus.
- **Mindestdauer für „Fertig“**, Vorgabe 0 = aus. Problem: Manche Geräte melden „Fertig“ nur für einen Augenblick, auf einer Anzeige war es nicht zu sehen.
- **Bereich „Von Home Connect noch nicht übernommen“:** zeigt Variablen des Geräts, die dieses Modul nicht kennt. Er fehlt, wenn nichts übrig ist.

#### Geändert (connect2KNX Appliance)
- **Zahnrad mit einem Rahmen je Aufgabe:** Adresse, Optionen, Nummern und Texte, Filter, Erklärung. Der Stand steht in der Überschrift, zugeklappt ist, wo nichts eingestellt ist.

### Build 205 (26.12.2026)

#### Geändert (connect2KNX Appliance)
- **Nummern und Texte:** neue Spalte „So geht er auf den Bus“, die bisherige heißt „Eigener Text“. Problem: Ein KNX-Text fasst 14 Zeichen, was darüber hinausging, wurde ohne Hinweis abgeschnitten – auch bei langen Namen vom Gerät. Ein eigener Text mit mehr als 14 Zeichen wird rot.

#### Behoben
- Problem: Beim Modul-Update konnte „Fatal error … json_decode()“ aus connect2KNX Group Address im Log stehen, wenn die Instanz darüber schneller geladen war; das Hausgerät lief dann erst nach einer Minute weiter. Lösung: Die Group Address prüft, ob sie schon bereit ist, das Hausgerät holt das Einrichten nach.

### Build 204 (26.12.2026)

#### Neu (connect2KNX Appliance)
- **Laufzeit:** tatsächliche Dauer von „Läuft“ bis „Fertig“ oder Abbruch, bleibt bis zum nächsten Start stehen. Problem: Die Gesamtlaufzeit von Home Connect ist nur eine Schätzung und zählt bei manchen Geräten herunter; sie heißt jetzt „Gesamtlaufzeit (geschätzt)“.
- **Filter je Wert, „Unverändert seit (Sekunden)“**, Vorgabe 0 = aus. Problem: Beim Start ging kurz der Fortschritt vom letzten Programm (100 %) auf den Bus. Mit 3 Sekunden kommt er nicht mehr durch.
- **Erklärung** unten im Zahnrad: kurz, was der Wert bedeutet und worin er sich von ähnlichen unterscheidet.

#### Geändert (connect2KNX Appliance)
- Zahnrad: Name und aktueller Wert groß als Überschrift; „Gruppenadresse“ in der Einzahl, wenn es nur ein Feld gibt; „Form des Textes“ nur bei Übergabe als Text.
- Tabellen ohne eigenen Scrollbalken, sie sind so hoch wie ihr Inhalt.
- Schleuderdrehzahl und Waschtemperatur stehen einmal da („1400 U/min“ statt „1400 · 1400 U/min“).

#### Behoben (connect2KNX Appliance)
- Problem: „Übergeben als“ von Zahl auf Text und zurück ließ die alte Adresse im anderen Feld stehen. Lösung: Das Feld, das nicht mehr dazugehört, wird geleert.
- Problem: Dieselbe Adresse in zwei Feldern eines Zahnrads wurde erst nach dem Übernehmen gemeldet. Lösung: Sie steht sofort rot darunter.

### Build 203 (26.12.2026)

#### Neu
- **connect2KNX Appliance** – ein Hausgerät aus Home Connect auf dem Bus, mit einer Instanz je Gerät. Tabelle mit „Aktiv“, aktuellem Wert und Gruppenadresse; im Zahnrad Adresse, Minuten/Sekunden/Text, Zahl oder Text, eigene Texte und Umkehren. Je benutzter Adresse eine Group Address darunter. Direkt am KNX-Gateway, nicht über KNX-Instanzen. Dieser Stand zeigt nur an, Steuern folgt.
- connect2KNX Group Address: zeigt bei Zuständen eines Hausgeräts den Klartext statt der Zahl.

#### Entfallen
- **connect2KNX Appliance Connector** (Build 202) – Problem: Er brauchte ein zusätzliches Device und eigene Variablen, jeder Wert stand doppelt im Objektbaum. Bestehende Instanzen löschen.
- „Connector übernehmen“ im connect2KNX Device – das Device ist wieder auf dem Stand von Build 201.

### Build 202 (26.12.2026)

#### Neu
- **connect2KNX Appliance Connector** – übersetzt ein Hausgerät aus Home Connect in saubere Werte und übergibt sie über die connect2KNX-Schnittstelle an ein connect2KNX Device. Werte werden in Tabellen angehakt, Einheit, Zahl oder Text, eigene Texte und Umkehren stehen im Zahnrad. Unten zeigt eine Liste, was im Device ankommt. „Device anlegen“ erstellt das Device, der Connector rückt darunter. Fehlt das verbundene Device später, meldet er sich. Dieser Stand zeigt nur an, Steuern folgt.
- **connect2KNX Device:** Liegt ein Appliance Connector darunter und ist noch kein Gerät gewählt, bietet das Formular „Connector übernehmen“ an.

#### Entfallen
- **connect2KNX Appliance Actuator** (Build 193 bis 201) – ersetzt durch den Appliance Connector. Problem: Mit einem Adressfeld je Wert war das Formular überladen (Waschmaschine über 40 Felder), Zahl und Text standen doppelt. Bestehende Instanzen vor dem Update löschen, Einstellungen werden nicht übernommen.

#### Geändert gegenüber dem Appliance Actuator
- „Tür offen“ hat den Datentyp 1.019 (Fenster/Tür, 1 = offen) statt 1.009, dort bedeutet 1 „geschlossen“.
- Das Programmende wird als Text übergeben („18:07“), nicht mehr als Uhrzeit (10.001).

### Build 201 (25.12.2026)

#### Geändert (alle Aktoren)
- **Debug „Empfangen“ nennt den Eingang wie im Formular** statt des internen Schlüssels: „Empfangen 31/1/1: Schalten = 1 (81)“ statt „switch = true (81)“, „Dimmen absolut = 50 (80 80)“ statt „value = 50“. Ein Bit steht als 1 oder 0. Gilt für Schalt-/Dimm-, RGBW- und Tunable-White-Aktor, Wetterstation sowie Sperren und Tag/Nacht. Auch die Zeile zu einem fremden Status-Telegramm nennt den Namen („Status Ein/Aus = 0 (80) – kam von einem anderen Gerät“).

#### Behoben
- **Dieselbe Gruppenadresse in zwei Feldern einer Instanz mit verschiedenem Datentyp** steht jetzt in allen Modulen mit Adressfeldern rot unter beiden Feldern („Anderer Datentyp: 31/3/1 ist schon bei „Schalten“ als 1.001 eingetragen“), auch schon beim Eintippen. Bei gleichem Datentyp der blaue Hinweis „wird bereits verwendet: in dieser Instanz bei …“. In Build 200 gab es das nur im Hausgeräte-Aktor.
- Schalt-/Dimmaktor: Status Ein/Aus und Status Dimmwert auf derselben Adresse war ohne Meldung möglich – jetzt Fehler im Überblick, die Adresse wird für den zweiten Status nicht benutzt.

### Build 200 (25.12.2026)

#### Geändert (connect2KNX Appliance Actuator)
- **Felder nur für das, was das Gerät meldet.** Bisher zeigte der Aktor alles, was Home Connect für den Gerätetyp kennt (Waschmaschine: 37 Felder im Bereich 3, die meisten für immer leer). Jetzt erscheint ein Feld, wenn die Home-Connect-Instanz die Variable dazu hat. Der Rest steht zugeklappt am Ende im neuen Bereich „5 · Von diesem Gerät bisher nicht gemeldet“ und bleibt dort eintragbar. Gilt auch für „Zustand“ und „Programm“.
- Ein Feld mit eingetragener Gruppenadresse bleibt an seinem Platz; fehlt die Variable, steht daneben „vom Gerät nicht gemeldet“. Eingetragene Adressen bleiben erhalten.
- Die Überschriften zählen nur noch die gezeigten Felder („4 von 12 eingetragen“).

#### Behoben
- **Eine Gruppenadresse – ein Datentyp galt nicht innerhalb einer Instanz** (aufgefallen 25.12.2026: „Betriebszustand als Text“ und „Läuft“ auf derselben Adresse wurden ohne Hinweis angenommen, Text und Bit wären auf eine Adresse gegangen). Hausgeräte-Aktor: rote Meldung unter beiden Feldern, bei gleichem Datentyp der blaue Hinweis „wird bereits verwendet: in diesem Aktor bei …“. RGBW-, Tunable-White- und Szenenaktor, Variable, Wetterstation, Uhrzeitgeber und Hausgeräte-Aktor: Beim Übernehmen steht der Fehler im Überblick, das zweite Feld benutzt die Adresse nicht.

### Build 199 (25.12.2026)

#### Behoben (alle Geräte mit Adressfeldern)
- **Formulare öffneten sehr langsam** (gemessen am 25.12.2026: Hausgeräte-Aktor mit 19 eingetragenen Adressen 77 Sekunden, Schalt-/Dimmaktor 2 Sekunden). Jedes gefüllte Adressfeld fragte das Adressbuch zweimal einzeln, ob die Adresse schon woanders verwendet wird, und das Adressbuch durchsuchte dafür jedes Mal alle Instanzen. Jetzt holt ein Formular die Verwendung aller Adressen in einem einzigen Aufruf (neue Funktion `C2KAB_UsedIndex` im Adressbuch). Die Hinweise „wird bereits verwendet“ und „Anderer Datentyp“ erscheinen unverändert.
- Das Adressbuch schreibt die Dauer der Suche ins Debug: „Verwendung: Alle Instanzen durchsucht – n Adressen in x ms“.

### Build 198 (25.12.2026)

#### Neu (connect2KNX Appliance Actuator)
- **Auswahl „Fortschritt nach dem Programmende“** (aufgefallen beim ersten Waschgang am Bus: letzter Wert 98 %, bei „Fertig“ dann 0 %) – 100 %, solange das Gerät „Fertig“ meldet (Vorgabe), oder 0 %. Ausgeschaltet oder bereit bleibt es bei 0 %.

#### Dokumentation
- Programmende als Uhrzeit: Es ist eine Prognose des Geräts und rückt nach, wenn eine Maschine am Schluss länger auf „1 Minute“ steht.

#### Am echten Gerät geprüft (25.12.2026, Build 196/197, Waschmaschine, ein Waschgang „powerSpeed 59'“ von 17:05 bis 18:07)
- Am Bus mitgelesen: Ein/Aus, Betriebszustand als Zahl und Text, Läuft, Fertig, Tür offen und verriegelt, Restzeit in Minuten und als Text (jede Minute genau ein Telegramm), Programmende, Fortschritt, Programm mit Nummer und Name, Waschtemperatur (40 und 30 °C) und Schleuderdrehzahl (1400, 1200, 1000) als Zahl, „Fertig in“. Kein doppeltes Telegramm im ganzen Lauf.

### Build 197 (25.12.2026)

#### Behoben (alle Module)
- **Fehlermeldung beim Aktualisieren des Moduls** (im Log von Chris, 25.12.2026 16:49: „InstanceInterface is not available“ und „Fatal error … json_decode()“ im connect2KNX Device) – Problem: Während Symcon ein Modul aktualisiert, sind die Instanzen einen Moment nicht ansprechbar. Kam genau dann eine Wertänderung, las das Modul statt seiner Einstellungen „false“ und stürzte ab; im Log stand ein roter Fehler. Lösung: Jedes Modul prüft bei einer Wertänderung, einem Telegramm und einem Timer zuerst, ob seine Instanz ansprechbar ist – wenn nicht, tut es nichts und meldet nichts. Dazu verträgt das Lesen der Listen-Einstellungen überall auch „nichts gelesen“. Nach dem Update startet Symcon die Instanzen ohnehin neu.

### Build 196 (25.12.2026)

#### Behoben (connect2KNX Appliance Actuator)
- **Nummern der Listen waren zufällig** (aufgefallen am Bild von Chris' Waschmaschine: „0 +3 Spülgänge · 1 Aus“) – Problem: Nummeriert wurde in der Reihenfolge, in der das Gerät die Werte zum ersten Mal gemeldet hat; die war bei jedem anders. Lösung: „Aus“ ist in jeder Liste die 0. Extra Spülen, Feinanpassung, Trockenziel und Stärke haben feste Tabellen; in den übrigen Listen bekommt ein neuer Wert die nächste freie Nummer und behält sie. Die mit Build 195 gelernten Nummern gelten nicht mehr.

#### Geändert (connect2KNX Appliance Actuator)
- **Bereich „Gerät und Anbindung“ wie im connect2KNX Device:** Das Gerät steht fest, sobald Gruppenadressen eingetragen sind – mit dem Knopf **Alle Gruppenadressen löschen …**. Neu: **Name dieser Instanz** mit **Name vom Gerät übernehmen**.

### Build 195 (25.12.2026)

#### Neu (connect2KNX Appliance Actuator, Stufe 2: Optionen und Einstellungen)
- **Neuer Bereich „Optionen und Einstellungen“** mit den Objekten des erkannten Gerätetyps – Waschmaschine, Trockner, Waschtrockner, Kaffeevollautomat, Backofen, Geschirrspüler. Weiterhin nur anzeigen.
- **Waschtemperatur als °C (9.001) und Schleuderdrehzahl als Zahl (7.001)** statt als Listennummer, jeweils auch als Text.
- **Ein/Aus-Optionen immer als 1 Bit** – Problem: Ältere Fassungen des Home-Connect-Moduls haben Schalter als Text „True“/„False“ angelegt (an Chris' Waschmaschine und Kaffeevollautomat gesehen). Lösung: Der Aktor liest beide Formen.
- **Zeiten in Minuten:** Fertig in, Start in, Gesamtlaufzeit, Dauer, Nachgardauer, abgelaufene Zeit, Wecker.
- **Listen mit fester Nummer und als Text** (Extra Spülen, Trockenziel, Stärke …); unter dem Feld steht, welche Nummer was bedeutet.
- **Getränkezähler** des Kaffeevollautomaten (12.001), Beladungsempfehlung in kg, Prognosen, i-Dos-Grundmengen, Garraum- und Solltemperatur.
- **Optionen, die das gewählte Programm nicht hat,** blendet Home Connect aus – der Aktor sendet dafür nichts und beantwortet keine Leseanfrage.
- „Steuern vom Bus“ ist jetzt Bereich 4.

### Build 194 (25.12.2026)

#### Neu (connect2KNX Address Book, Export für die ETS)
- **Erzeugte Beschreibung abwählbar** (Wunsch aus dem Forum, Bambam, Beitrag 87) – Problem: Der Export füllt eine leere Beschreibung mit dem Ort, an dem die Adresse verwendet wird („connect2KNX: Wohnen TV – Value · Wert“). Das ließ sich nicht abschalten, und im Adressbuch stand nirgends, dass es geschieht. Lösung: Schalter **Verwendung als Beschreibung mitgeben, wenn keine eingetragen ist** im Bereich *Für die ETS exportieren* (Standard an, wie bisher). Aus: Leere Beschreibungen bleiben in der ETS leer. Vorschau und Datei richten sich beide danach.
- **Satz unter dem Feld „Beschreibung“** im Fenster einer Adresse: was beim Export in einem leeren Feld stehen wird – mit dem genauen Text, oder dass es leer bleibt (kein Gerät verwendet die Adresse bzw. Schalter aus).

#### Am echten Gerät geprüft (25.12.2026, Build 193, Waschmaschine)
- Hausgeräte-Aktor: Gerätetyp erkannt, 20 Programme mit Namen, „jetzt“-Werte stimmen mit Home Connect überein. Am Bus mitgelesen: Senden beim Übernehmen, Ein/Aus, Betriebszustand als Zahl und Text, Verbunden – jedes Telegramm einmal und bestätigt.

### Build 193 (25.12.2026)

#### Neu (connect2KNX Appliance Actuator, Stufe 1: anzeigen)
- **Neues Gerät „connect2KNX Appliance Actuator“ (Hausgeräte-Aktor)** – Problem: Das Home-Connect-Modul führt Zustand, Tür und Programm als Text mit langem Schlüssel („BSH.Common.EnumType.OperationState.Run“); am Bus kam davon nur der Anfang des Schlüssels an. Lösung: ein eigener Aktor, der das Gerät kennt. Home-Connect-Instanz wählen, der Gerätetyp wird erkannt.
- **Objekte:** Ein/Aus, Betriebszustand als Zahl (feste Nummern 0–8) und als Text, Läuft, Fertig, Fehler, Tür offen, Tür verriegelt, Restzeit in Minuten und als Text, Programmende als Uhrzeit, Fortschritt, Start möglich, Verbunden, aktives Programm als feste Nummer und als Name.
- **Restzeit lesbar:** Minuten statt Sekunden (aufgerundet), als Text „1:17 h“, „77 min“ oder „noch 1:17 h“. Gesendet wird nur, wenn sich die Minute ändert.
- **Feste Nummern für Programme**, im Formular als Tabelle zum Ablesen. Vergebene Nummern ändern sich nie.
- **Nicht verbunden ist kein Fehler:** Ein Gerät, das sich ausgeschaltet vom WLAN trennt, setzt „Verbunden“ und Ein/Aus auf 0 und den Zustand auf „Inaktiv“. Die Instanz bleibt aktiv, keine Meldung im Log.
- Beide Anbindungen (direkt am KNX-Gateway, über KNX-Instanzen), Adressbuch mit „Auswählen“, Leseanfragen werden beantwortet.
- **Noch nicht enthalten:** Steuern vom Bus (kommt hinter einem eigenen Schalter), Optionen je Gerätetyp, Meldungen.

### Build 192 (25.12.2026)

#### Geändert (connect2KNX Clock, Lesbarkeit)
- **Debug zeigt die Zeit lesbar** (aufgefallen am Debug-Bild vom 25.12.2026) – Problem: „Schreiben 10.001 = 1798194634 (80 AB 1E 22)“ nannte die Uhrzeit als internen Zähler. Lösung: „Schreiben 10.001 = Fr 11:30:34 (…)“, bei 11.001 „25.12.2026“, bei 19.001 „Fr 25.12.2026 11:30:34“. Dieselbe Anzeige gilt für die Zeile „gesendet“ ganz oben im Formular.
- **„Zeit anfordern = 1 (81)“** statt „request = true (81)“ im Debug.
- **Zeile unter „Jetzt senden“** nennt die Uhrzeit nur noch einmal.

#### Am echten Bus geprüft (25.12.2026, Build 191)
- connect2KNX Clock direkt am Gateway: Leseanfragen auf Uhrzeit, Datum sowie Datum und Uhrzeit werden beantwortet, „Zeit anfordern“ und „Jetzt senden“ senden alle drei; die Telegramme 10.001, 11.001 und 19.001 Byte für Byte mit der Uhr verglichen (Wochentag, Winterzeit, „Arbeitstag nicht angegeben“).

### Build 191 (25.12.2026)

#### Geändert (connect2KNX Scene Actuator)
- **Hinweis zu „Tabelle aktualisieren“** (Rückmeldung 25.12.2026) – Problem: Nach dem Knopf meldet Symcon „Die Instanz hat noch ungespeicherte Änderungen“, obwohl am Aktor nichts geändert wurde; die Anzeige-Spalten gehören zur Liste der Einstellungen. Lösung: Der Satz unter der Tabelle sagt es – übernehmen oder verwerfen, beides ist in Ordnung. Am Verhalten ändert sich nichts.

### Build 190 (25.12.2026)

#### Neu (connect2KNX Scene, Assistent „Schritt hinzufügen“)
- **Treffer als Tabelle statt Klappliste** (Wunsch 25.12.2026, Bild vorab) – Problem: Bei „KNX-Wert senden“ standen bis zu 100 Treffer in einem Auswahlfeld. Lösung: Tabelle wie im Fenster „Gruppenadresse wählen“ der anderen Geräte (Adresse, Typ, Verwendet, Name, Gruppe, Beschreibung), Zeile anklicken, darunter „Gewählt: …“. Das Fenster ist dafür 1100 px breit, auf allen Seiten gleich. Eine oben getippte Adresse, die nicht im Adressbuch steht, geht weiterhin; ein einzelner Treffer gilt ohne Klick.
- **Filter „Anzeigen“:** alle Datentypen oder eine Art – Schalten (DPT 1), Prozent/Wert (DPT 5), Messwerte (DPT 9, 14), Zähler (DPT 7, 8, 12, 13), Text (DPT 16), Szenen (DPT 17, 18), ohne Datentyp. Immer genau einer aktiv; angeboten wird nur, was eine Szene senden kann.
- **„Pause danach“ im Assistenten:** Feld auf der letzten Eingabeseite jeder Art (Variable, Skript, Szene, KNX-Wert). Leer heißt: Es gilt die Standard-Pause der Szene.

#### Geändert (connect2KNX Scene)
- **Eine Bezeichnung: „Standard-Pause“** – das Feld hieß „Pause zwischen Schritten“. Schritte ohne eigene Pause zeigen in der Liste „Standard (0,5 s)“ und ziehen mit, wenn die Standard-Pause geändert wird; bisher bekam jeder neue Schritt die Zahl fest mit. Vorhandene Schritte behalten ihre Zahl. Im Zahnrad der Zeile lässt sich die Pause leeren – dann gilt wieder die Standard-Pause.

#### Neu (connect2KNX Scene Actuator)
- **Knopf „Tabelle aktualisieren“** (Wunsch 25.12.2026): füllt Schritte und „Erneutes Auslösen“ frisch aus den Szenen, ohne das Formular zu schließen; ungespeicherte Zeilen bleiben.

#### Geändert (Dokumentation)
- **Neuer Titel „connect2KNX – Symcon-Geräte als KNX-Teilnehmer“** statt „Symcon spielt KNX-Geräte“ (Wunsch 25.12.2026) – in README, EINSTIEG und im Einstiegsbild; die Sätze dazu entsprechend umformuliert.

### Build 189 (25.12.2026)

#### Behoben (connect2KNX Scene Actuator, connect2KNX Variable)
- **Szenen-Aktor zeigte eine veraltete Anzahl Schritte** (gefunden am Bild vom 25.12.2026: „Heim“ mit 1 Schritt, die Szene hat 6) – Problem: Die Anzahl wird bei jedem Öffnen frisch gezählt, sie war aber in den Einstellungen des Aktors mitgespeichert, und Symcon zeigt in einer Liste zuerst den gespeicherten Wert. Lösung: Die Liste nimmt ihre Zeilen jetzt immer aus dem Formular; die Anzeige-Spalten stimmen damit bei jedem Öffnen.
- **connect2KNX Variable, „Hört auch auf“:** derselbe Fehler konnte die Spalte „Name im Adressbuch“ treffen (alter Name nach einer Umbenennung im Adressbuch) – gleiche Lösung.

#### Neu (connect2KNX Scene Actuator)
- **Spalte „Erneutes Auslösen“** in der Tabelle der Szenen (Wunsch 25.12.2026): zeigt je Szene „Ignorieren“, „Von vorn beginnen“ oder „Abbrechen“. Nur Anzeige – die Einstellung gehört der Szene und wird dort geändert („Szene öffnen“).

### Build 188 (25.12.2026)

#### Neu (connect2KNX Scene, connect2KNX Scene Actuator)
- **Debug zeigt das Ende der Szene** (Wunsch 25.12.2026) – Problem: Im Debug standen der Start, jeder Schritt und ein Abbruch, das normale Ende fehlte; ob alles durchlief, war nicht zu erkennen. Lösung: Zeile „Ende – alle Schritte ausgeführt (6 von 6), Dauer 9,3 s“. Schlägt ein Schritt fehl (bisher nur eine Warnung im Meldungsfenster), steht das jetzt beim Schritt („fehlgeschlagen: …“) und am Ende („5 von 6 Schritten ausgeführt, fehlgeschlagen: Schritt 3“). Eine Szene ohne Schritte meldet „ohne Schritte – reiner Auslöser“.
- **Debug zeigt, woher der Start kam** – statt „vom Bus“ jetzt „vom Bus – Szene 1 auf 31/7/250“, statt „von einer anderen Szene“ jetzt „von der Szene „Abend““. Dafür gibt der Szenen-Aktor Nummer und Adresse mit (neue Funktion `C2KSZ_RunFromBusBy`; `C2KSZ_RunFromBus` bleibt).

#### Geändert (Texte)
- **connect2KNX Address Book: „Importieren“ statt „Einlesen“** (Wunsch 24.12.2026) – Bereich „Aus der ETS importieren – 3327 Adressen, importiert am …“, Knöpfe „Importieren“ / „Neu importieren“, Meldungen und Stand-Zeile; ebenso die Hinweise der anderen Geräte auf ein leeres Adressbuch. Passt zum Gegenstück „Für die ETS exportieren“.
- **connect2KNX Scene: „Zahnrad“ statt „Stift“** in den Hinweisen zur Schrittliste – Symcon zeigt dort ein Zahnrad.

#### Am echten Bus geprüft (25.12.2026, Build 187)
- KNX-Szene mit sechs Schritten: einmal vom Bus, dreimal schnell hintereinander („Ignorieren“), „Von vorn beginnen“, „Abbrechen“ und Start in Symcon – jeder Schritt genau einmal, Pausen wie eingestellt, vom Bus Ausgelöstes geht nicht zurück auf den Bus.

### Build 187 (25.12.2026)

#### Abgesichert (connect2KNX Scene)
- **Ein Schritt konnte doppelt laufen oder eine Pause übersprungen werden** (gefunden beim Gegenlesen am 25.12.2026, nach dem Davonlaufen beim Dimmen im Device aus Build 174; bei den Testern nicht beobachtet) – Problem: Die Szene arbeitet ihre Schritte über einen Timer ab. Feuerte er zweimal, bevor der erste Durchlauf ihn abgestellt hatte (der Start-Timer hat 10 ms), liefen zwei Durchläufe nebeneinander: Beide lasen denselben Schritt und führten ihn doppelt aus – bei „Umschalten“ oder einem KNX-Befehl fällt das auf –, oder der zweite übersprang die Pause. Lösung: Es arbeitet immer nur ein Durchlauf (Sperre); ein zweiter sieht nach 0,1 s wieder nach, damit ein Neustart mitten im Lauf nicht verloren geht. Und die Szene merkt sich, ab wann der nächste Schritt dran ist – ein Timer-Lauf, der zu früh kommt, führt nichts aus. Am Formular und an der Bedienung ändert sich nichts.
- Die Dimmrampen der drei Aktoren wurden mitgeprüft: Sie rechnen die Helligkeit aus der Uhr, ein zusätzlicher Timer-Lauf ändert dort nichts.

### Build 186 (24.12.2026)

#### Behoben (connect2KNX Device, connect2KNX Address Book)
- **Adresse einer nicht aktiven Zeile stand ohne Datentyp im Adressbuch** (Rückmeldung 24.12.2026: 31/1/5, Variable „Wiedergabe“ ohne Haken „Aktiv“, erschien als „Variablen des Geräts, Zeile 1“ ohne Datentyp) – Problem: Das Device meldete dem Adressbuch nur aktive Zeilen. Die Adresse einer Zeile ohne Haken fand das Adressbuch trotzdem in den Einstellungen, kannte aber weder Variable noch Datentyp. Lösung: Das Device meldet auch die Adressen nicht aktiver Zeilen (Wert, Status, Dimmen, feste Werte, „Hört auch auf“) mit Variable und Datentyp; bei „Wo verwendet?“ steht der Zusatz „nicht aktiv“. Für den Betrieb ändert sich nichts: Eine nicht aktive Zeile empfängt und sendet nicht.
- Adressen aus „Hört auch auf“ fehlten bei „Wo verwendet?“ und in der Spalte „Verwendet“, obwohl das Device sie meldet – sie zählen jetzt mit.

### Build 185 (24.12.2026)

#### Geändert (connect2KNX Address Book, „Alle verwendeten übernehmen“)
- **Zahnrad der Zeile sagt, worum es geht** (Rückmeldung 24.12.2026) – Problem: Das Fenster „Listenelement bearbeiten“ zeigte nur „Name“, „Hauptgruppe“, „Mittelgruppe“ – ohne die Adresse war nicht zu sehen, welche Gruppe gemeint ist. Lösung: Oben steht „Gruppenadresse 31/4/1 · Datentyp 5.001“ und wo sie verwendet wird; die Felder heißen „Name der Gruppenadresse 31/4/1“, „Name der Hauptgruppe 31“, „Name der Mittelgruppe 31/4“. Gruppen, die das Adressbuch schon kennt, sind gesperrt.
- **Gruppenname steht sofort bei allen Zeilen der Gruppe** – Problem: Nach dem Eintragen bei 31/4/1 blieb 31/4/49 leer und gelb; dass der Name trotzdem für beide gilt, stand nur im Text darunter. Lösung: Nach „OK“ wird die Liste neu gefüllt, der Name steht bei allen Zeilen der Gruppe, und sie sind nicht mehr gelb. Der Text darunter ist entsprechend kürzer.

### Build 184 (24.12.2026)

#### Behoben (connect2KNX Address Book)
- **Bericht nach dem Import: Spalten schlecht aufgeteilt** (Rückmeldung 24.12.2026) – Problem: „Änderung“ war zu schmal („abweichend von der E…“), „Vorher“ und „Jetzt“ teilten sich den Rest nicht sinnvoll. Lösung: „Änderung“ 300 px, „Vorher“ 520 px, „Jetzt“ bekommt den Rest. Im Fenster „Instanznamen angleichen“ ebenso: „aktueller Name“ fest 280 px, „Neuer Name“ den Rest.

### Build 183 (24.12.2026)

#### Behoben (connect2KNX Address Book)
- **Falsche Gruppennamen bei Hauptgruppen mit „ / “ im Namen** (gefunden am Bild vom 24.12.2026: 9/3/245 stand mit Hauptgruppe „Audio“ und Mittelgruppe „Video“ da, die Hauptgruppe heißt „Audio / Video“) – Problem: Bei Einträgen aus einem älteren Einlesen stehen Haupt- und Mittelgruppe nur als ein Text; der wurde am ersten „ / “ geteilt. Übernommen und exportiert hätte das die Gruppen in der ETS umbenannt. Lösung: Geteilt wird nur noch, wenn es eindeutig ist. Sonst bleibt der Gruppenname leer (gelbe Zeile, bzw. Pflichtfeld im Fenster „Neue Gruppenadresse“). Einmal neu aus der ETS einlesen, dann stehen beide Namen richtig da.
- Texte im Fenster „Alle verwendeten übernehmen“: geändert wird im Zahnrad der Zeile, nicht in der Zeile selbst.

### Build 182 (24.12.2026)

#### Neu (connect2KNX Address Book)
- **Alle verwendeten übernehmen …** (Wunsch 24.12.2026) – Problem: Adressen, die im Zahnrad eines Geräts von Hand eingetragen wurden, stehen nicht im Adressbuch und ließen sich nur einzeln übernehmen (Anzeigen → „verwendet, aber nicht im Adressbuch“, Zeile markieren, Fenster ausfüllen). Lösung: Fehlen Adressen, steht unter der Liste der Knopf mit der Anzahl. Das Fenster zeigt je Adresse eine Zeile: Haken, Adresse, Name nach der Namensvorgabe (in der Zeile änderbar), Datentyp aus der Verwendung, Haupt- und Mittelgruppe, wo verwendet. „Angehakte übernehmen“ legt sie als „in Symcon angelegt“ an; sie stehen damit auch im Export für die ETS. Automatisch wird weiterhin nichts eingetragen.
- Gruppennamen: Kennt das Adressbuch die Gruppe, gilt dessen Name. Für neue Gruppen (gelbe Zeilen) wird der Name in der Zeile eingetragen – einmal je Gruppe genügt. Ohne Gruppennamen wird die Zeile nicht übernommen, die Meldung nennt sie.
- Adressen, die mit verschiedenen Datentypen verwendet werden (rote Zeilen), werden nicht übernommen.

### Build 181 (24.12.2026)

#### Behoben (connect2KNX Address Book, Vorschau vor dem Export)
- **Tabelle wirkte seit Build 179 enger** (Rückmeldung 24.12.2026) – Problem: Die breitere Spalte „Ändert in der ETS“ ging auf Kosten der Spalte „Beschreibung“, die bei 1300 px Fensterbreite nur noch den Rest bekam. Lösung: Das Fenster ist 1600 px breit, „Ändert in der ETS“ 380 px – die Beschreibung hat wieder Platz.

### Build 180 (24.12.2026)

#### Neu (connect2KNX Address Book, alle Module)
- **Namen für neue Gruppenadressen nach einer Vorgabe** (Wunsch 24.12.2026) – Problem: Kam eine Adresse neu ins Adressbuch, hieß sie „[ID] Instanz Feld“ oder nur wie die Instanz – in der ETS kaum zuzuordnen. Lösung: Im Adressbuch gibt es den Bereich „Namen für neue Gruppenadressen“: ein fester Text vorn und bis zu vier Bausteine in frei wählbarer Reihenfolge – Gerät, Variable, Funktion, Richtung, Instanz-ID. Ab Werk „Gerät · Variable · Funktion“, z. B. „Wohnzimmer Player Lautstärke dimmen“. Beispiele unter den Feldern rechnen mit.
- **Richtung als Kürzel oder Wort, nie als Pfeil:** R · W · RW oder lesen · schreiben · beides. R = das Gerät meldet auf die Adresse, W = auf die Adresse wird geschrieben, RW = beides.
- Alle Module liefern die Bausteine: Aktoren (Eingänge W, Status R), connect2KNX Device (Gerät, Variable, Wert/Status/dimmen/fester Wert), connect2KNX Variable, Szenenaktor und KNX-Szene.
- Der Name bleibt ein Vorschlag und lässt sich beim Anlegen ändern. Vorhandene Namen werden nicht angefasst.

### Build 179 (24.12.2026)

#### Behoben (connect2KNX Address Book, Vorschau vor dem Export)
- **Spalte „Ändert in der ETS“ war zu schmal** (Bild 24.12.2026: „Datentyp, bisher keiner · Bes…“) – sie ist jetzt doppelt so breit, die übrigen Spalten etwas schmaler.

### Build 178 (24.12.2026)

#### Neu (connect2KNX Address Book, Export für die ETS)
- **Vorschau vor dem Export** (Wunsch 24.12.2026) – Problem: Man sah nicht, was die Datei enthält, bevor sie geschrieben war. Lösung: Der Knopf „Vorschau …“ öffnet ein Fenster mit einer Tabelle aller Adressen, die mit den gerade gesetzten Einstellungen exportiert würden: Adresse, Name, Datentyp, Gruppe und die Beschreibung, wie sie in die Datei kommt. Geschrieben wird dabei nichts.
- **Spalte „Ändert in der ETS“:** „neu“, „neu, ohne Datentyp“ – oder bei einer Adresse, die es in der ETS schon gibt, was der Import dort überschreibt („Name, bisher …“, „Datentyp, bisher 1.001“, „Beschreibung“). Diese Zeilen sind rot.
- „Export erstellen“ steht auch im Vorschau-Fenster.

### Build 177 (24.12.2026)

#### Behoben (connect2KNX Address Book, Export für die ETS)
- **„Datei öffnen“ führte ins Bearbeiten-Fenster des Medienobjekts statt zur Datei** (gefunden am 24.12.2026 am echten System) – und beim Speichern aus dem Objektbaum schlägt Symcon „media_<ID>“ als Namen vor, nicht den gewählten. Lösung: Der Knopf heißt jetzt **Datei herunterladen** und speichert den Export direkt unter dem Namen aus dem Feld „Dateiname“. Das Medienobjekt unter dem Adressbuch bleibt.

### Build 176 (24.12.2026)

#### Neu (connect2KNX Address Book)
- **Für die ETS exportieren** (lange geplant, Wunsch 24.12.2026) – Problem: Gruppenadressen, die in Symcon angelegt wurden, mussten in der ETS von Hand nachgetragen werden. Lösung: Ein neuer Bereich schreibt sie als XML-Datei im Format „Gruppenadressen importieren“ der ETS – mit Name, Datentyp, Beschreibung und ihrer Haupt- und Mittelgruppe. Die Datei liegt als Medienobjekt unter dem Adressbuch und wird bei jedem Export ersetzt.
- **Dateiname frei wählbar**, vorbelegt mit „connect2KNX_GA_Export_“ und dem Datum von heute.
- **Haken „Auch in Symcon geänderte ETS-Adressen“:** nimmt die Adressen mit, deren Name, Beschreibung oder Datentyp in Symcon geändert wurde – die ETS übernimmt sie beim Import.
- **Beschreibung:** Der eigene Text bleibt. Ist sie leer, steht darin, wo die Adresse verwendet wird (höchstens drei Stellen).
- Adressen ohne Datentyp werden nach dem Export genannt. Die Namen der Haupt- und Mittelgruppen kommen aus dem ETS-Import, damit der Import in der ETS nichts umbenennt.
- Das Format ist an zwei echten ETS-Exporten abgeglichen; der Import in die ETS selbst ist noch nicht ausprobiert – bitte beim ersten Mal an einer Kopie des Projekts.

### Build 175 (24.12.2026)

#### Geändert (connect2KNX Device, Zahnrad einer Variable)
- **„Wiederholen alle“ steht jetzt beim Dimmen, nicht mehr unter „Erweitert“** (Wunsch 24.12.2026) – Problem: „Schritt je Wiederholung“ stand in Abschnitt 2, der Abstand dazu unter „Erweitert: Senden“; beide zusammen bestimmen das Tempo, man musste zwischen zwei Stellen springen. Lösung: Beide Felder stehen nebeneinander in Abschnitt 2, darunter Unter- und Obergrenze („von – bis“). Bei 1.007/1.008 (je Tastendruck ein Schritt) gibt es keine Wiederholung, das Feld fehlt dort.
- **Eine Zeile rechnet das Tempo aus:** „Ergibt 5 % je Sekunde – von 5 auf 100 % in 19 s.“ Sie rechnet beim Ändern der Felder mit.
- **Neue Voreinstellung für neue Zeilen: Schritt 1, alle 0,2 s** (bisher 5 alle 0,5 s – das ruckelte). Bestehende Zeilen behalten ihre Werte.

### Build 174 (24.12.2026)

#### Behoben (connect2KNX Device)
- **Dimmen per Taster lief davon – viel schneller als eingestellt** (Debug- und Busmitschnitt 24.12.2026, Lautstärke 1 % alle 0,2 s) – Problem: Die ersten drei Schritte kamen im eingestellten Abstand, danach alle 20–40 ms einer: 23 Schritte in 1,5 s statt etwa 8. Das Tempo hing an der Zahl der Timer-Läufe, und die kamen am echten System gehäuft. Lösung: Das Tempo bestimmt jetzt die Uhr – ein Schritt kommt frühestens nach „Wiederholen alle“ seit dem letzten, Läufe dazwischen tun nichts. Der Timer wird außerdem nur noch beim Start, beim Stopp und an der Grenze gestellt, nicht mehr bei jedem Schritt.

### Build 173 (24.12.2026)

#### Behoben (alle Module mit direkter Anbindung am KNX-Gateway)
- **Dimmen per Taster ruckelte, der Wert sprang vor und zurück** (Debug-Mitschnitt 24.12.2026, Lautstärke eines Players, 1 % alle 0,2 s) – Problem: Jedes gesendete Telegramm kommt über das Gateway als Echo zurück. Gemerkt war je Adresse nur das zuletzt gesendete; waren mehrere unterwegs, galten die Echos der älteren als Telegramme eines fremden Geräts, wurden ans Gerät übergeben und setzten den Wert zurück (z. B. 18 → 15) – und das ging wieder auf den Bus. Lösung: Alle Telegramme der letzten zwei Sekunden werden je Adresse gemerkt, jedes Echo wird dagegen geprüft und genau einmal abgehakt. Ein echtes fremdes Telegramm wird weiter übernommen, auch mit einem Wert, der eben selbst gesendet wurde.

#### Geändert (connect2KNX Device)
- **Dimmen: „Schritt je Wiederholung“, „Obergrenze“ und „Untergrenze“ ohne Nachkommastelle bei Ganzzahl-Variablen** (z. B. Lautstärke 0–100 %). Kommazahlen behalten eine Nachkommastelle.

### Build 172 (24.12.2026)

#### Neu (connect2KNX Device)
- **Hinweis, wenn ein Gerät mit Schnittstelle seine Angaben ändert** (Frage 24.12.2026) – Problem: Gab ein Gerät nach einem Update für eine Variable etwas anderes an (z. B. „Leistung“ statt „Energie“), merkte das niemand; die Zeile lief mit dem alten Datentyp weiter. Lösung: Jede Zeile merkt sich, was das Gerät beim Eintragen angab. Beim Öffnen des Formulars wird verglichen – nie im Betrieb. Für eine Zeile mit Gruppenadresse steht dann ein Hinweis im Überblick (oben mitgezählt) und im Zahnrad, mit dem Datentyp, der jetzt passen würde. Geändert wird nichts von selbst; „OK“ im Zahnrad und „Änderungen übernehmen“ erledigen den Hinweis. Eine Zeile ohne Gruppenadresse übernimmt den neuen Vorschlag.
- Zeilen aus früheren Builds haben noch nichts gemerkt: Beim ersten Öffnen wird der heutige Stand festgehalten, ohne Hinweis. Wer bewusst einen anderen Datentyp gewählt hat als vorgeschlagen, bekommt deshalb keinen Hinweis.
- Antwortet das Gerät gerade nicht (Fehler, Update läuft), gibt es keinen Hinweis und es ändert sich nichts.

### Build 171 (24.12.2026)

#### Geändert (connect2KNX Device)
- **Symbol der Schnittstelle auch ganz oben** (Wunsch 24.12.2026) – Problem: Der Block aus Build 170 steht im Bereich „Gerät und Anbindung“ und ist weg, sobald der Bereich zugeklappt ist. Lösung: Das Symbol steht zusätzlich klein und ohne Text ganz vorn in der ersten Zeile des Formulars – nur bei einem Gerät mit Schnittstelle. Der Block im Bereich bleibt als Erklärung.

### Build 170 (24.12.2026)

#### Geändert (connect2KNX Device)
- **Gerät mit connect2KNX-Schnittstelle fällt jetzt auf** (Wunsch 24.12.2026) – Problem: Dass ein gewähltes Gerät die Schnittstelle mitbringt, stand nur als unauffälliger Satz unter der Auswahl, und das Wort „beschreibt“ las sich neben KNX missverständlich. Lösung: ein kleiner Block mit eigenem Symbol, dem Namen des Geräts in Fett und dem Satz „connect2KNX-Schnittstelle erkannt und genutzt.“ Er erscheint beim Auswählen des Geräts; bei einem Gerät ohne Schnittstelle fehlt er wie bisher.

### Build 169 (24.12.2026)

#### Geändert (connect2KNX Device)
- **Werteliste im Zahnrad bricht nur noch zwischen zwei Einträgen um** (Bild 24.12.2026, Easee „Strombegrenzung“ mit 34 Werten) – Problem: Bei langen Listen stand die Zahl am Ende der einen Zeile und „= Text“ am Anfang der nächsten. Lösung: Zahl, „=“ und Text eines Eintrags bleiben zusammen, die Zeile bricht nur hinter dem Punkt zwischen zwei Einträgen um. Am Inhalt ändert sich nichts.

### Build 168 (23.12.2026)

#### Dokumentation
- **Schnittstellenbeschreibung:** neuer Abschnitt „Module mit Schnittstelle“ (Easee Wallbox, Easee Equalizer, Alfen Wallbox – die ersten Module, die sich selbst beschreiben) und neuer Abschnitt „Änderungen an der Schnittstelle“ mit den Regeln (neue Rollen und freiwillige Felder brechen nichts; ändert sich eine Bedeutung, steigt die Version und connect2KNX versteht weiter die ältere) und der Liste der bisherigen Änderungen. Am Code ändert sich nichts.

### Build 167 (23.12.2026)

#### Geändert – bitte lesen (connect2KNX Device, Anbindung direkt am Gateway)
- **Die Spalte „Anzeigen“ gibt es nicht mehr – es gibt nur noch den Haken „Aktiv“** (angekündigt im Forum am 23.12.2026, Bild „Entwurf_Nur_noch_Aktiv“) – Problem: Zwei Haken für fast dasselbe. „Aktiv“ ohne „Anzeigen“ ergab ein Device ohne Instanzen darunter, „Anzeigen“ ohne „Aktiv“ gab es nur als Ausnahme beim Archiv, und jede Regel brauchte einen Sonderfall. Lösung: Die Group Addresses gehören fest zum Device. **„Aktiv“ an = die Zeile wird benutzt, und ihre Group Address steht unter dem Device. „Aktiv“ aus = die Group Address ist weg** (wirksam mit „Änderungen übernehmen“); die Zeile bleibt mit ihren Einstellungen in der Liste, beim erneuten Setzen wird die Group Address neu angelegt.
- **Was das beim Update bedeutet:** Aktive Zeilen, bei denen „Anzeigen“ bisher aus war, bekommen ihre Group Address unter dem Device – bei großen Devices entsprechend viele neue Instanzen. Zeilen, die nicht aktiv sind, aber noch eine archivierte Group Address haben, behalten sie; der Überblick meldet sie als nicht mehr benutzt.
- **Archivierte Variablen löscht das Modul nie von selbst** – auch nicht mehr nach einer Warnung (bisher: Haken „Anzeigen“ raus, „OK“, „Übernehmen“ – Verlauf weg). Wird die Variable „Wert“ einer Group Address archiviert, springt der Haken „Aktiv“ beim Entfernen zurück, und eine im Zahnrad gelöschte Adresse bleibt eingetragen. Ein Fenster „Variable wird archiviert“ nennt die Variable mit Nummer, sagt warum und wie es weitergeht: zuerst in Symcon die Archivierung abschalten – der Knopf im Fenster öffnet die Variable –, danach lässt sich der Haken bzw. die Adresse entfernen. Eine Adresse nur zu ändern bleibt erlaubt.
- **Dasselbe bei eigenen Objekten** unter einer Group Address (Ereignis, Skript): erst verschieben oder löschen; eigenes Fenster.
- Der Knopf „Nicht mehr benutzte löschen …“ im Überblick bleibt für den Fall, dass eine archivierte Group Address ohne Zeile zurückbleibt (Variable beim Gerät verschwunden, oder Zeile schon vor diesem Build nicht mehr aktiv).

#### Geändert
- Debug: Was über die Variable „Wert“ einer Group Address bedient wird, steht unter „Bedient 31/1/4“ (bisher „Anzeigen → 31/1/4“ – kein Pfeil vor einer Adresse); Anlegen und Entfernen unter „Group Address“.
- Die Zeile „connect2KNX 1.5 (Build …) vom …“ im Formular zeigt wieder das Datum des Builds (stand seit Build 149 auf dem 19.12.2026).

#### Dokumentation
- README und Schnittstellenbeschreibung: Energie in kWh geht nach KNX-Standard als ganze Zahl auf den Bus (13.013); wer Nachkommastellen braucht, wählt eine Kommazahl (14.x).

### Build 166 (23.12.2026)

#### Geändert (connect2KNX Address Book)
- **Fenster „Mehrfach verwendete Gruppenadressen“ breiter** (Bild 23.12.2026, 16:45) – Problem: In der Spalte „Wofür“ war „KNX-Instanz von Symcon – weiter…“ abgeschnitten. Lösung: Fenster 1300 statt 1000 Pixel, „Datentyp“ 260, „Verwendet in“ 380 Pixel, „Wofür“ bekommt den Rest. Die Texte heißen dort jetzt kurz „Symcon KNX-Instanz“ und „Symcon KNX-Instanz – Rückmeldeadresse“.

### Build 165 (23.12.2026)

#### Neu (connect2KNX Address Book)
- **Knopf „Mehrfach verwendet? …“** (Idee 23.12.2026, Bild „Entwurf_Mehrfach_verwendet“) – Problem: Ob irgendwo im Projekt eine Gruppenadresse mit verschiedenen Datentypen verwendet wird, sah man nur, wenn man die Adresse zufällig eintrug oder einzeln über „Wo verwendet? …“ nachsah. Lösung: Der Knopf neben „Wo verwendet? …“ geht einmal durch alle Instanzen dieser Bibliothek und die KNX-Instanzen von Symcon (samt weiteren Rückmeldeadressen) und zeigt zwei Listen:
  - **Verschiedene Datentypen** (rot, „das ist ein Fehler“): eine Gruppenadresse – ein Datentyp, wie in der ETS.
  - **Gleicher Datentyp** („das ist erlaubt“): nur zur Übersicht.
  - Je Fundstelle eine Zeile mit Gruppenadresse, Datentyp, Instanz (mit Nummer) und Zweck; Zeile markieren, dann öffnet der Knopf die Instanz. Gibt es in einer Gruppe nichts, steht dort nur „… keine.“
  - Die Prüfung läuft nur auf Klick und ändert nichts. KNX-Instanzen von Symcon melden nur den Haupttyp – 5.001 und 5.010 lassen sich dort nicht unterscheiden. Skripte werden nicht durchsucht.

### Build 164 (23.12.2026)

#### Neu (connect2KNX Device)
- **Liste im Formular in der Reihenfolge des Geräts** – Problem: Die Liste war alphabetisch, das Gerät und (seit Build 162) die Group Addresses im Objektbaum aber nach den Positionen des Geräts geordnet – drei Stellen, zwei Reihenfolgen. Lösung: Die Liste folgt den Positionen der Gerätevariablen (bei einem Gerät aus Links: der Links), bei gleicher Position entscheidet der Name. Ohne Positionen beim Gerät bleibt sie alphabetisch. Die Liste ordnet sich beim Öffnen des Formulars; an Adressen und Einstellungen ändert sich nichts.
- **Spalte „Archiv“** (Bild „Entwurf_Archiv_in_der_Liste“, Variante B; nur direkt am Gateway) – Problem: Ob an einer Group Address ein Verlauf hängt, sah man erst an der Warnung beim Abhaken von „Anzeigen“. Lösung: Die Spalte nennt, von welcher Adresse der Zeile die Variable „Wert“ archiviert wird: „Wert-GA“, „Status-GA“ oder „beide“; leer heißt kein Archiv. Bewusst kein Haken: Die Archivierung stellt connect2KNX nie selbst ein, sie wird nur angezeigt.

### Build 163 (23.12.2026)

#### Geändert (alle Module, Debug)
- **Bus-Zeilen im Debug in Worten statt mit Pfeil** (Rückmeldung 23.12.2026: „KNX ← 31/1/4 – was soll das bedeuten?“) – Problem: Im Debug hieß „KNX ← 31/1/4“ „vom Bus empfangen“. In „Info“ und in den Namen bedeutet „← 31/1/4“ aber das Gegenteil: vom Gerät auf den Bus. Lösung: Vor einer Gruppenadresse steht im Debug kein Pfeil mehr.
  - `Empfangen 31/1/4` (bisher `KNX ← 31/1/4`), über „Hört auch auf“: `Empfangen 31/1/9 (Hört auch auf)`
  - `Senden 31/1/4` (bisher `KNX → 31/1/4`) – auch für Zeilen wie „Gateway antwortet nicht – erneuter Versuch“
  - `Bestätigt 31/1/4` (bisher `KNX ✓ 31/1/4`) – das eigene Telegramm kam vom Gateway zurück
  - Die Zeilen aus Build 161 („Gerät → KNX“, „Gerät“, „KNX → Gerät“) bleiben. Am Verhalten ändert sich nichts.

### Build 162 (23.12.2026)

#### Neu (connect2KNX Device)
- **Group Addresses stehen im Objektbaum wie die Variablen beim Gerät** (Wunsch 23.12.2026) – Problem: Die Instanzen unter „Anzeigen“ wurden alphabetisch angelegt. Bei einem Player standen Album, Interpret und Titel deshalb verstreut, beim Gerät selbst aber beieinander. Lösung: Beim Anlegen bekommt jede Group Address die Position ihrer Gerätevariable (bei einem Gerät aus Links: die des Links), also auch dieselbe Nummer. Eine Status-Adresse bekommt dieselbe Nummer und steht direkt darunter. Hat das Gerät keine Positionen vergeben (alle 0), bleibt es bei der Reihenfolge der Liste. Schon angelegte Instanzen werden nicht umsortiert – die Position gehört nach dem Anlegen dem Nutzer. Wer die neue Reihenfolge will: Haken „Anzeigen“ raus, übernehmen, Haken wieder rein. Die Liste im Formular bleibt, wie sie ist.

### Build 161 (23.12.2026)

#### Behoben (connect2KNX Device)
- **Wert vom Bus ging nach rund zehn Sekunden noch einmal hinaus** (Fund 23.12.2026 am echten Bus: Lautstärke 10 % um 13:15:27 und 13:15:40) – Problem: Kam ein Wert vom Bus oder über „Anzeigen“ auf eine Wert-Adresse ohne eigene Status-Adresse, blieb der Merker „zuletzt gesendet“ auf dem alten Wert stehen. Die nächste Aktualisierung des Geräts sah deshalb wie eine Änderung aus, und derselbe Wert wurde noch einmal gesendet. Lösung: Was vom Bus kommt oder als Befehl hinausgeht, gilt für diese Adresse als zuletzt gesendet – auch für Texte und für „Senden ab einer Änderung von“. Mit eigener Status-Adresse ändert sich nichts.

#### Geändert (connect2KNX Device, Debug)
- **Das Debug sagt eindeutig, was aus einer Aktualisierung wurde** – Problem: „Gerät → KNX | Lautstärke (Änderung)“ stand bei jeder Aktualisierung der Gerätevariable, auch wenn der Wert gleich blieb und nichts gesendet wurde. Lösung: Ein Pfeil steht nur noch, wenn wirklich etwas in diese Richtung lief, und der Wert steht dabei:
  - `Gerät → KNX` · „Lautstärke = 10: gesendet (Änderung)“ – nur direkt vor einem Telegramm
  - `Gerät` · „Lautstärke = 10: unverändert – nicht gesendet“
  - `Gerät` · „Lautstärke = 10: Änderung kleiner als die Mindeständerung – nicht gesendet“
  - `KNX → Gerät` · „Lautstärke = 10: vom Bus ans Gerät übergeben – nicht auf den Bus zurückgesendet“ (bisher unter „Gerät“: „Wert kam vom Bus – wird nicht zurückgesendet“)
- **Verworfene Telegramme sind im Debug zu sehen** – Problem: Ein Telegramm mit falscher Länge (Build 159) wurde still übergangen. Lösung: „Lautstärke: 14 Byte passen nicht zu 5.001 (1 Byte) – nicht ausgewertet“.

### Build 160 (23.12.2026)

#### Neu – Standard für alle Module: eine Gruppenadresse, ein Datentyp
Grundlage ist das Verhalten der ETS: Ein Objekt mit anderem Datentyp lässt sich dort mit einer Gruppenadresse nicht verknüpfen; dieselbe Adresse an mehreren Objekten mit gleichem Datentyp ist erlaubt. Geprüft wird gegen andere Zeilen desselben connect2KNX Device, andere Instanzen dieser Bibliothek und die KNX-Instanzen von Symcon.

- **Anderer Datentyp auf derselben Adresse: Fehler** (Bild „Entwurf_Eine_Adresse_ein_Datentyp_2“) – Problem: Eine Adresse, die schon als Text (16.000) benutzt wurde, ließ sich bei der Lautstärke (5.001) eintragen. Lösung: Unter dem Feld steht rot „Anderer Datentyp: … ist schon bei „Album“ als 16.000 – … eingetragen. Eine Gruppenadresse – ein Datentyp.“ Im connect2KNX Device wird die Adresse mit „OK“ im Zahnrad nicht übernommen; ein Fenster zeigt beide Variablen mit ihrem Datentyp in einer Liste und sagt, welche die Adresse behält. Wer zuerst da war, behält sie. Geleert wird nichts beim Tippen.
- **Gleicher Datentyp: nur ein Hinweis, auffälliger** (Bild „Entwurf_Hinweis_als_Block“) – Problem: „· auch in: …“ aus Build 157/158 stand in derselben Zeile wie der Name aus dem Adressbuch und ging unter. Lösung: eigener Block unter dem Feld in Blau – fett „ⓘ 31/1/1 wird bereits verwendet:“, darunter je Stelle eine Zeile, zuletzt fett „Empfohlen ist eine eigene Gruppenadresse je Funktion.“ Höchstens zwei Stellen mit Namen, der Rest als Anzahl.

#### Geändert (connect2KNX Device)
- **Zeilen ruhen nur noch bei verschiedenen Datentypen** – Build 159 ließ beide Zeilen ruhen, sobald dieselbe Adresse zweimal stand, auch bei gleichem Datentyp. Das ist nach dem neuen Standard zu streng: Bei gleichem Datentyp arbeiten beide (wie in der ETS), der Überblick nennt es als Hinweis. Bei verschiedenen Datentypen bleibt es dabei: keine wird benutzt, Meldung „… ist mit verschiedenen Datentypen eingetragen: Album · Wert (16.000), Lautstärke · Wert (5.001) – wird nicht benutzt.“

### Build 159 (23.12.2026)

#### Behoben – wichtig (alle Module)
- **Telegramme mit falscher Länge wurden ausgewertet** (Vorfall 23.12.2026) – Problem: Stand eine Gruppenadresse bei zwei Variablen mit verschiedenen Datentypen – ein Text (16.000) und die Lautstärke (5.001) –, ging der Text auf den Bus, und die zweite Zeile las sein erstes Zeichen als Prozentwert: Der Player sprang auf volle Lautstärke. Ein zu langes Telegramm wurde angenommen und vorne abgeschnitten. Lösung: Jeder Datenpunkttyp hat eine feste Länge. Ein Telegramm, das nicht genau passt, gehört zu einem anderen Typ und wird nicht mehr ausgewertet – in allen Modulen, auch wenn es von einem fremden KNX-Gerät kommt.

#### Behoben (connect2KNX Device)
- **Dieselbe Gruppenadresse in zwei Funktionen wurde trotz Meldung benutzt** – Problem: Der Überblick meldete „… ist mehrfach eingetragen“, beide Zeilen arbeiteten aber weiter: Die eine hörte, was die andere sendete. Lösung: Eine Adresse, die bei zwei Variablen (oder zwei Funktionen) dieses Device steht, wird bei keiner benutzt, bis jede ihre eigene hat – auch bei gleichem Datentyp, denn zwei Sender auf einer Adresse überschreiben sich. Die Meldung sagt das jetzt: „… wird nicht benutzt. Jede Funktion braucht eine eigene Gruppenadresse; zum Mithören gibt es „Hört auch auf“.“ Dieselbe Adresse unter „Hört auch auf“ bei mehreren Zeilen bleibt erlaubt.
- **Bitte nach dem Update prüfen:** Wer in einem Device dieselbe Adresse bei zwei Variablen eingetragen hat, sieht dort jetzt die Meldung, und beide Zeilen ruhen.

### Build 158 (23.12.2026)

#### Neu (connect2KNX Device)
- **Hinweis, wenn dieselbe Adresse in zwei Zeilen desselben Device steht** (Bild 23.12.2026: Album und Interpret auf 31/1/1) – Problem: Der Hinweis „auch in“ aus Build 157 zählt die eigene Instanz nicht mit. Trug man im Device dieselbe Gruppenadresse bei einer zweiten Variable ein, kam deshalb nichts – auch nicht nach „Änderungen übernehmen“. Gerade das ist aber der Fall, der schiefgeht: Zwei Zeilen, die auf dieselbe Adresse senden, überschreiben sich auf dem Bus. Lösung: Im Zahnrad steht neben dem Adressfeld jetzt „· auch in dieser Instanz: Album“ – mit dem Namen der anderen Variable. Es zählt der Stand des offenen Formulars, also auch, was noch nicht übernommen ist. Nur ein Hinweis, nichts wird gesperrt.

### Build 157 (23.12.2026)

#### Neu (alle Module mit Adressfeldern)
- **Neben dem Adressfeld steht, wo die Adresse sonst noch verwendet wird** (Bild „Entwurf_Adresse_auch_verwendet“) – Problem: Ob eine Gruppenadresse schon in einer anderen Instanz steckt, sah man erst im Adressbuch über „Wo verwendet? …“. Gerade bei Testadressen trägt man leicht eine ein, die schon belegt ist. Lösung: Hinter dem Namen aus dem Adressbuch (oder „nicht im Adressbuch“) steht jetzt „· auch in: Name (Instanz-Nummer)“, bei mehreren „… und 2 weiteren“. Gezählt werden die Instanzen dieser Bibliothek und die KNX-Instanzen von Symcon samt ihren weiteren Rückmeldeadressen; die eigene Instanz zählt nicht, Skripte werden nicht durchsucht. Es ist nur ein Hinweis – nichts wird gesperrt. Ohne Adressbuch-Instanz gibt es ihn nicht.

### Build 156 (23.12.2026)

#### Behoben (connect2KNX Device)
- **Zahnrad: „Aktueller Wert '' ist nicht verfügbar“ beim Datentyp** (Bild 23.12.2026) – Problem: Stand eine Variable schon vor Build 154 in der Liste, hatte ihre Zeile keinen Datentyp gespeichert. Das Zahnrad bot nach dem Update den neuen Vorschlag an (z. B. 5.001 für die Lautstärke), die Zeile selbst war aber noch leer – das Feld „Datentyp“ blieb leer mit roter Meldung. Lösung: Beim Öffnen des Formulars bekommen Zeilen ohne Datentyp und ohne Adresse den Vorschlag, genau wie neue Zeilen. Zeilen mit Adresse und Zeilen mit gewähltem Datentyp bleiben unberührt.

### Build 155 (23.12.2026)

#### Neu (connect2KNX Device)
- **Knopf „Name vom Gerät übernehmen“** neben dem Namen der Instanz (Bild „Entwurf_Name_vom_Geraet“) – Problem: Ein neuer Device heißt „connect2KNX Device“; den Namen des Geräts musste man abtippen. Lösung: Ein Klick, und der Device heißt wie das gewählte Gerät, z. B. „Wohnzimmer“. Danach lässt sich der Name im Feld weiter ändern. Von selbst ändert er sich nie – auch nicht, wenn das Gerät später umbenannt wird. Ohne gewähltes Gerät ist der Knopf grau.

#### Geändert (alle Module)
- **„Name der Instanz“ heißt jetzt „Name dieser Instanz“** – Problem: Direkt darüber steht im Device „Gerät (Instanz)“; welcher Name gemeint ist, war nicht eindeutig. Lösung: „dieser“ – gemeint ist das Formular, in dem man gerade ist. In allen Modulen gleich.

#### Berichtigt (Changelog)
- Der Hinweis „Bitte nach dem Update prüfen“ bei Build 154 ist gestrichen: Eine Zeile mit Gruppenadresse, aber ohne Datentyp, kann nicht entstehen – ohne Datentyp sind die Adressfelder im Zahnrad gesperrt.

### Build 154 (23.12.2026)

#### Behoben (connect2KNX Device, connect2KNX Variable)
- **Kein Datentyp-Vorschlag bei Variablen mit klassischem Profil** – Problem: Bei einer Lautstärke in % oder einer Wiedergabesteuerung stand „hat keine Einheit – bitte wählen“, obwohl Symcon „22 %“ und „Stop“ anzeigt. Für Variablen mit einem klassischen Profil meldet Symcon eine Darstellung, die nur auf das Profil verweist; darin stehen weder Einheit noch Auswahlliste, und das Profil dahinter wurde nicht gelesen. Betroffen waren alle Module, die ihre Variablen mit Profilen anlegen. Lösung: Verweist die Darstellung auf ein Profil, kommen Einheit, Minimum, Maximum und Auswahlliste aus dem Profil. Lautstärke wird so 5.001, eine Wiedergabesteuerung 5.010 – und für Variablen mit Auswahlliste gibt es im Zahnrad jetzt auch „Feste Werte per Taster“.

#### Geändert
- **Liste „Instanz hinzufügen“:** Bei der einzelnen Szene steht jetzt „connect2KNX Scene (legt der Scene Actuator an)“ – wie bei der Group Address. Der Modulname und bestehende Instanzen bleiben unverändert.

### Build 153 (21.12.2026)

#### Geändert (KNX-Adressbuch)
- **„Wo verwendet? …“ geht jetzt immer** – Problem: Der Knopf war grau, solange keine Zeile markiert war. Eine Adresse, die nicht im Adressbuch steht, hat aber keine Zeile – man kam nur über einen Umweg ins Fenster (erst eine bekannte Adresse öffnen, dann die gesuchte eintippen). Lösung: Der Knopf ist immer aktiv. Er öffnet das Fenster mit der markierten Zeile, sonst mit der vollständigen Adresse aus dem Suchfeld, sonst mit leerem Feld zum Eintippen. „Bearbeiten“ und „Löschen“ bleiben grau, bis eine Zeile markiert ist.
- **Der Haken „Auch KNX-Instanzen von Symcon durchsuchen“ bleibt gesetzt,** solange das Formular offen ist – Problem: Er war bei jedem Öffnen des Fensters wieder aus. Lösung: Die zuletzt gewählte Stellung gilt weiter; ein neu geöffnetes Formular beginnt wieder ohne Haken.

### Build 152 (21.12.2026)

#### Geändert (KNX-Adressbuch)
- **„Wo verwendet?“: Text in der Spalte „Feld“ gekürzt** – Problem: Bei einer weiteren Rückmeldeadresse einer KNX-Instanz war der Text zu lang und wurde abgeschnitten („… – weitere Rück…“). Lösung: Dort steht jetzt kurz „KNX DPT 9 – weitere Rückmeldeadresse“. Die Zeile für die Gruppenadresse selbst bleibt „KNX-Instanz von Symcon (KNX DPT 9)“.

### Build 151 (21.12.2026)

#### Behoben (KNX-Adressbuch)
- **„Wo verwendet?“ fand keine KNX-Instanzen von Symcon** – Problem: Der Haken „Auch KNX-Instanzen von Symcon durchsuchen“ brachte keinen Treffer, weil die Adresse dort in anderen Feldern steht als angenommen. Lösung: Die Felder sind an einer echten KNX-Instanz abgelesen. Gefunden werden jetzt die Gruppenadresse und die weiteren Rückmeldeadressen (Knopf „Mehr?“) einer KNX-Instanz; in der Spalte „Feld“ steht z. B. „KNX-Instanz von Symcon (KNX DPT 9)“, bei einer weiteren Rückmeldeadresse mit dem Hinweis darauf. Skripte werden nicht durchsucht.

### Build 150 (21.12.2026)

#### Behoben (alle Module)
- **Glatte Kommazahlen wurden bei jeder Aktualisierung neu gesendet** (gemeldet im Forum) – Problem: Bei einem Gleitkomma-Datentyp (9.x, 14.x) ging ein Wert ohne Nachkommastelle – 46 °C, ein Zustand 6, 1200 W – jedes Mal neu auf den Bus, wenn das Gerät seine Variable aktualisierte, auch ohne Änderung. Aktualisiert ein Gerät alle 43 Sekunden, kam der Wert alle 43 Sekunden. Werte mit Nachkommastelle (45,8 °C) waren nicht betroffen. Ursache: Der zuletzt gesendete Wert wird gemerkt, dabei wird aus 46,0 eine 46 – und der Vergleich hielt beide für verschieden. Lösung: Zahlen werden als Zahl verglichen. Ein unveränderter Wert geht nur noch einmal raus; zyklisches Senden, Senden beim Start und „Jetzt senden“ bleiben, wie sie sind.
- **Eigenes Telegramm bei glatten Kommazahlen** – Problem: Derselbe Vergleich steckte in der Erkennung des eigenen Telegramms, das über das Gateway zurückkommt. Lösung: Auch dort werden Zahlen als Zahl verglichen.

#### Geändert (Diagnose der Sendeversuche)
- **Meldung nur noch einmal je Vorfall** – Problem: Nach einer Zeitüberschreitung am Gateway beobachtet die Diagnose die Adresse und schreibt ins Meldungsfenster. Die Beobachtung lief weiter, solange derselbe Wert gesendet wurde. Bei zyklisch gesendeten Werten erschienen dadurch bei jedem Senden zwei Zeilen, und ein einziges doppeltes Telegramm wurde endlos als „DOPPELT“ gemeldet. Lösung: Sobald das Ergebnis feststeht (doppelt oder nicht), endet die Beobachtung. Die Diagnose selbst bleibt eingeschaltet.

### Build 149 (21.12.2026)

#### Neu (connect2KNX Device)
- **Geräte, die ihre Variablen selbst beschreiben (connect2KNX-Schnittstelle)** – Problem: Den Datentyp konnte das Device nur aus der Darstellung einer Variable ableiten. Bei Zuständen, die als Zahl gemeldet werden, oder Zahlen ohne Einheit stand „Bitte wählen“, und was die Zahlen eines Zustands bedeuten, musste man im Modul nachsehen. Lösung: Ein Modul kann die Methode `GetKNXDescription()` anbieten und sagen, was jede Variable ist (Rolle) und was die Zahlenwerte bedeuten. Das Device nutzt das so:
  - **Datentyp-Vorschlag aus der Rolle** für neue Zeilen und für Zeilen ohne Datentyp und ohne Gruppenadresse.
  - **Werteliste im Zahnrad** bei Zuständen und Auswahlen: „0 = Offline · 1 = Kein Fahrzeug · 3 = Lädt …“.
  - **Hinweis unter der Geräte-Auswahl:** „Dieses Gerät beschreibt seine Variablen selbst (Wallbox): 28 erkannt – ihre Datentypen kommen vom Gerät.“
  - Zeilen mit Gruppenadresse behalten ihren Datentyp. Adressen werden nicht eingetragen, Zeilen nicht von selbst aktiviert.
  - Gefragt wird das Gerät nur, wenn ein Formular gebaut wird, nie im laufenden Betrieb. Liefert es nichts, Unbrauchbares oder einen Fehler, gilt es als Gerät ohne Schnittstelle.
  - Für Geräte ohne Schnittstelle ändert sich nichts.

#### Dokumentation
- **SCHNITTSTELLE.md** neu im Repo: Beschreibung für Modul-Entwickler mit allen Rollen, der neuen Rolle `status` (Zustand als Zahl) und dem Feld `values` (Bedeutung der Zahlenwerte).
- README: Abschnitt „Geräte, die ihre Variablen selbst beschreiben“ beim connect2KNX Device.
- TODO: Notiz „Wallbox am Bus – übliche Objekte und Datentypen“.

#### Intern
- Neue Datei `libs/C2KRoles.php` (Beschreibung holen und prüfen, Rolle → Datentyp, Werteliste).

### Build 148 (20.12.2026)

#### Geändert
- **Sonderfall aus Build 147 zurückgenommen: „Hört auch auf“ richtet sich wieder nur nach der Richtung, nicht nach dem Datentyp** – Problem: Bei Text war der Block ohne Einträge ausgeblendet, bei allen anderen Datentypen nicht – gleiche Richtung, anderes Formular. Der Block stand bei einer Text-Zeile nur, weil die Richtung „KNX ↔ Symcon“ war. Lösung: Sonderfall entfernt (Device und Variable). Wer einen Text nur anzeigt, stellt „Symcon → KNX“ ein – dann ist der Block weg.
- **connect2KNX Variable: Abschnitt „2 · Hört auch auf“ ist bei „nur Gerät → KNX“ ausgeblendet** – Problem: Der Abschnitt stand immer da, auch wenn die Instanz nur sendet und auf nichts hört; im Device ist der Block in dieser Richtung seit Build 133 weg. Lösung: Gleiches Verhalten in der Variable, auch wenn die Richtung im offenen Formular wechselt. Einträge bleiben gespeichert.

### Build 147 (20.12.2026)

#### Behoben (connect2KNX Device)
- **„Jetzt senden“ schickte bei „Seiten im Wechsel“ nur Seite 1** – Problem: Der Test-Knopf sendet je Zeile ein Telegramm am normalen Sendeweg vorbei; der Wechsel der Seiten startete dabei nicht, es sah aus, als ginge er nicht. Lösung: Bei einer Text-Zeile laufen nach Seite 1 die übrigen Seiten wie bei einem neuen Text.

#### Geändert (connect2KNX Device, connect2KNX Variable)
- **„Nächste Seite nach (Sekunden)“** – Problem: Das „s“ stand am rechten Rand des Felds direkt vor den Durchläufen, man las „s 2“. Lösung: Die Einheit steht in der Beschriftung, das Feld hat kein Suffix mehr.
- **„Hört auch auf“ beim Datentyp Text nur noch, wenn dort schon etwas eingetragen ist** – Problem: Der Block bzw. Abschnitt stand bei jeder beschreibbaren Text-Variable, obwohl mehrere Adressen, die denselben Text setzen, praktisch nie vorkommen. Lösung: Ohne Einträge ausgeblendet; vorhandene Einträge bleiben sichtbar und arbeiten weiter.

#### Bestätigt am echten Bus (20.12.2026)
- Build 146: Textänderung startet den Wechsel sofort, Takt 3 s und 2 Durchläufe stimmen, am Ende bleibt Seite 1 stehen; Leseanfrage wird nach rund 40 ms mit Seite 1 beantwortet, danach ein voller Durchlauf.

### Build 146 (20.12.2026)

#### Neu (connect2KNX Device, connect2KNX Variable)
- **Text länger als 14 Zeichen** – Problem: Ein Text-Telegramm fasst 14 Zeichen, längere Texte (Titel vom Player) wurden einfach nach dem 14. Zeichen abgeschnitten. Lösung: Beim Datentyp Text steht in Abschnitt 1 unter „Richtung“ ein eigener Block (Device: im Zahnrad der Text-Zeile):
  - **Kürzen mit „...“** (Vorgabe): 11 Zeichen und drei Punkte, z. B. „Bohemian Rh...“.
  - **Seiten im Wechsel:** an Wortgrenzen in Seiten zu höchstens 14 Zeichen geteilt; Seite 1 sofort, die nächsten im Abstand „Nächste Seite nach“ (1–60 s, Vorgabe 3 s). Nach den „Durchläufen“ (Vorgabe 2, 0 = dauernd) bleibt Seite 1 stehen. Ein neuer Text beginnt sofort von vorn; wird die Variable nur aktualisiert, läuft der Wechsel weiter.
  - **Zusätze weglassen:** entfernt Klammern samt Inhalt und „feat. …“, bevor gekürzt oder geteilt wird. Anfangs aus.
  - **Beispiel im Formular:** ein Beispieltext und fett, was mit den gewählten Einstellungen auf den Bus geht – ändert sich mit jeder Einstellung.
  - **Leseanfrage:** Die Antwort ist Seite 1, danach laufen die übrigen Seiten noch einmal durch.
  - Der Block erscheint nur, wenn gesendet wird. Typografische Zeichen, die DPT 16 nicht kennt („…“, „–“, typografische Anführungszeichen), werden durch einfache ersetzt.

#### Geändert
- **Lange Texte enden jetzt mit „...“** – bisher hart nach 14 Zeichen abgeschnitten („Ein ziemlich l“), jetzt „Ein zieml...“. Texte bis 14 Zeichen gehen unverändert auf den Bus.

#### Behoben
- **Text über KNX-Instanzen wurde nicht geschrieben** – Problem: Beim Schreiben in die Variable einer KNX-Instanz wurden alter und neuer Wert als Zahl verglichen; zwei Texte galten damit immer als gleich, ein neuer Text ging nur bei erzwungenem Senden raus. Lösung: Texte werden als Text verglichen (auch beim Erkennen des eigenen Echos).

#### Intern
- Neue Datei `libs/C2KText.php` (Rechnen, Formularfelder, Ablauf der Seiten über den Timer „Text“) – gemeinsam für Device und Variable; eine weitere Art ist ein weiterer Eintrag.
- TODO: veraltete Hinweise zu RGBW/TW berichtigt (Sperre und Tag/Nacht aus einer Symcon-Variable gibt es dort seit Build 84/85).

### Build 145 (20.12.2026)

#### Behoben (alle Module mit Datentyp-Auswahl)
- **Einträge der Datentyp-Auswahlen brachen um** – Problem: Die aufgeklappte Liste ist so breit wie ihr längster Eintrag; sobald die Bildlaufleiste dazukommt, brechen die längsten Einträge in zwei Zeilen um. Breite des Felds und kürzere Namen ändern daran nichts. Lösung: Die Namen stehen mit geschützten Leerzeichen in der Liste, hinter Gedankenstrich, Bindestrich und Schrägstrich steht ein unsichtbarer Wortverbinder – der Browser darf sie nicht mehr umbrechen (Versuch aus Build 143/144, jetzt überall). Betroffen: Variable (Datentyp und Bedeutung), Device (Datentyp, Dimmen relativ, Auslöser), Szenen-Assistent, Adressbuch und Wetterstation. Nur die Anzeige ist betroffen, gespeichert werden weiter die Nummern.

### Build 144 (20.12.2026)

#### Versuch (connect2KNX Variable)
- **Auswahl „Datentyp“ brach hinter dem Gedankenstrich um** – Problem: Mit den geschützten Leerzeichen aus Build 143 brach der Browser stattdessen direkt hinter dem Gedankenstrich um („9 –“, darunter „2 Byte Gleitkomma“). Lösung: Hinter jedem Gedankenstrich dieser Auswahl steht ein unsichtbarer Wortverbinder (U+2060), der den Umbruch dort verbietet.

### Build 143 (20.12.2026)

#### Versuch (connect2KNX Variable)
- **Auswahl „Datentyp“: Einträge sollen nicht mehr umbrechen** – Problem: Die aufgeklappte Liste ist so breit wie ihr längster Eintrag; sobald die Bildlaufleiste dazukommt, brechen die längsten Einträge um („9 – 2 Byte Gleitkomma“, „14 – 4 Byte Gleitkomma“, „16 – Text (14 Zeichen)“). Breite des Felds und kürzere Namen ändern daran nichts. Lösung (Tipp aus dem Forum): Die Namen dieser einen Auswahl stehen mit geschützten Leerzeichen in der Liste, der Browser darf sie nicht umbrechen. Nur die Anzeige ist betroffen, gespeichert wird weiter die Nummer. Bewährt es sich, folgen die anderen Datentyp-Auswahlen.

### Build 142 (20.12.2026)

#### Behoben (connect2KNX Variable)
- **Auswahl „Datentyp“ brach bei zwei Einträgen weiter um** – Problem: Die aufgeklappte Liste ist im Formular rund 230 Pixel breit, unabhängig von der Breite des Felds; „12 – 4 Byte (ohne Vorzeichen)“ und „13 – 4 Byte (mit Vorzeichen)“ passten nicht hinein. Lösung: „12 – 4 Byte (ab 0)“ und „13 – 4 Byte (±)“, passend zu „7 – 2 Byte (0–65535)“ und „8 – 2 Byte (±32767)“. Das Feld ist wieder 300 Pixel breit, die Verbreiterung aus Build 141 hat nichts gebracht.

### Build 141 (20.12.2026)

#### Geändert (connect2KNX Variable, abgestimmt 20.12.2026)
- **Auswahl „Datentyp“ bricht nicht mehr um** – Problem: Die Namen der Haupttypen („5 - 1 Byte ohne Vorzeichen“) waren länger als die aufgeklappte Liste breit ist und standen zweizeilig da. Lösung: kürzere Namen mit demselben Strich wie bei der Bedeutung daneben („5 – 1 Byte (0–255)“, „9 – 2 Byte Gleitkomma“ …) und das Feld 420 statt 300 Pixel breit. Die Auswahl in zwei Stufen (Datentyp, dann Bedeutung) bleibt.

### Build 140 (20.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 20.12.2026)
- **„Gerät öffnen“ nach oben, nicht bei Dummy-Modulen** – Problem: Unter der Variablenliste stand der Knopf „„Name“ öffnen“ – am falschen Ort, laut im Aussehen, und bei einem Dummy-Modul führte er auf eine leere Seite („Das Modul hat keine Eigenschaftsseite“). Lösung: Der Knopf heißt „Gerät öffnen“ und steht oben im Bereich „Gerät und Anbindung“ neben der Auswahl des Geräts. Ist das Gerät ein Dummy-Modul, gibt es ihn nicht.

#### Geändert (connect2KNX Scene Actuator, abgestimmt 20.12.2026)
- **Abschnitt 2 „Szenen“ immer offen, Abschnitt 1 zu, sobald eingerichtet** – Problem: Die Szenenliste, mit der man arbeitet, war zugeklappt, sobald Szenen darin standen; die Szenen-Adresse, die man nur einmal einträgt, stand dagegen immer offen darüber. Lösung: umgekehrt – Abschnitt 1 klappt zu, sobald die Adresse eingetragen ist (die Überschrift zeigt sie), Abschnitt 2 ist immer offen.

### Build 139 (20.12.2026)

#### Geändert (alle Module mit „Auswählen“, abgestimmt 20.12.2026, Bild „Build139_Auswahlfenster_Frage“)
- **Auswahlfenster: Frage statt zweitem Knopf** – Problem: Neben „Gewählt: …“ stand seit Build 138 ein zweiter Knopf „Übernehmen“, doppelt zum Knopf unten im Fenster. Lösung: kein zweiter Knopf. Unter der Liste steht in normaler Schrift „Diese Adresse übernehmen?“ und darunter fett die Adresse mit vollem Namen und Datentyp; geantwortet wird mit „Abbrechen“ oder „Übernehmen“ unten.

### Build 138 (20.12.2026)

#### Neu (alle Module mit „Auswählen“, abgestimmt 20.12.2026, Bild „Build138_Auswahlfenster_Gewaehlt“)
- **„Gewählt: …“ unter der Liste im Auswahlfenster** – Problem: Nach dem Anklicken einer Zeile war nur die graue Markierung zu sehen, lange Namen sind in der Tabelle abgeschnitten – man sah nicht sicher, was „Übernehmen“ einträgt. Lösung: Unter der Liste steht fett „Gewählt: 15/3/111 – voller Name · 13.013 – Wirkenergie (kWh)“, daneben der Knopf „Übernehmen“. Die Zeile wechselt mit jedem Klick und verschwindet bei einer neuen Suche; das Suchfeld bleibt unverändert.

### Build 137 (20.12.2026)

#### Neu (alle Module mit „Auswählen“, abgestimmt 20.12.2026)
- **Spalte „Verwendet“ im Auswahlfenster** – Problem: Beim Zuordnen einer Reihe von Adressen (z. B. Leistung 1 bis 4) war nicht zu sehen, welche schon vergeben ist. Lösung: Spalte „Verwendet“ mit der Anzahl („–“, „1×“, „2×“). Andere Instanzen zählen nach dem gespeicherten Stand, die eigene nach dem offenen Formular – auch was noch nicht übernommen ist; im connect2KNX Device alle Zeilen der Liste samt dem offenen Zahnrad.

#### Geändert (alle Module mit „Auswählen“)
- **Getippte Adresse mit unpassendem Datentyp wird nicht mehr angeboten** – Problem: Eine vollständig getippte Adresse stand immer oben in der Liste, auch wenn ihr Datentyp im Adressbuch nicht zum Feld passte (9.001 für ein 14.x-Feld); übernommen meldete das Gerät sie dann als Fehler. Lösung: Sie erscheint nicht mehr und lässt sich auch nicht über „Übernehmen“ eintragen; über der Liste steht der Grund. Getippte Adressen, die nicht im Adressbuch stehen, bleiben wählbar.

### Build 136 (20.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 20.12.2026 – Rückmeldung aus dem Test)
- **Anzeige-Instanzen ohne Adresse im Namen** – Problem: Die Instanzen unter dem Device hießen „Vorlauf MK1 10/0/11“, die Adresse steht aber schon in der Spalte „Info“ – doppelt, und nach einer geänderten Adresse im Namen veraltet. Lösung: Neu angelegte Instanzen heißen wie die Variable („Vorlauf MK1“, Status: „Vorlauf MK1 (Status-GA)“). Bestehende Namen bleiben – sie gehören dem Nutzer, umbenennen von Hand.
- **Datentyp-Namen bei Dimmen und festen Werten mit Komma** – Problem: Seit Build 135 standen zwei Striche in einer Zeile („1.001 – Schalten – nur „Ein“ zählt“). Lösung: „1.001 – Schalten, nur „Ein“ zählt“, „1.017 – Auslöser, jedes Telegramm“, „3.007 – Dimmen relativ, gedrückt halten“.

### Build 135 (20.12.2026)

#### Geändert (alle Module, abgestimmt 20.12.2026)
- **Strich zwischen Nummer und Name** – Problem: Seit Build 134 standen Nummer und Name nur mit Leerzeichen hintereinander („5.001 Prozent (0–100 %)“), das las sich schlechter als vorher. Lösung: wieder mit Strich, „5.001 – Prozent (0–100 %)“ – überall, wo ein Datentyp gewählt oder genannt wird.

### Build 134 (20.12.2026)

#### Geändert (alle Module, abgestimmt 20.12.2026 – Rückmeldung aus dem Test)
- **Datentypen mit der Nummer vorne, wie in der ETS** – Problem: In den Auswahlen stand die Bedeutung vorne („Temperatur (°C) – 9.001“), in kleinen Auswahlen die Nummer in Klammern dahinter; in der ETS sucht man nach der Nummer. Lösung: Überall, wo ein Datentyp gewählt oder genannt wird, steht jetzt „9.001 Temperatur (°C)“ – Datentyp in Device und Variable (auch in den Überschriften der Abschnitte und im Datentyp-Helfer), Dimmen und feste Werte im Device, Szenen, Wetterstation und die Angaben im Adressbuch. Feldnamen wie „Schalten (DPT 1.001)“ bleiben.
- **Szenen: gleiche Namen wie in den anderen Modulen** – Problem: Die Auswahl im Szenen-Assistenten hatte eigene Bezeichnungen. Lösung: Namen aus der gemeinsamen Liste; nur wo diese für eine kurze Auswahl nicht eindeutig ist (viermal „Zählimpulse“), steht der Bereich dabei, z. B. „7.001 Zählimpulse (0–65535)“.

#### Geändert (connect2KNX Scene)
- **Assistent fragt den Datentyp nur, wenn nötig** – Problem: Bei „KNX-Wert senden“ stand das Feld „Datentyp“ schon da, bevor eine Adresse gewählt war, und sah nach Pflicht aus. Lösung: Das Feld erscheint erst, wenn eine Adresse gewählt ist, die das Adressbuch nicht oder ohne sendbaren Datentyp kennt. Mit Adressbuch sieht man es im Normalfall nicht.

### Build 133 (20.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 20.12.2026)
- **„Hört auch auf“ nur, wenn auch gehört wird** – Problem: Bei Richtung „Symcon → KNX“ standen Liste und Knöpfe von „Hört auch auf“ im Zahnrad, obwohl in dieser Richtung nichts vom Bus übernommen wird. Lösung: Der Block ist bei „Symcon → KNX“ ausgeblendet und erscheint sofort wieder, wenn die Richtung umgestellt wird. Schon eingetragene Adressen bleiben gespeichert.

### Build 132 (20.12.2026)

#### Neu (Anleitung, keine Änderung an den Modulen)
- **Kurzanleitung EINSTIEG.md** – Problem: Für den Einstieg gab es nur das ausführliche README und drei Zeilen in TESTEN.md. Lösung: eine Seite mit Modulwahl, Vorbereitung (Adressbuch), der ersten Lampe Schritt für Schritt, „Läuft es?“ und den häufigsten Stolpersteinen, dazu drei schematische Bilder (docs/). Verweis oben im README und in TESTEN.md. Die Kurzanleitung nennt bewusst keine Build-Nummern und wird bei jeder Änderung an der Bedienung mit angepasst.

### Build 131 (20.12.2026)

#### Behoben (connect2KNX Device)
- **„Hört auch auf“ wurde im Zahnrad nicht gespeichert** – Problem: Seit Build 130 haben die Spalten Gruppenadresse und KNX-Instanz der Liste kein Bearbeiten-Feld mehr; ohne das speichert Symcon eine Spalte nur, wenn sie ausdrücklich als zu speichern markiert ist. Beim OK kamen die Zeilen leer an, nach dem Schließen waren die Adressen weg. Lösung: beide Spalten als zu speichern markiert; das Speichern beim OK nimmt die Zeilen außerdem in jeder Form an, in der Symcon sie übergibt.

#### Geändert (connect2KNX Device und connect2KNX Variable)
- **Feld „oder Gruppenadresse eintippen“ breiter** – Problem: Die Beschriftung wurde abgeschnitten. Lösung: 280 statt 200 Pixel.

### Build 130 (20.12.2026)

#### Geändert (connect2KNX Device und connect2KNX Variable, abgestimmt 20.12.2026, Bild „Build130_Hoert_auch_auf_Eintippen“)
- **„Hört auch auf“: Eintippen im Feld statt in der Zeile** – Problem: „Adresse eintippen“ hängte eine leere Zeile an; bearbeiten ging nur über ein Zahnrad je Zeile, und „31 2 45“ blieb so stehen, ohne Namen. Lösung: Die Liste zeigt nur an (nur Mülleimer, kein Zahnrad). Neben „Aus Adressbuch hinzufügen …“ das Feld „oder Gruppenadresse eintippen“ mit „Hinzufügen“: Adresse einheitlich (31 2 46 → 31/2/46), Name aus dem Adressbuch, Feld danach leer. Ungültige, doppelte oder schon oben als Wert-/Status-GA eingetragene Adressen werden nicht angehängt, ein Satz unter dem Feld sagt warum. Über KNX-Instanzen: Auswahl einer KNX-Instanz + „Hinzufügen“, die Liste zeigt den Namen der Instanz. Bestehende Einträge wie „31 2 45“ erscheinen einheitlich als 31/2/45.

### Build 129 (20.12.2026)

#### Behoben (connect2KNX Device und connect2KNX Variable)
- **„Hört auch auf“ behielt nur die zuletzt hinzugefügte Adresse** – Problem: Die Knöpfe „Adresse eintippen“ und „Aus Adressbuch hinzufügen …“ gaben die Liste des offenen Fensters so weiter, wie Symcon sie übergibt – als Objekt. Davon kam nichts an, das Modul nahm den gespeicherten Stand und hängte nur die neue Zeile an; was seit dem Öffnen dazukam, war weg. Lösung: Die Knöpfe lesen die Liste Zeile für Zeile aus und geben sie als einfache Liste weiter, ebenso das Speichern beim OK im Zahnrad. Wird der letzte Eintrag gelöscht, ist die Liste danach auch gespeichert leer.

### Build 128 (20.12.2026)

#### Geändert (connect2KNX Device und connect2KNX Variable, abgestimmt 20.12.2026, Bild „Build127_Hoert_auch_auf_Knoepfe“, Vorschlag B)
- **Knöpfe bei „Hört auch auf“ nebeneinander** – Problem: Das eingebaute „Hinzufügen“ der Liste sitzt bei Symcon fest rechts unten, „Aus Adressbuch hinzufügen …“ stand darunter mit großer Lücke. Lösung: Liste ohne eingebautes „Hinzufügen“, darunter nebeneinander „Aus Adressbuch hinzufügen …“ und „Adresse eintippen“ (hängt eine leere Zeile an, getippt wird in der Zeile; über KNX-Instanzen „KNX-Instanz hinzufügen“). Löschen bleibt der Mülleimer in der Zeile. Eine leer gelassene Zeile nimmt das Device beim Speichern nicht mit, in der Variable meldet der Überblick „Es fehlt die Gruppenadresse“.

### Build 127 (20.12.2026)

#### Behoben (connect2KNX Device)
- **Zahnrad ließ sich bei Variablen mit Aktion nicht öffnen** – Problem: Seit Build 126 kam bei schaltbaren Variablen (z. B. „… Status“) „Konnte Formular nicht laden – SyntaxError: Unexpected end of JSON input“. Die Liste „Hört auch auf“ im Zahnrad hatte in der Geräteliste keine passende Spalte, Symcon erwartete ihren Wert dann als Text. Lösung: unsichtbare Spalte „Listen“ vom Typ Liste in der Geräteliste – so steht der Wert als Liste in der Zeile, wie es Symcon für Listen im Zahnrad-Dialog vorsieht.

### Build 126 (20.12.2026)

#### Neu (connect2KNX Device, abgestimmt 20.12.2026, Bild „Build126_Hoert_auch_auf_schlank“)
- **Hört auch auf** – Problem: Im Device ließ sich eine Zeile nicht auf weitere Adressen (z. B. Zentral-Aus) hören lassen. Lösung: Im Zahnrad, Abschnitt 1, unter Wert-GA und Status-GA die Liste „Hört auch auf“ – wie in der ETS gleicher Datentyp, nur hören (Schreiben setzt die Variable; nie senden, keine Antwort auf Leseanfragen). „Aus Adressbuch hinzufügen …“ zeigt nur passende Adressen, Spalte „Name im Adressbuch“. In der Liste „hört auch auf N“. Über KNX-Instanzen mit KNX-Instanz statt Adresse.

#### Geändert (connect2KNX Variable)
- **Hört auch auf schlank wie in der ETS** – Problem: „Datentyp“, „Hört auf Wert“ und „Gerät bekommt“ gingen über die ETS hinaus (Szenen gehören in den Szenenaktor). Lösung: Abschnitt „2 · Hört auch auf (Zentral, Gruppen)“ nur noch mit Gruppenadresse und Name im Adressbuch, gleicher Datentyp wie oben; „Aus Adressbuch hinzufügen …“ zeigt nur passende Adressen. Einträge aus früheren Builds mit anderem Datentyp, „Hört auf Wert“ oder „Gerät bekommt“ bleiben gespeichert, sind aber gesperrt (Zeile rot mit Grund, Satz im Überblick) – die Instanz läuft weiter, gelöscht wird nichts von selbst.
- Adressbuch „Wo wird die Adresse verwendet?“ nennt „Hört auch auf, Zeile N“.

### Build 125 (20.12.2026)

#### Behoben (connect2KNX Device, Test 20.12.2026)
- **Neuer Device: nach dem Wählen der Instanz alle Zeilen rot** – Problem: Die Prüfung „gehört nicht zum Gerät“ (seit Build 114) verglich im offenen Formular mit dem gespeicherten Gerät – vor dem ersten Übernehmen ist dort noch keins, also galt jede Variable als fremd. Lösung: Im Formular (Liste, Zahnrad, „Zeile löschen“) zählt das gerade gewählte Gerät; Prüfung und Group Addresses zur Laufzeit weiter das gespeicherte.

### Build 124 (19.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 19.12.2026)
- **Haken folgen den Gruppenadressen** – Problem: Zeilen ohne Gruppenadresse standen mit „Anzeigen“ (und nach dem Einlesen früher auch „Aktiv“) da, obwohl sie nichts tun; nach dem Eintragen einer Adresse musste man „Aktiv“ selbst setzen. Lösung: Neue Zeilen kommen ohne beide Haken. Die erste Gruppenadresse im Zahnrad setzt „Aktiv“ und „Anzeigen“, das Leeren aller Adressen nimmt beide weg – nur beim Wechsel, eine bewusst pausierte Zeile bleibt pausiert. Bestehende Zeilen bleiben, bis sie im Zahnrad geändert werden.

### Build 123 (19.12.2026)

#### Behoben (connect2KNX Device, Test 19.12.2026)
- **„Aktiv“ raus nimmt „Anzeigen“ jetzt wirklich mit** – Problem (Builds 120–122): Die Logik hing an einem onChange der Listenspalten; das gibt es in Symcon nicht. Ein Haken in einer CheckBox-Spalte löst laut Doku onEdit aus (ohne Dialog). Lösung: Die Logik sitzt jetzt in onEdit – demselben Weg, über den auch das Zahnrad nach „OK“ meldet. Debug „Liste“ zeigt je Klick „Aktiv an → aus, Anzeigen an → aus“.

### Build 122 (19.12.2026)

#### Behoben (connect2KNX Device, Test 19.12.2026)
- **Haken „Aktiv“/„Anzeigen“ kamen ohne Zeilendaten beim Modul an** – Problem: Der Klick auf einen Haken in der Liste reichte die Zeile nicht durch (im Debug fehlte jede „Liste“-Zeile), deshalb ging „Anzeigen“ mit „Aktiv“ nicht mit raus. Lösung: Der Haken reicht die Daten Feld für Feld durch – wie die Knöpfe unter der Liste. Das Debug „Liste“ sagt zuerst, was angekommen ist.

### Build 121 (19.12.2026)

#### Behoben (connect2KNX Device, Test 19.12.2026)
- **„Aktiv“ raus nahm „Anzeigen“ in der Konsole nicht mit** (Build 120) – Problem: Die ganze Liste neu zu setzen, während in ihr ein Haken geklickt wird, nimmt die Konsole nicht an; „Anzeigen“ blieb stehen und wurde so übernommen. Lösung: Nur die eine Zelle wird gesetzt (Punkt-Schreibweise `values.N.Show`), dazu ein Debug-Eintrag „Liste“, was beim Klick ankam.

### Build 120 (19.12.2026)

#### Geändert (connect2KNX Device, Test 19.12.2026)
- **Haken „Aktiv“ raus nimmt „Anzeigen“ mit** – Problem: Ohne „Aktiv“ blieb „Anzeigen“ gesetzt, die Group Address verschwand aber beim Übernehmen – der Haken zeigte etwas, das es nicht gab. Lösung: Wird „Aktiv“ abgehakt, geht „Anzeigen“ sofort in der Liste mit raus (vor dem Übernehmen, sichtbar und änderbar). Ausnahme: Wird die Variable „Wert“ einer Group Address der Zeile archiviert, bleibt „Anzeigen“ gesetzt – die Instanz bleibt wegen des Verlaufs stehen. „Aktiv“ wieder an setzt „Anzeigen“ nicht von selbst.

### Build 119 (19.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 19.12.2026)
- **„Gruppenadresse zuordnen …“ unter der Liste entfernt** – Problem: Der Knopf konnte nichts, was das Zahnrad nicht auch kann; im Fenster musste man erst wählen, wofür die Adresse ist, ohne Datentyp und Abschnitt vor Augen. Lösung: Adressen kommen nur noch über das Zahnrad („Auswählen“ neben jedem Feld – passender Datentyp, mit dem Namen der Variable gesucht). Unter der Liste steht nur noch „„Gerät“ öffnen“, bei einer gesperrten Zeile nur „Zeile löschen …“.

### Build 118 (19.12.2026)

#### Geändert (connect2KNX Device, Test 19.12.2026)
- **Gesperrte Zeile markiert: nur „Zeile löschen …“** – Problem: Daneben standen weiter „Gruppenadresse zuordnen“ (grau) und „„Gerät“ öffnen“, die dort nichts bringen. Lösung: Ist eine gesperrte Zeile markiert, sind die anderen Knöpfe ausgeblendet; nach dem Löschen oder bei einer anderen Zeile kommen sie zurück.
- **Zahnrad einer gesperrten Zeile: Adressen untereinander** („Wert-GA 31/4/2“, „Play 31/6/1“ …) statt in einer Zeile – übersichtlicher zum Neu-Eintragen. Die Rückfrage beim Löschen nennt Wert-GA/Status-GA ebenso.

### Build 117 (19.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 19.12.2026, Bild „Build117_Gesperrte_Zeile_loeschen“)
- **Gesperrte Zeile löschen** – Problem: Wurde eine Variable verschoben und vom Gerätemodul neu angelegt, blieb die alte Zeile mit ihren Adressen gesperrt stehen; ohne Papierkorb ging sie nur über das Leeren jeder Adresse weg. Lösung: Ist eine gesperrte (rote) Zeile markiert – und nur dann –, erscheint unter der Liste „Zeile löschen …“; er löscht genau diese Zeile, nach einer Rückfrage, die die verlorenen Gruppenadressen nennt. „Gruppenadresse zuordnen“ ist für gesperrte Zeilen grau.
- **Zahnrad einer gesperrten Zeile** zeigt nur noch den roten Satz und „Verknüpft waren: …“ – nichts mehr einzustellen. Die Adressen trägt man bei der richtigen Variable neu ein.

### Build 116 (19.12.2026)

#### Geändert (connect2KNX Device, Test 19.12.2026)
- **„Variable öffnen“ öffnet jetzt die Mutter-Instanz** – Problem: Der Knopf unter der Liste öffnete Symcons Fenster der markierten Variable; dort lässt sich unter „Ort“ der ganze Objektbaum anwählen und die Variable aus dem Gerät verschieben. Lösung: Der Knopf heißt „„Gerät“ öffnen“ und öffnet nur die Instanz oben (das Gerät), unabhängig von der markierten Zeile. Eine verschobene Variable bleibt wie in Build 115 gesperrt, bis sie wieder unter dem Gerät liegt.

### Build 115 (19.12.2026)

#### Neu (connect2KNX Device, abgestimmt 19.12.2026, Bilder „Build115_Device_mit_Links“ und „Build115_Liste_zeigt_die_Instanz“)
- **Links als Variablen des Geräts** – Problem: Kommt ein Gerät als viele Instanzen mit je einem Wert (z. B. je Fühler ein MQTT Server Gerät), passte es nicht in ein Device, und seit Build 114 lassen sich keine Variablen mehr aus dem Objektbaum dazuholen. Lösung: Eine Dummy-Instanz mit Links auf die Variablen als Gerät wählen – Links direkt darunter, die auf eine Variable zeigen, werden eingelesen wie Variablen; Name und Reihenfolge vom Link, gearbeitet wird mit der Zielvariable. Links auf Instanzen, Skripte oder Kategorien, Links ins Leere und ein zweiter Link auf dieselbe Variable werden übergangen – das Einlesen sagt es in einem Satz.
- **Umgebogener Link sperrt die Zeile** – Zeigt ein Link auf eine andere Variable, bleibt die Zeile bei der bisherigen und ist gesperrt (kein stiller Wechsel, kein anderer Datentyp unter einer benutzten Adresse). Das Device bemerkt Umbiegen und Löschen eines Links sofort. Ohne Adressen folgt die Zeile beim nächsten Einlesen dem Link.
- **Die Liste zeigt immer die ganze Instanz** – Problem: Von 10 Variablen 4 nutzen hieß, 6 Zeilen mit dem Papierkorb löschen; sollten später 2 mehr dazu, musste man alles neu einlesen und wieder löschen. Lösung: Beim Öffnen gleicht sich die Liste selbst mit der Instanz ab – neue Variablen und Links kommen ohne Haken dazu („neu“ bis zum Übernehmen, ein Satz oben), genutzt wird, was „Aktiv“ hat. Auch beim ersten Mal stehen alle ohne Haken da. Kein Papierkorb, kein „Variablen neu einlesen“ mehr; der Bereich heißt „Gerät: übernehmen, testen“, die Überschrift der Liste zählt auch die aktiven.
- **Was nicht mehr zur Instanz gehört** (Variable gelöscht, Link weg, aus anderen Instanzen dazugeholt), verschwindet ohne Gruppenadressen von selbst; mit Gruppenadressen bleibt die Zeile gesperrt stehen – ganze Zeile rot, Satz in Liste und Überblick: „Gruppenadressen im Zahnrad leeren (✕) und übernehmen, dann verschwindet die Zeile.“
- Doku: neuer Abschnitt „Einzelne Werte aus verschiedenen Instanzen: Dummy-Instanz mit Links“.

### Build 114 (19.12.2026)

#### Geändert (connect2KNX Device, abgestimmt 19.12.2026, Bild „Build114_Device_nur_Eltern_Instanz“)
- **Device nur für die Variablen der Eltern-Instanz** – Problem: Über „Variable hinzufügen“ und die freie Variablen-Auswahl im Zahnrad ließen sich Variablen aus dem ganzen Objektbaum in ein Device holen (z. B. je Sensor eine MQTT-Instanz). Dafür ist das Device nicht gedacht; für einzelne Werte gibt es die connect2KNX Variable. Lösung: „Variable hinzufügen“ ist weg, Zeilen kommen nur aus „Variablen neu einlesen“; im Zahnrad steht die Variable fest (keine Auswahl mehr). Vorhandene Zeilen mit einer Variable von woanders bleiben in der Liste, werden aber nicht benutzt – Liste („gehört nicht zum Gerät“, „gesperrt“), Zahnrad (rot) und Überblick sagen klar, warum und was stattdessen gedacht ist. Kein Telegramm, keine Group Address für diese Zeilen.

### Build 113 (19.12.2026)

#### Behoben (connect2KNX Device, Forum Stefan 19.12.2026)
- **„Variablen einlesen“ nahm Haken von Zeilen, die es noch gibt** – Problem: Einlesen nahm jeder Zeile den Haken, deren Variable nicht unter dem Gerät hängt – auch wenn sie benutzt wurde. Lösung: Einlesen nimmt den Haken nur noch, wenn es die Variable nicht mehr gibt.

### Build 112 (19.12.2026)

#### Geändert (connect2KNX Device und Variable, abgestimmt 19.12.2026, Bilder „Build112_Datentyp_je_Abschnitt“ und „Build112_Datentyp_Helfer“)
- **Kein geratener Datentyp mehr** – Problem: Eine Zahl ohne Einheit (z. B. „Value“ aus MQTT) bekam 14.000, 7.001 oder 13.001; passte das nicht zur Gruppenadresse, blendete *Auswählen* die richtige Adresse aus (Forum, Stefan). Lösung: Ohne bekannte Einheit steht „Bitte wählen“ da, mit einem Satz und dem Knopf **Datentyp-Helfer …**; die Adressfelder sind gesperrt, bis ein Datentyp gewählt ist. Eine Adresse ohne Datentyp meldet der Überblick und wird nicht benutzt.
- **Datentyp-Helfer** – fragt in Alltagssprache „Was ist „Value“?“, wo nötig die Einheit, bei „etwas anderes“ was in der ETS an der Gruppenadresse steht; grüner Satz mit dem Ergebnis, *Übernehmen* setzt den Datentyp. Nichts wird vorgegeben.
- **Datentyp oben in den Abschnitten** – Problem: Der Datentyp stand unter „Erweitert“, man suchte ihn. Lösung: Im Zahnrad des Device steht er oben in Abschnitt 1, 2 und 3 (darunter der Satz zum Leeren), „Erweitert“ heißt jetzt „Erweitert: Senden“; die Überschriften der Abschnitte ohne Datentyp. In der Variable oben in „1 · Wert“, „Erweitert: Umrechnung und Senden“.
- **Eine Liste für Device und Variable**, Bedeutung vorne („Temperatur (°C) – 9.001“, „Dimmen relativ – gedrückt halten (3.007)“). Der Device bietet damit alle Datentypen an, die zur Variable passen, nicht nur 21.
- **Einheiten großzügiger erkannt** – W/Watt, kW, kWh, Wh, MWh, VA, V/Volt, mV, A/Ampere, mA, Hz, lx/Lux, °C/°F, m/s, km/h, Pa, ppm, l/h, m³/h, W/m², g/m³, µg/m³ und Zeiten; groß oder klein, mit oder ohne Leerzeichen.
- Frühere Zeilen im Device mit 14.000/7.001/13.001 für eine Zahl ohne Einheit und noch ohne Adresse fragen ebenfalls; mit Adresse bleibt der Datentyp (benutzte Adressen werden nie geändert).

### Build 111 (19.12.2026)

#### Geändert (connect2KNX Device / Group Address, abgestimmt 19.12.2026)
- **Ein Begriff für die Status-Adresse: „Status-GA“** – Problem: Das Feld heißt „Gruppenadresse Status (optional)“, die Group Address aber „(Rückmeldung)“; heißt die Gerätevariable selbst „Status“ (z. B. Steckdose), war „Status 15/3/204“ in der Liste nicht von der Variable zu unterscheiden. Lösung: „Status“ wie in der ETS, als Kurzform „Status-GA“ bzw. „Wert-GA“: Liste „Wert-GA → 15/3/104 · Status-GA ← 15/3/204“, neue Group-Address-Instanzen „… (Status-GA) 15/3/204“, Test-Fenster ebenso, Formular der Group Address „Wert-GA, Befehle vom Bus“ / „Status-GA, vom Gerät auf den Bus“. „Rückmeldung“ ist dort weg; bestehende Instanznamen bleiben. Die Zahnrad-Felder heißen weiter „Gruppenadresse Wert“ / „Gruppenadresse Status (optional)“.

### Build 110 (19.12.2026)

#### Geändert (connect2KNX Device, Rückmeldung nach dem Test von Build 109)
- **„Mit KNX verbunden“ mit Pfeil** wie in der Spalte „Info“: „Wert → 15/3/104 · Status ← 15/3/204“, „Wert ⇄ 31/4/1 · Dimmen → 31/4/3“ – Problem: Man sah nicht, welche Adressen nur vom Bus kommen, und lief beim Lesen ins Leere.
- **Test-Knöpfe ausgegraut**, wenn es nichts zu tun gibt („Werte vom Bus lesen“ ohne Zeile mit Richtung KNX → Symcon, „Werte senden“ ohne sendende Adresse); der Satz darunter sagt warum und was man dafür einstellen muss.
- **Test-Fenster breiter** (1400 px, Ergebnis-Spalte 520 px) – der Hinweis zur Befehlsadresse war abgeschnitten.

### Build 109 (19.12.2026)

#### Neu (abgestimmt 19.12.2026, Bilder „Build109_Info_Senden“ und „Build109_Testen“)
- **connect2KNX Device: „Werte senden“ und „Werte vom Bus lesen“** im Bereich „Gerät: einlesen, übernehmen, testen“ (direkt am Gateway). Senden: aktueller Wert auf jede Adresse, auf die das Gerät sendet (Status, Symcon → KNX, ⇄). Lesen: Leseanfrage auf jede Adresse, die nur vom Bus kommt (KNX → Symcon); die Antwort setzt das Gerät. Je ein Fenster mit Liste: gesendet und „auf dem Bus“ (Rückmeldung des Gateways) bzw. Antwort mit Zeit, Fortschrittsbalken beim Lesen; ohne Antwort nach 3 s „keine Antwort – L-Flag in der ETS prüfen“, bei mehreren „nur ein L-Flag je Gruppenadresse“. Befehlsadressen neben einer Status-Adresse, Dimmen relativ und feste Werte werden nach den KNX-Regeln nicht gesendet; die Befehlsadresse steht grau mit Hinweis in der Liste.
- **Spalte „Info“ im Objektbaum mit Pfeil – in allen Modulen**: → Adresse = vom Bus zum Gerät, ← Adresse = vom Gerät auf den Bus, ⇄ = beides. Neu bei Schalt-/Dimm-, RGBW- und Tunable-White-Aktor (Schalten · Status), Uhr und Wetterstation (bei mehr als zwei Adressen gezählt); Variable und Szenen-Aktor mit Pfeil.

#### Geändert
- **„connect2KNX Device Address“ heißt jetzt „connect2KNX Group Address“** (Ordner connect2KNXGroupAddress, Kürzel C2KGA) – vorhandene Instanzen laufen weiter. Pfeile in der Info andersherum (Adresse steht fürs Gerät, siehe oben); neue Instanzen heißen ohne Pfeil „Variable Adresse“, die Status-Adresse „Variable (Rückmeldung) Adresse“; das Formular erklärt die Pfeile.
- **connect2KNX Variable: bei „nur KNX → Gerät“** sind „Bei Änderung senden“, „Senden ab einer Änderung von“ und „Zyklisch senden“ jetzt ausgeblendet (wie „Als 0 senden unter“ und „Leseanfragen beantworten“) – die Variable sendet dann nicht.
- Eigenes Echo vom Gateway wird im Device an den Bytes erkannt (wie bei der Zeile ganz oben).

### Build 108 (19.12.2026)

#### Neu (Wunsch 19.12.2026, Bilder „Device_Bus_Variablen“ und „Device_Adress_Instanzen“)
- **connect2KNX Device: sehen, was auf dem Bus war.** Bisher zeigte nur die Zeile ganz oben das allerletzte Telegramm der ganzen Instanz – ob z. B. die Leistung als 0 rausging, war kaum zu erkennen.
  - **„zuletzt …“** am Ende der Spalte „Mit KNX verbunden“: was zuletzt auf einer Adresse der Zeile auf dem Bus war, gesendet oder empfangen.
  - **Haken „Anzeigen“** (neue Spalte neben „Aktiv“, nur direkt am Gateway; neue Zeilen an, vor Build 108 gespeicherte aus): Je Adresse aus Abschnitt 1 legt das Device beim Übernehmen eine kleine Instanz **connect2KNX Device Address** unter sich an. Ihre Spalte „Info“ im Objektbaum zeigt immer Richtung und Adresse („← 15/3/104“), egal wie man sie nennt; die Variable „Wert“ zeigt, was auf der Adresse auf dem Bus war. Wert-Adressen (← bzw. ⇄) sind schaltbar – ein echtes Telegramm wie von einem Taster, das Gerät schaltet, der Status geht raus. Name und Position nur beim Anlegen.
  - **Wegfallen:** Haken raus → Instanz verschwindet beim Übernehmen (bei archivierter Variable vorher ein Hinweis). Adresse leer, Zeile nicht mehr aktiv oder gelöscht → verschwindet ebenfalls; archivierte oder solche mit eigenen Objekten darunter bleiben, der Überblick meldet sie, Löschen per Knopf mit Rückfrage. Archivierung setzt connect2KNX nie selbst.
- **Neues Modul connect2KNX Device Address** – wird nur vom Device angelegt; von Hand angelegt sagt es „Noch nicht fertig eingerichtet“ und tut nichts.
- Der Haken „Anzeigen“ schickt nichts auf den Bus (kein Abgleich nach dem Übernehmen).

### Build 107 (19.12.2026)

#### Neu (Wunsch 19.12.2026, Bild „Als_0_senden_unter“)
- **„Als 0 senden unter“** (connect2KNX Device im Zahnrad-Fenster unter *Erweitert → Zu 1 · Wert*, connect2KNX Variable unter *Senden*): Liegt der Wert näher an 0 als die eingetragene Zahl, geht 0 auf den Bus – z. B. der Standby-Verbrauch einer Spielekonsole oder Wallbox (bei 5 W: alles zwischen −5 und +5 W wird 0, auch kleine Minuswerte). Gilt für jedes Senden: bei Änderung, zyklisch, nach dem Start und für Leseanfragen. Erst wird auf 0 gesetzt, dann mit „Senden ab einer Änderung von“ verglichen – schwankt der Standby (0,12 ↔ 1 W), geht nach der ersten 0 nichts mehr auf den Bus. Die Variable in Symcon bleibt, wie sie ist. In der Variable gilt die Zahl für den Wert, wie er in Symcon steht (vor dem Faktor). Nur bei Zahlen und nur, wenn gesendet wird – bei KNX → Symcon bzw. „nur KNX → Gerät“ ausgeblendet. Der Satz darunter rechnet die Grenzen mit der eingetragenen Zahl vor. Standard 0 = aus, bestehende Instanzen ändern sich nicht.

#### Geändert (connect2KNX Device)
- **Schalter „Variable aktiv“ aus dem Zahnrad-Fenster entfernt** (Rückmeldung 19.12.2026): Er tat dasselbe wie der Haken vorne in der Liste – zwei Stellen für eine Einstellung verwirren nur. Ab- und angeschaltet wird nur noch mit dem Haken in der Liste; OK im Fenster lässt ihn, wie er ist.

### Build 106 (19.12.2026)

#### Behoben / geändert (Rückmeldungen 19.12.2026, Bilder „Ueberblick_noch_nicht_eingerichtet“ und „Device_Abfragen_nach_Richtung“)
- **Device: „Wert vom Bus abfragen“ funktionierte nicht und konnte sich selbst antworten.** Die Antwort des KNX-Geräts wurde verworfen (ausgewertet wurde nur Schreiben), und ohne Status-Adresse mit „Leseanfragen beantworten“ beantwortete das Device die eigene Leseanfrage mit dem Wert des Geräts. Jetzt wie bei einem echten KNX-Gerät: Abfragen nach dem Start gibt es nur bei Richtung **KNX → Symcon** (der Wert gehört einem anderen KNX-Gerät) – die Antwort setzt das Gerät; „Bei Änderung senden“, „Zyklisch senden“ und „Leseanfragen beantworten“ sind dort ausgeblendet. Bei **KNX ↔ Symcon** und **Symcon → KNX** (das Gerät hat den Wert, wie ein Aktor) gibt es nur „nichts tun / aktuellen Wert senden“ und „Leseanfragen beantworten“. Wechselt man im Zahnrad-Fenster die Richtung, stellt sich die Auswahl sofort um. Ältere Zeilen mit „abfragen“ bei einer anderen Richtung gelten als „nichts tun“.
- **Variable: dieselbe Regel.** „Nach einem Neustart“ bietet je nach Richtung „senden“ oder „abfragen“; der Knopf „Wert vom Bus abfragen“ erscheint nur bei „nur KNX → Gerät“. Eine ältere Einstellung, die nicht zur Richtung passt, bleibt sichtbar („geht hier nicht, gilt als „nichts tun““).
- **Device: Überblick „noch nicht fertig eingerichtet“** – solange keine Gruppenadresse eingetragen ist (oben „Instanz ist inaktiv“), steht im Überblick „Noch keine Gruppenadresse eingetragen – Zahnrad am Ende der Zeile.“ statt „alles in Ordnung“ (wie bei den anderen Modulen).
- **Satz unter den Datentypen deutlicher** (Device und Variable): „Datentyp (DPT) der Gruppenadressen … – passend zur Variable gewählt. ÄNDERN LEERT DIE GRUPPENADRESSEN … Nur ändern, wenn die Gruppenadresse in der ETS einen anderen Datentyp hat.“

### Build 105 (18.12.2026)

#### Behoben (connect2KNX Variable)
- **Falscher Vorschlag bei Ganzzahlen in % über 100** (Forum, Penttis 18.12.2026): Eine Variable wie die Hue-Helligkeit (Ganzzahl 0–255 mit „%“) bekam beim Auswählen 7.001 (Zählwert) vorgeschlagen – für einen Wert in Prozent nie richtig, und an einer 5.001-Adresse aus der ETS meldet die Instanz dann zu Recht „Falscher Datentyp“. Jetzt: Ganzzahl in % von 0 bis 101–255 → **5.001 Prozent** mit passender **Umrechnung** (z. B. Faktor 0,3922: 255 = 100 %). Alle anderen Vorschläge bleiben wie bisher; bestehende Instanzen werden nicht verändert.

### Build 104 (18.12.2026)

#### Zurückgenommen
- Die Variable „Überblick“/„Zustand“ unter der Instanz und ihr Schalter aus den Builds 99–103 (nur auf dem Testsystem, nie im Store) sind wieder ausgebaut. Der Code entspricht wieder Build 98.

### Build 98 (18.12.2026)

#### Geändert
- **Fenster „Gruppenadresse wählen“ mit fester Breite (1200 px)** – alle Geräte mit Adressauswahl (Rückmeldung 18.12.2026): Bisher richtete sich die Breite nach dem Inhalt, beim Umschalten von „Nur Adressen mit Datentyp anzeigen“ sprang das Fenster in der Größe, und bei wenigen Treffern wurden die Namen abgeschnitten. Jetzt bleibt es gleich breit, der Name hat genug Platz.

### Build 97 (18.12.2026)

#### Behoben
- **Dringend – Build 96 legt das ganze System lahm** (Rückmeldung 18.12.2026, 08:26): Die neue Funktion `C2KAB_AdoptTypes` hatte einen Parameter namens `$InstanceID`. Symcon erzeugt für jede Modulfunktion eine Zeile in einer gemeinsamen Datei und setzt `$InstanceID` dort selbst als ersten Parameter – doppelt ist die Datei ungültig („Fatal error: Redefinition of parameter $InstanceID … __generated.inc.php“), und keine Skripte und Module laufen mehr, auch fremde nicht. Parameter umbenannt. **Wer Build 96 installiert hat: bitte sofort auf Build 97 aktualisieren.**

#### Intern
- Neuer Test: Kein Parameter einer öffentlichen Funktion darf `$InstanceID` heißen.

### Build 96 (18.12.2026)

#### connect2KNX Address Book
- **Neu: ETS-Adressen bearbeiten** (Wunsch 18.12.2026, Bilder „Adressbuch_bearbeiten“ und „Adressbuch_Info_Fenster“): Schalter **ETS-Adressen bearbeiten** über der Liste, Standard aus. Eingeschaltet erklärt ein Fenster, was das bedeutet, und jede Zeile bekommt ein Zahnrad. Name und Beschreibung lassen sich immer ändern. Der Datentyp nie, solange eine Instanz die Adresse benutzt – das Fenster nennt die Instanzen. Bei unbenutzten Adressen mit Datentyp aus der ETS erst über den Schalter **Datentyp abweichend von der ETS ändern** mit Hinweisfenster; der Schalter wird nicht gespeichert. **Auf den ETS-Stand zurücksetzen** für unbenutzte, geänderte Adressen.
- **Neu: Datentyp aus den Instanzen:** Benutzt eine Instanz eine Adresse ohne Datentyp (oder nur mit dem Haupttyp), trägt das Adressbuch beim Übernehmen der Instanz deren Datentyp ein – mit Instanz und Datum. Ein vorhandener Datentyp wird nie überschrieben; er bleibt auch, wenn die Instanz gelöscht wird.
- **Neu: Bericht „abweichend von der ETS“:** Quelle **ETS, geändert** in der Liste, neutraler Hinweis im Zahnrad-Fenster („Abweichend vom ETS-Import vom …: Datentyp (dort 1.011)“), oben im Formular „n Adressen in Symcon geändert – abweichend vom ETS-Import vom …“ mit **Geänderte anzeigen**, unter *Anzeigen* der Filter „in Symcon geändert, abweichend von ETS“.
- **Neuer Import:** Was die ETS inzwischen genauso hat, verliert die Markierung. Der Rest behält den Stand aus Symcon und steht im Bericht des Imports als „abweichend von der ETS (Symcon bleibt)“.
- Bei einer markierten ETS-Adresse sagt der Knopf unter der Liste, wie es geht („Bearbeiten: Schalter über der Liste“ bzw. „… Zahnrad in der Zeile“).

#### Intern
- Neues Attribut „Edits“ im Adressbuch (ETS-Stand, Herkunft des Typs); öffentliche Funktionen `C2KAB_RowEditForm`, `C2KAB_RowEdited`, `C2KAB_AdoptTypes`. libs/C2KKnx.php meldet beim Übernehmen benutzte Adressen ohne Datentyp ans Adressbuch.

### Build 95 (18.12.2026)

#### Geändert
- **Zeilen ganz oben aufgeräumt – alle Module** (Rückmeldung „Textsuppe“, Bild „Telegramme_eine_Zeile“, abgestimmt 18.12.2026):
  - **„Telegramme“ statt Satz:** vorne fett „Telegramme“, dahinter die Werte als einzelne Felder – `↓ empfangen  04:44:36  1/1/10  Ein   ↑ gesendet  05:09:49  1/1/11  Ein`; reine Sender nur „↑ gesendet“ (bei Leseanfragen mit `↓ Leseanfrage  05:12:03`), reine Empfänger nur „↓ empfangen“; „noch nichts seit 05:31:12“.
  - **Zustand kürzer:** ohne das, was schon in der Überschrift „… und Anbindung“ steht – connect2KNX Variable „● Bereit · Luftfeuchte 50 % · 15/3/31 · nur Gerät → KNX“ (ohne Gerät/Pfad und „(DPT …)“), Aktoren nur der Zustand der Lampe („Ein, 80 %“, ohne »Lampe«), Device „4 von 12 Variablen mit KNX verbunden“ (ohne den Gerätenamen).

### Build 94 (18.12.2026)

#### Geändert
- **„Vom Bus zuletzt“ zeigt nur noch Telegramme der eigenen Adressen** (alle Geräte mit Bus-Anbindung; Rückmeldung 18.12.2026: eine connect2KNX Variable auf 15/3/11 zeigte „7/1/25: 81“ – einen Fensterkontakt). Ein fremdes Telegramm war in dem Moment durchgerutscht, in dem die Instanz neu aufgebaut wurde (Anlegen oder Update der Bibliothek); verarbeitet wurde es nicht, aber oben angezeigt.
- **Die Zeile zeigt nur die Richtungen, die die Instanz benutzt** (Rückmeldung 18.12.2026): Ein reiner Sender – connect2KNX Variable „nur Gerät → KNX“, Wetterstation, Uhrzeit ohne „Zeit anfordern“, ein Device, dessen Zeilen nur senden – zeigt nur „Auf den Bus zuletzt …“, bei einer Leseanfrage mit „· Leseanfrage zuletzt …“; wer nur empfängt, nur „Vom Bus zuletzt …“.
- **„noch nichts seit dem Start von Symcon“ → „noch nichts seit 05:31:12“:** Auch ein Update von connect2KNX setzt die Anzeige zurück – die Uhrzeit sagt, ab wann gezählt wird.
- **Kein Telegramm mehr, bevor die Instanz ihre Adressen kennt:** Der Empfangsfilter sperrt jetzt schon beim Anlegen, beim Start von Symcon und beim Update alles, bis „Übernehmen“ bzw. der Start die eigenen Adressen gesetzt hat. Das spart in diesen Sekunden auch Arbeit bei vielen Instanzen.

### Build 93 (17.12.2026)

#### connect2KNX Device
- **Neu: „Senden ab einer Änderung von“ je Zeile** (Wunsch 17.12.2026, Bild „Mindestaenderung_Wert_oder_Prozent“): im Bearbeiten-Dialog unter *Erweitert* → *Zu 1 · Wert*, direkt unter „Bei Änderung senden“. Gegen ein volles Busprotokoll bei Messwerten, die ständig schwanken (z. B. die Leistung eines Geräts im Standby). Verglichen wird mit dem zuletzt gesendeten Wert – langsame Änderungen kommen trotzdem an. Zyklisch senden, Neustart und Leseanfragen senden immer; jedes gesendete Telegramm wird der neue Vergleichswert. Nur bei Zahlen-Datentypen und wenn „Bei Änderung senden“ an ist; Standard 0 (wie bisher).

#### connect2KNX Device und connect2KNX Variable
- **Mindeständerung wahlweise als fester Wert oder in Prozent:** neben dem Feld die Auswahl *Angabe als* – *fester Wert (Einheit)* oder *Prozent vom gesendeten Wert*; die Einheit im Feld zieht mit (W, °C … bzw. %). Bestehende Einstellungen bleiben „fester Wert“.

#### Geändert
- **Meldung „Timer KnxSend existiert nicht“ beim Update abgefangen** (alle Geräte mit Bus-Anbindung): Kommt ein Telegramm genau in dem Moment, in dem Symcon die Instanz beim Update neu aufbaut, wartet es jetzt im Posteingang und wird mit dem nächsten verarbeitet – statt einer Warnung im Meldungsfenster steht ein Hinweis im Debug.

#### Intern
- libs/C2KHelper.php: `C2KChange` – Vergleich „gleich genug, um nicht zu senden?“, Auswahl, Einheit und Erklärsatz für beide Module.

### Build 92 (17.12.2026)

#### Geändert
- TESTEN.md: Die Meldung „Warning: Timer KnxSend existiert nicht“ direkt nach einem Update ist als bekannt und harmlos erklärt (das Telegramm wird mit dem nächsten verarbeitet); im normalen Betrieb bitte melden.

### Build 91 (17.12.2026)

#### Geändert
- **Lizenz klargestellt** (README unter „Lizenz und Markenhinweis“ und LICENSE): privat frei nutzbar (CC BY-NC-SA 4.0); Testen und Ausprobieren ist für alle frei, auch für Integratoren in eigenen Test- und Vorführanlagen; für den gewerblichen Einsatz (z. B. bei Kunden oder in Firmengebäuden) gibt es eine eigene Lizenz auf Anfrage.

### Build 90 (17.12.2026)

#### Geändert
- **Dokumentation öffentlich in eigenem Repository** `connect2KNX-Dokumentation` (README, TESTEN, CHANGELOG, Lizenz – ohne Code): Der Code bleibt privat und kommt über den Testkanal des Module Store, die Anleitung können alle lesen. Der Knopf „Dokumentation“ in jedem Formular und der Doku-Link im Store führen dorthin, jeweils zum Abschnitt des Geräts.
- LICENSE: alter Name „KNXconnect“ durch „connect2KNX“ ersetzt.

### Build 89 (17.12.2026)

#### Geändert
- **Nie mehr per SetValue in Variablen anderer Instanzen schreiben** (Regel des Module Stores, gefunden bei der Prüfung 17.12.2026): Lampen der Aktoren, connect2KNX Variable (Wert vom Bus) und der Schritt „Variable ändern“ der KNX-Szene schalten wie bisher über die Aktion der Variable. Ohne Aktion schreiben sie nur noch in Variablen, die dem Nutzer gehören – frei im Objektbaum oder unter einem Dummy-Modul. Gehört die Variable zu einer anderen Instanz (z. B. einem Gerät) und hat keine Aktion, bleibt sie unberührt; der *Überblick* nennt die Variable und das Gerät, im Meldungsfenster steht einmal eine Warnung. Neuer README-Abschnitt „In welche Variablen connect2KNX schreibt“.

### Build 88 (17.12.2026)

#### Geändert
- **Szenenaktor, KNX-Szene, Uhrzeit und Wetterstation aufgebaut wie Device und Aktoren** (Bild „Restliche_Module_angleichen“, abgestimmt 17.12.2026): Abschnitte nummeriert, jede Überschrift zeigt den Stand, Unbenutztes heißt „nicht benutzt“ bzw. „keine“, „Verhalten“ steht zugeklappt unter *Erweitert: …*. Der Inhalt der Abschnitte bleibt, wie er war.
  - Szenenaktor: *1 · Szenen-Adresse – 1/5/0 · Name aus dem Adressbuch*, *2 · Szenen – 4 zugeordnet (1, 2, 5, 12)* (mit Szenen beim Öffnen zu).
  - KNX-Szene: *1 · Ablauf – 5 Schritte, etwa 4 s* (zieht beim Bearbeiten mit), *Erweitert: Verhalten – erneutes Auslösen: ignorieren*.
  - Uhrzeit: „KNX“ aufgeteilt in *1 · Senden* (mit „Leseanfragen beantworten“) und *2 · Zeit anfordern*; „Verhalten“ heißt *3 · Abgleich – täglich um 04:00, nach dem Start, bei Zeitumstellung*.
  - Wetterstation: *1 · Messwerte – 6 von 10: …*, *2 · Helligkeit – 2 Fühler: …*, *3 · Dämmerung und Tag/Nacht*, *4 · Eigene Messwerte*, *5 · Schwellwerte – 2: Windalarm, Frost*, *Erweitert: Senden und Überwachung – Messwerte bei mittleren Änderungen, alle 30 min*; eingerichtet ist beim Öffnen alles zu.

#### Intern
- libs/C2KForm.php: `Panels()` (Bereiche nach Namen beschriften und auf-/zuklappen) und `OptionCaption()`; libs/C2KKnx.php: `KnxFieldText()` – was in einem Bus-Feld steht, kurz für Überschriften (Adresse und Name aus dem Adressbuch bzw. Name der KNX-Instanz).

### Build 87 (17.12.2026)

#### Geändert
- **Überschrift des oberen Bereichs beginnt mit dem Gerät** (Entscheidung 17.12.2026): „Gerät und Anbindung – Deckenlautsprecher · direkt am KNX-Gateway …“, ebenso „Variable und Anbindung“ und „Lampe und Anbindung“ – Titel und Inhalt stehen jetzt in derselben Reihenfolge.
- **Einleitungstext nur beim ersten Öffnen – in allen Modulen** (Rückmeldung „Textsuppe“ 17.12.2026): Der Satz ganz oben, der erklärt, wofür das Gerät da ist, steht beim ersten Öffnen einer Instanz; danach fällt er weg und das Formular beginnt mit dem Zustand. Bestehende Instanzen zeigen ihn nach dem Update noch ein letztes Mal.

### Build 86 (17.12.2026)

#### Geändert
- **Lampen-Felder untereinander und breiter (600 px)** – Schalt-/Dimm-, RGBW- und Tunable-White-Aktor (Rückmeldung 17.12.2026, Bild „Lampe_untereinander“): Der ganze Pfad der Variable ist lesbar, die Felder kleben nicht mehr aneinander.

#### connect2KNX Switch Dim Actuator
- **Dimmaktor: „Lampe Helligkeit“ steht zuerst und ohne „(optional)“** – sie ist das eigentliche Feld; *Lampe Ein/Aus* darunter bleibt optional (nur, wenn die Lampe dafür eine eigene Variable hat). Der Hinweis darunter sagt das und dass es ganz ohne Lampe auch geht.
- **Schaltaktor: nur „Lampe Ein/Aus“.** Das Feld *Lampe Helligkeit* ist ausgeblendet – ist dort schon etwas eingetragen, bleibt es stehen und wirkt weiter.
- Beim Umschalten der Art im offenen Formular ziehen Felder, Beschriftungen und Hinweis sofort nach.
- **Neu im Überblick:** Dimmaktor mit *Lampe Ein/Aus*, aber ohne *Lampe Helligkeit* („wird nur geschaltet, nicht gedimmt“); Schaltaktor mit *Lampe Helligkeit* („besser Lampe Ein/Aus“ bzw. „wird nicht gebraucht“).

### Build 85 (17.12.2026)

#### connect2KNX Tunable White Actuator
- **Formular neu gegliedert wie Schalt-/Dimm- und RGBW-Aktor:** Lampe oben im Bereich „Anbindung und Lampe“ (zusammen mit dem Namen der Instanz); Abschnitte *1 · Schalten*, *2 · Helligkeit*, *3 · Farbtemperatur*, *4 · Einzelkanäle Kaltweiß, Warmweiß*, *5 · Treppenlicht*, *6 · Hört auch auf* – je Abschnitt Eingang und Status zusammen, jedes Adressfeld mit ✕ · Auswählen · Name, unbenutzt zugeklappt. Verhalten, Farbtemperatur-Grenzen und Dim2Warm gegliedert und zugeklappt unter *Erweitert: Verhalten und Senden*.
- **Neu: Sperre, Nachtbetrieb, Störmeldung, Zähler** (*7*–*10*), wie bei den anderen Aktoren – Sperre und Tag/Nacht auch aus einer Symcon-Variable. Gesperrt wirkt auch die Farbtemperatur nicht; nachts schaltet „Ein“ mit dem Nachtwert als Helligkeit ein.
- **Schalter „Änderungen an der Lampe übernehmen“ entfernt – das passiert jetzt immer.** Instanzen, bei denen er aus war, übernehmen nach dem Update die Änderungen der Lampe und melden sie an den Bus.

### Build 84 (17.12.2026)

#### connect2KNX RGBW Actuator
- **Formular neu gegliedert wie beim Schalt-/Dimmaktor** (Bild „RGBW_Aktor_vorher_nachher“): Lampe oben im Bereich „Anbindung und Lampe“; Abschnitte *1 · Schalten*, *2 · Farbe* (RGB, HSV, RGBW 6 Byte), *3 · Farbton, Sättigung, Helligkeit einzeln*, *4 · Einzelkanäle Rot, Grün, Blau, Weiß*, *5 · Treppenlicht*, *6 · Hört auch auf* – je Abschnitt Eingang und Status zusammen, jedes Adressfeld mit ✕ · Auswählen · Name, unbenutzt zugeklappt, die Überschrift nennt, was benutzt wird. Verhalten gegliedert und zugeklappt unter *Erweitert: Verhalten und Senden*.
- **Neu: Sperre, Nachtbetrieb, Störmeldung, Zähler** (*7*–*10*), wie beim Schalt-/Dimmaktor – Sperre und Tag/Nacht auch aus einer Symcon-Variable. Gesperrt wirken auch Farbe und Weiß nicht; nachts schaltet „Ein“ mit dem Nachtwert als Helligkeit ein.
- **Schalter „Änderungen an der Lampe übernehmen“ entfernt – das passiert jetzt immer.** Instanzen, bei denen er aus war, übernehmen nach dem Update die Änderungen der Lampe und melden sie an den Bus.

#### Geändert
- **Szenenaktor: „Name der Instanz“ steht jetzt mit im Bereich „Anbindung“** wie bei Variable, Device und den anderen Modulen (Rückmeldung 17.12.2026 16:37). Die Zeile mit „Aus Adressbuch wählen“ zieht als Ganzes mit; geprüft für alle Module mit Bus-Anbindung.

#### Intern
- Sperre, Nachtbetrieb, Störmeldung und Zähler stecken jetzt in einem gemeinsamen Teil (libs/C2KExtras.php) für alle Aktoren; der Schalt-/Dimmaktor nutzt ihn ebenfalls (Verhalten unverändert).

### Build 83 (17.12.2026)

#### Geändert
- **„Anbindung …“ als Bereich zum Einklappen – in allen Modulen mit Bus-Anbindung** (Wunsch 17.12.2026, Bild „Anbindung_als_Bereich“): Anbindung, Gerät bzw. Variable bzw. Art und Lampe, Name der Instanz und die Sperr-Zeile stehen jetzt in einem Bereich. Neu angelegt ist er offen, eingerichtet beim Öffnen zu; stimmt etwas nicht (Gateway nicht aktiv, keins gewählt), ist er offen. Die Überschrift sagt das Wichtige, z. B. „Anbindung und Gerät – Deckenlautsprecher · direkt am KNX-Gateway »EIB Gateway« (25395)“, „Anbindung und Variable – Wohnzimmer › Temperatur · …“, „Anbindung und Lampe – Dimmaktor · Lampe »Küche Hue« · …“, über KNX-Instanzen mit deren Anzahl. Wird im Formular ein Gerät, eine Variable oder die Art des Aktors gewählt, zieht die Überschrift sofort nach.

### Build 82 (17.12.2026)

#### connect2KNX Switch Dim Actuator
- **Sperre und Tag/Nacht wahlweise aus einer Symcon-Variable** (Idee 17.12.2026, Bild „Eingang_Gruppenadresse_oder_Variable“): neben „Auswählen“ (bzw. neben der KNX-Instanz) der Knopf **„Symcon-Variable …“**. Danach steht an derselben Stelle die Variablen-Auswahl (Boolean) mit ✕ und **„Gruppenadresse statt Variable“** – entweder – oder: Wer zur Variable wechselt, leert die Adresse, wer zurückwechselt, leert die Variable. Beispiele: „Ist es Tag?“ aus dem Standort-Modul, Putzmodus, Alarmanlage scharf.
- Die Variable wirkt wie ein Telegramm (bei jeder Änderung); „Gesperrt bei“ und „Nacht ist“ gelten genauso. Beim Übernehmen und nach dem Start von Symcon gilt sofort ihr aktueller Stand.

### Build 81 (17.12.2026)

#### connect2KNX Switch Dim Actuator
- **Formular neu gegliedert – nach Funktionen wie die Objekte eines Kanals in der ETS** (Bild „Schalt_Dimmaktor_vorher_nachher“): oben Anbindung, Name, Art des Aktors und die Lampe; dann die Abschnitte *1 · Schalten*, *2 · Dimmen* (nur Dimmaktor), *3 · Treppenlicht*, *4 · Hört auch auf* (bisher „Weitere Eingänge“), *5 · Sperre*, *6 · Nachtbetrieb*, *7 · Störmeldung*, *8 · Zähler* – je Abschnitt Eingang und Status zusammen, jedes Adressfeld mit ✕ · Auswählen · Name. Was nicht benutzt wird, ist zugeklappt, die Überschrift sagt „nicht benutzt“ oder zeigt, wie es gerade steht. Zeiten, Sendeverhalten und Lampen-Feinheiten gegliedert und zugeklappt unter *Erweitert: Verhalten und Senden*.
- **Neu: Sperre** – Eingang „Sperren“ (gesperrt bei 1 oder 0), optional Status Sperre; was beim Sperren und Entsperren passiert (nichts, Ein, Aus, Helligkeit, Zustand von vorher, Zustand, der zuletzt kam); „Sperrt auch Visu und Skripte“. Treppenlicht, Verzögerungen und Dimmen halten an.
- **Neu: Nachtbetrieb** – Eingang „Tag/Nacht“; nachts mit eigenem Wert einschalten (Dimmaktor) und optional nach x Minuten von selbst aus.
- **Neu: Störmeldung** (1.005) – Störung, wenn die Instanz der Lampe nicht aktiv ist, „Lampe erreichbar“ aus steht oder das Schalten der Lampe fehlschlägt; auch als Variable *Störung*.
- **Neu: Zähler** – Betriebsstunden und Schaltungen als Variablen (erst mit „Zähler führen“), optional auf den Bus (7.007 / 12.001), Knöpfe „Zählerstand jetzt senden“ und „Zähler zurücksetzen …“.
- Jede Zusatzfunktion hat ihren eigenen Schalter; aus = nur der Schalter zu sehen, Abschnitt beim nächsten Öffnen zu. Die Zustandszeile oben nennt „gesperrt“, „Nacht“ und „Störung“.
- **Schalter „Änderungen an der Lampe übernehmen“ entfernt – das passiert jetzt immer.** Instanzen, bei denen er aus war, übernehmen nach dem Update die Änderungen der Lampe und melden sie an den Bus.

### Build 80 (17.12.2026)

#### Neu
- **Zustand ganz oben im Formular – in allen Modulen** (Wunsch 17.12.2026, wie bei anderen Modulen von uns):
  - Erste Zeile: „● Bereit“ und das Wichtigste der Instanz – Variable mit Wert, Adresse und Richtung (Variable), Gerät mit Anzahl der verbundenen Variablen (Device), Lampe mit Zustand, Helligkeit, Farbe bzw. Farbtemperatur (Aktoren), Anzahl Szenen und zuletzt aufgerufene (Szenenaktor), Anzahl Gruppenadressen (Wetterstation), nächster Abgleich (Uhrzeit), Anzahl Schritte und Stand (Scene), Anzahl Adressen, Einlesedatum und wie viele in Verwendung sind (Adressbuch).
  - Fehlt noch etwas: „○“ und der nächste Schritt (aus dem Überblick). Hat der Überblick Hinweise: darüber rot „⚠ n Hinweise – Details unten im Überblick“.
  - Zweite Zeile (Module mit Bus-Anbindung): „Vom Bus zuletzt … · auf den Bus zuletzt …“ mit Uhrzeit, Gruppenadresse bzw. KNX-Instanz und lesbarem Wert (z. B. „21,5 °C“, „an“, „Szene 3“, „Leseanfrage“). Seit dem Start von Symcon; eigene Telegramme, die über das Gateway zurückkommen, zählen nicht.
  - Beide Zeilen laufen live mit, solange das Formular offen ist.
- **Haken „Zustand oben im Formular anzeigen“** im Überblick (beim Adressbuch am Ende): Standard an, wirkt sofort und gilt je Instanz.
- TESTEN.md: Frage an die Tester, ob die Zeilen oben helfen oder stören.

### Build 79 (17.12.2026)

#### Geändert
- **Eine Regel für die Ausrichtung – in allen Formularen** (Rückmeldung 17.12.2026: „mal oben, mal unten“): Steht in einer Zeile ein Eingabefeld, sitzen Text und Knöpfe unten, der Text auf der Höhe des Feldinhalts. Zeilen nur aus Text und Knöpfen bleiben mittig. Gilt auch in den Bearbeiten-Dialogen (Zeile beim connect2KNX Device, Schritt bei connect2KNX Scene). Die unsichtbaren Abstandszeilen, mit denen einzelne Texte bisher nach unten geschoben wurden, sind weg.
- **Satz neben „Anbindung an den KNX-Bus“ zeigt den Stand:** „Mit KNX-Gateway »Name« (Nummer) verbunden.“, in Rot „… ist nicht aktiv.“, ohne Gateway ein Hinweis auf „Gateway ändern“; über KNX-Instanzen „Über n KNX-Instanzen verbunden.“ Nach dem Umstellen der Auswahl (noch nicht übernommen) steht der allgemeine Satz zur gewählten Art.

### Build 78 (17.12.2026)

#### Geändert
- **„Anbindung an den KNX-Bus“ ganz oben – in allen Modulen mit Bus-Anbindung** (Wunsch 17.12.2026): Sie ist die erste Entscheidung beim Einrichten und steht direkt unter dem einleitenden Text, mit einem kurzen Satz daneben statt des langen Erklärtexts. Bei connect2KNX Variable und Device ist sie schon in Schritt 1 (vor der Auswahl) zu sehen.
- **Anbindung gesperrt, sobald Adressen verknüpft sind:** direkt am Gateway, sobald eine Gruppenadresse eingetragen ist; über KNX-Instanzen, sobald eine KNX-Instanz gewählt ist. Darunter: „Anbindung steht fest, weil schon Adressen verknüpft sind – zum Wechseln erst die Adressen löschen.“ Bisher blieben eingetragene Adressen nach dem Umstellen gespeichert, aber ungenutzt. Beim connect2KNX Device gilt die Sperre zusammen mit dem Gerät („Gerät und Anbindung stehen fest …“), „Alle Gruppenadressen löschen …“ gibt beides sofort frei. In den anderen Modulen wird die Anbindung frei, wenn die Adressen geleert und gespeichert sind.

### Build 77 (17.12.2026)

#### Geändert
- **„Prüfung“ heißt jetzt „Überblick“ – in allen Modulen gleich** (Entwurf vom 17.12.2026):
  - Alles in Ordnung: zugeklappt, Überschrift „Überblick – alles in Ordnung“. Aufgeklappt stehen die kurzen Zeilen zum Stand.
  - Passt etwas nicht: aufgeklappt, „Überblick – ⚠ n Hinweise“; die Hinweise stehen rot und fett ganz oben (ohne „Achtung:“ davor).
  - Fehlt noch etwas („Noch keine …“): aufgeklappt, „Überblick – noch nicht fertig eingerichtet“.
  - Die Listen mit „Öffnen“-Knöpfen (KNX-Szenen, Quellen in Symcon, KNX-Instanzen, Lampe) fallen weg – geöffnet wird über die Tabelle bzw. das Auswahlfeld.
  - Statusmeldungen „Details unter „Prüfung““ heißen jetzt „Details unter „Überblick““.
- TESTEN.md: Frage an die Tester, ob der Überblick hilft.

#### Behoben
- connect2KNX Variable: Der Hinweis bei gleicher Status- und Hauptadresse nannte noch den Status-Schalter (gibt es seit Build 75 nicht mehr) – jetzt „… oder das Status-Feld leeren“.

### Build 76 (16.12.2026)

#### Geändert
- **connect2KNX Device – Gerät steht fest, sobald Adressen eingetragen sind** (Rückmeldung 16.12.2026: Gerätewechsel ergab einen Mix aus alten und neuen Zeilen):
  - Solange noch keine Gruppenadresse eingetragen ist, lässt sich das Gerät ändern – die Liste baut sich dann ganz für das neue Gerät auf, ohne Reste des alten.
  - Mit Adressen ist das Feld „Gerät (Instanz)“ gesperrt. Darunter: „Gerät steht fest, weil schon Gruppenadressen eingetragen sind. Für ein anderes Gerät einen neuen connect2KNX Device anlegen – oder die Gruppenadressen löschen.“ und der Knopf **„Alle Gruppenadressen löschen …“** (mit Rückfrage; im Adressbuch bleiben sie). Danach ist das Feld sofort wieder frei.
  - „Variablen neu einlesen“ bleibt für dasselbe Gerät (z. B. neue Variablen nach einem Modul-Update).

### Build 75 (16.12.2026)

#### Geändert
- **connect2KNX Variable – zuerst die Variable, aufgebaut wie der Zahnrad-Dialog im Device** (Entwürfe vom 16.12.2026):
  - Neue Instanz: zuerst nur **Variable des Geräts** und der Knopf **Experte**. Ist die Variable gewählt, sind Datentyp und Richtung schon gesetzt (aus Typ und Darstellung der Variable), ein Satz darunter sagt, was gewählt wurde. Stehen schon Adressen da, gibt es nur einen Vorschlag mit „Übernehmen“.
  - Abschnitte: **1 · … als Wert (Datentyp)** mit Gruppenadresse Wert, Status (optional) und Richtung · **2 · Hört auch auf** (zugeklappt, Anzahl in der Überschrift) · **Erweitert: Datentyp, Umrechnung und Senden** (zugeklappt, jede Einstellung mit kurzem Satz). Adressfelder mit ✕ wie im Device.
  - Der Schalter „Separate Adresse für den Status“ entfällt: leeres Status-Feld = keine Status-Adresse. Bestehende Instanzen verhalten sich gleich – war der Schalter aus, zeigt das Formular das Status-Feld leer.
  - „Experte“ zeigt das ganze Formular leer, z. B. um zuerst die Gruppenadresse zu wählen; gemerkt wird das nicht.
- **connect2KNX Device – zuerst die Instanz:** Ein neuer Device zeigt zuerst nur **Gerät (Instanz)** und **Experte**. Beim ersten Auswählen (Liste leer) werden die Variablen gleich eingelesen; danach nur per **„Variablen neu einlesen“**, das mit „Von anderem connect2KNX Device übernehmen“ in einen zugeklappten Bereich wandert. Die Liste steht oben, ihre Überschrift zeigt „Variablen – n, davon m mit KNX verbunden“.
- **Datentyp aus der Variable** (gemeinsam für Device und Variable): Prozent als nur lesbare Kommazahl (z. B. Luftfeuchte) wird jetzt 9.007, mit Aktion (Helligkeit, Lautstärke) bleibt es 5.001.

### Build 74 (16.12.2026)

#### Behoben
- connect2KNX Device, Zahnrad-Dialog: Der Name aus dem Adressbuch neben dem Adressfeld („nicht im Adressbuch“, Name …) stand etwas tiefer als Knöpfe und Adresse. Jetzt steht er direkt in der Zeile und damit mittig zu den Knöpfen – wie bei den anderen Geräten.

### Build 73 (16.12.2026)

#### Geändert
- **Rote Meldungen unter dem Adressfeld statt daneben** (Wunsch 16.12.2026): „Geleert – Datentyp geändert (war …)“ und „Falscher Datentyp …“ stehen jetzt in einer eigenen Zeile direkt unter dem Feld, links bündig – nicht mehr hinter den Knöpfen. Der Name aus dem Adressbuch steht wie gewohnt daneben. Gilt für alle Geräte mit Adressfeldern (eine größere Schrift kennt Symcon für Beschriftungen nicht – rot und fett ist das Auffälligste).

#### Behoben
- connect2KNX Device, Zahnrad-Dialog: Die Überschriften der Abschnitte („1 · … als Wert (13.001 …)“) zeigten nach dem Ändern des Datentyps noch den alten – jetzt ziehen sie sofort mit.

### Build 72 (16.12.2026)

#### Geändert
- **Datentyp ändern leert Adressen – jetzt mit Hinweis an der richtigen Stelle** (Rückmeldung 16.12.2026: „ist einfach weg“): Neben jedem geleerten Adressfeld steht rot und fett „Geleert – Datentyp geändert (war 31/4/1)“ – dort, wo sonst der Name aus dem Adressbuch steht. Der Hinweis unter dem Datentyp ist dann ebenfalls rot. Gilt für connect2KNX Device (Zahnrad-Dialog) und connect2KNX Variable.

### Build 71 (16.12.2026)

#### Geändert
- connect2KNX Address Book, neue Gruppenadresse anlegen: Ist die Adresse noch nicht im Adressbuch, wird aber schon verwendet, heißt der Hinweis jetzt „Noch nicht im Adressbuch – wird verwendet in: …“ (vorher „Frei im Adressbuch, …“ – „frei“ klang, als wäre die Adresse unbenutzt).

### Build 70 (16.12.2026)

#### Geändert
- **connect2KNX Address Book, „Aus der ETS einlesen“:** Der Stand („Im Adressbuch: … Gruppenadressen, davon … mit Datentyp · eingelesen am … aus einem XML-Export (… kB)“) steht jetzt unter Dateifeld und Knöpfen, normal geschrieben – oben bleibt nur der kurze Satz, was das Adressbuch ist. Neu dabei: die Größe der zuletzt eingelesenen Datei.
- Ist schon etwas eingelesen, heißen Feld und Knopf „Neuen XML-Export auswählen“ und „Neu einlesen“ (vorher „XML-Export auswählen“ / „Einlesen“).
- Die Meldung nach dem Einlesen ist kurz („Eingelesen.“ bzw. mit „… in Symcon angelegte behalten“) – die Zahlen stehen im Stand darüber.
- **„Aus der ETS einlesen“ ist zugeklappt**, sobald einmal eingelesen ist (neu eingelesen wird selten – bei Bedarf aufklappen). Die Überschrift zeigt den Stand, z. B. „Aus der ETS einlesen – 3327 Adressen, eingelesen am 06.12.2026“, und bei Problemen aus dem letzten Import „· ⚠ 2 Änderungen prüfen“. Solange das Adressbuch leer ist, ist der Bereich offen.

### Build 69 (16.12.2026)

#### Geändert
- **connect2KNX Address Book, Löschen:** Statt der festen Rückfrage ein eigenes Fenster „Gruppenadresse löschen?“ mit Adresse und Name. Wird die Adresse noch verwendet, steht dort rot „⚠ Wird an n Stellen verwendet:“ mit den Stellen (ID, Instanz, Feld) und dem Satz, dass nur der Eintrag im Adressbuch gelöscht wird – die Geräte benutzen die Adresse weiter. Knopf „Trotzdem löschen“, sonst „Löschen“; „Abbrechen“ unten.
- **Fenster „Wo verwendet?“:** Abstand zwischen den Knöpfen; bei nur einer Stelle ist „Instanz öffnen“ gleich aktiv und trägt den Namen der Instanz; die Liste ist nur so hoch wie nötig (bis 5 Zeilen).

#### Behoben
- Adressbuch, „Bearbeiten“: Über dem Adressfeld stand „Frei im Adressbuch …“, obwohl der Eintrag im Adressbuch steht. Jetzt „In Symcon angelegt – wird verwendet in: …“ bzw. „In Symcon angelegt.“

### Build 68 (16.12.2026)

#### Neu
- **connect2KNX Address Book: Bericht nach dem Import.** Ab dem zweiten Import aus der ETS zeigt das Adressbuch, was sich gegenüber dem Stand davor geändert hat: Namen, Datentypen, Adressen nicht mehr in der ETS und neue Adressen – als Zeile mit den Zahlen und als Liste „Adresse | Änderung | Vorher | Jetzt | Verwendet“. Rot (und oben) stehen Adressen, die fehlen, aber noch verwendet werden, und neue Datentypen, die anders auf dem Bus ankommen, als ein Gerät es erwartet. „Wo verwendet? …“ für die markierte Zeile. Der Bericht bleibt bis zum nächsten Import; „Liste leeren“ nimmt ihn mit.
- **„Instanznamen angleichen …“:** Instanzen, die noch genau den alten Adressnamen tragen, lassen sich auf den neuen umbenennen – Liste mit aktuellem und neuem Namen, nichts vorab angehakt, „Alle anhaken“ / „Keinen anhaken“, Umbenennen erst nach Rückfrage. Der Knopf erscheint nur, wenn es etwas anzugleichen gibt.

### Build 67 (16.12.2026)

#### Geändert
- **Datentyp ändern leert die Adressen, wenn sich das Format auf dem Bus ändert** (wie in der ETS):
  - **connect2KNX Device**, Zahnrad-Dialog: „Datentyp Wert“, „Datentyp Dimmen“ und „Datentyp feste Werte“ leeren beim Ändern die Adressen ihres Abschnitts. Unter jeder Auswahl steht, welcher Abschnitt betroffen ist; danach „Abschnitt n geleert – Datentyp geändert.“ „Abbrechen“ im Dialog nimmt alles zurück.
  - **connect2KNX Variable:** „Datentyp“ und „Einheit“ leeren Gruppenadresse und Status-Adresse (bzw. die gewählten KNX-Instanzen), mit Hinweis darunter. Wird eine Adresse über „Aus Adressbuch wählen“ samt Datentyp übernommen, bleibt sie natürlich stehen – geleert wird dann nur eine alte Status-Adresse.
  - **Gleiche Kodierung behält die Adressen** (z. B. 9.001 ↔ 9.004, 1.001 ↔ 1.002, 13.010 ↔ 13.013) – Hinweis „Gleiche Kodierung – Adressen bleiben. Datentyp in der ETS ggf. anpassen.“
  - In Listen mit einer Datentyp-Spalte (connect2KNX Variable „Weitere Adressen“, eigene Messwerte der connect2KNX Weather Station) meldet Symcon keine Änderung einer Zelle – dort fällt ein unpassender Typ weiterhin in der Prüfung als „Falscher Datentyp“ auf.
- **Prüfung „Falscher Datentyp“ genauer bei 1-Byte-Werten:** 5.001 (Prozent) und 5.003 (Winkel) werden umgerechnet, 5.004/5.010 nicht – das fällt jetzt auf, auch wenn der Haupttyp gleich ist.
- **connect2KNX Variable: „Wert“ schaltbar wie eine Handbetätigung am Gerät.** Geschaltet wird die gekoppelte Variable (über ihre Aktion), der Connector meldet danach wie gewohnt auf den Bus – kein eigener Sendeweg. Gilt für Schalten (1 Bit, als Schalter) und 1-Byte-Werte wie Dimmwert oder Position (als Schieberegler), nur wenn die gekoppelte Variable eine Aktion hat und ihr Wert auf den Bus geht. Zähler, Leistung, Text, Auslöser usw. bleiben Anzeige, „Status“ immer.
- **connect2KNX Scene, Assistent, Seite „KNX-Wert“:**
  - Eine eingetippte Adresse, die nicht im Adressbuch steht, heißt in der Liste „nicht im Adressbuch“ (vorher „ohne Namen“).
  - Ungültige Adresse (z. B. 34/2/15): klare Meldung mit den erlaubten Bereichen (Hauptgruppe 0–31, Mittelgruppe 0–7, Untergruppe 0–255) statt „keine Treffer“.
  - Das Pflichtfeld „Name im Adressbuch“ ist rot markiert, solange es leer ist.

#### Behoben
- connect2KNX Scene, „KNX-Wert“: Nach dem Wechsel auf eine Adresse ohne Adressbuch-Eintrag stand unter „Datentyp“ noch der Typ der vorherigen Adresse.
- connect2KNX Variable: Die Darstellung von „Wert“/„Status“ bei 1 Bit enthielt Angaben, die neuere Symcon-Versionen ablehnen können („unbekannte Unterparameter“).

### Build 66 (16.12.2026)

#### Geändert
- **Voraussetzung jetzt Symcon 9.1** – die Assistenten (z. B. „Schritt hinzufügen“ der KNX-Szene) nutzen Fenster mit mehreren Seiten, die es erst ab 9.1 gibt.
- **connect2KNX Scene, Szene anhalten:**
  - „Erneutes Auslösen während des Ablaufs“ hat die dritte Möglichkeit **„Abbrechen“**: Nochmal auslösen hält den Ablauf an, auch mit derselben Szenennummer vom Taster.
  - **„Ausführen“ ausschalten** hält eine laufende Szene immer an.
  - Neue Funktion **`C2KSZ_Stop`**.
  - Angehalten wird nach dem aktuellen Schritt; schon Ausgeführtes bleibt. *Status* zeigt „Abgebrochen nach Schritt n von m“.
- **connect2KNX Scene, Assistent, Seite „KNX-Wert“:**
  - **Datentyp fest, wenn das Adressbuch ihn kennt** – die Auswahl verschwindet, stattdessen „Datentyp aus dem Adressbuch: …“. „Weiter“ nimmt immer diesen Typ.
  - **Name für den Adressbuch-Eintrag ohne Vorbelegung** – nur die Beschriftung „Name im Adressbuch (Pflicht)“ im Feld.
  - Die Zeile darunter zeigt, **wo die Adresse landet**: „Landet in: Licht / Schalten“, oder der Name der bekannten Hauptgruppe und welche Gruppe neu ist.
- **connect2KNX Address Book:**
  - Neue Auswahl **„Sortieren nach“** (Adresse, Name, Gruppe, Datentyp, Quelle, Verwendet): sortiert **alle** Treffer, gezeigt werden danach die ersten 300. Die Pfeile in den Spaltenköpfen sortieren nur die angezeigten Zeilen – das sagt jetzt auch die Zeile über der Liste.
  - Fenster **„Wo verwendet?“** breiter, die Spalten werden nicht mehr abgeschnitten, weniger leere Zeilen; der Knopf heißt „Instanz öffnen“ und ist grau, bis eine Zeile markiert ist.
- **TESTEN.md:** Anleitung für Tester – Einstieg, Sicherheitshinweise, wie man Fehler meldet (im Forum-Thread). Im README verlinkt.

#### Behoben
- Adressbuch: Sortieren über den Spaltenkopf „Verwendet“ zeigte bei „alle Adressen“ nur die wenigen verwendeten unter den ersten 300.

### Build 65 (16.12.2026)

#### Geändert
- **Die Bibliothek heißt jetzt connect2KNX** (vorher KNXconnect), das Repository ebenso.
- **Englische Gerätenamen, überall gleich** – in der Spalte „Typ“ im Objektbaum, in „Instanz hinzufügen“ und als Überschrift im README:

| vorher | jetzt |
|---|---|
| KNX-Adressbuch | connect2KNX Address Book |
| Schalt-/Dimmaktor | connect2KNX Switch Dim Actuator |
| RGB(W)-Aktor | connect2KNX RGBW Actuator |
| Tunable-White-Aktor | connect2KNX Tunable White Actuator |
| KNX-Szene | connect2KNX Scene |
| Szenen-Aktor | connect2KNX Scene Actuator |
| Variablen-Connector | connect2KNX Variable |
| Geräte-Connector | connect2KNX Device |
| Wetterstation | connect2KNX Weather Station |
| Uhrzeitgeber | connect2KNX Clock |

- Formulare, Hinweise und README bleiben deutsch.
- Der Knopf **„Dokumentation“** springt je Gerät zu seinem Abschnitt im README.

#### Wichtig beim Update
- **Bestehende Instanzen laufen weiter** – Kennungen (GUIDs), Einstellungen, Variablen, Archive und die Namen der Instanzen bleiben.
- **Funktionen für Skripte haben neue Präfixe:** `C2KAB_`, `C2KSD_`, `C2KRGB_`, `C2KTW_`, `C2KSA_`, `C2KSZ_` (z. B. `C2KSZ_Run`), `C2KV_`, `C2KG_`, `C2KW_`, `C2KZ_` (vorher `KC…_`).

## Version 1.4

### Build 64 (15.12.2026)

#### Geändert
- **KNX-Szene, Assistent, Seite „KNX-Wert“:**
  - **Neue Adresse gleich ins Adressbuch:** Steht die eingetippte Adresse nicht im Adressbuch, erscheinen darunter ein Haken „Ins Adressbuch übernehmen (mit „Weiter“)“ und das Feld **Name** (vorbelegt „[ID] Szene KNX-Wert senden“), bei einer neuen Haupt- oder Mittelgruppe auch deren Namen. „Weiter“ legt den Eintrag an (Quelle Symcon, Datentyp aus der Auswahl). Ohne Haken wird nur der Schritt angelegt.
  - **Datentyp ohne Vorbelegung,** wenn das Adressbuch ihn nicht kennt: „– Datentyp wählen –“, „Weiter“ erst nach der Wahl. „Den Datentyp schlägt das Adressbuch vor“ steht nur noch, wenn das auch stimmt.
  - **Jeder neue Schritt beginnt leer** – Suchfeld und Auswahl merken sich nicht mehr die letzte Adresse.
- **Knopf links: „Abbrechen“ bis zur letzten Seite, dort „Fertig“.**

### Build 63 (15.12.2026)

#### Geändert
- **KNX-Szene, Assistent „Schritt hinzufügen“:**
  - Jede Seite zeigt in der Überschrift, wo man steht: „1 · Was soll passieren?“, dann „2 von 4 · Variable“, „3 von 4 · Aktion“ usw. (Variable und KNX-Wert 4 Seiten, Skript und Szene 3).
  - Das Fenster ist auf allen Seiten gleich breit und springt nicht mehr zwischen groß und klein.
  - Letzte Seite „✓ Schritt hinzugefügt“ neu: ganz oben orange „Noch nicht gespeichert – erst mit „Änderungen übernehmen““, darunter alle Schritte als Tabelle mit Pause, der neue Schritt grün hinterlegt. Der Schritt steht nicht mehr doppelt da.
  - „Zurück“ ist auf der letzten Seite ausgegraut – der Schritt ist dann schon angelegt. Vorher konnte man zurückgehen und ihn mit „Weiter“ ein zweites Mal anlegen.

### Build 62 (15.12.2026)

#### Geändert
- **Die Bibliothek heißt jetzt KNXconnect** (vorher SYMAKTOR), das Repository ebenso. Die Geräte heißen in „Instanz hinzufügen“ „Gerät (KNXconnect)“, ohne „(virtuell)“ – zum Finden „KNXconnect“ ins Suchfeld tippen.
- **KNX-Kopplung heißt jetzt Variablen-Connector, Geräte-Kopplung heißt Geräte-Connector.**
- Neue Modul- und Ordnernamen mit KC davor (z. B. KCSchaltDimmAktor, KCVariablenConnector), gemeinsame Dateien unter `libs/KC….php`.
- Der Knopf **„Dokumentation“** springt je Gerät direkt zu seinem Abschnitt im README.
- Im README ein Satz zur Abgrenzung: KNXconnect ist kein KNX-Gateway zum Kaufen und hat nichts mit Produkten ähnlichen Namens zu tun.

#### Wichtig beim Update
- **Bestehende Instanzen laufen weiter** – die Kennungen (GUIDs) sind unverändert, Einstellungen, Variablen, Archive und die Namen der Instanzen bleiben.
- **Funktionen für Skripte haben neue Präfixe.** Skripte, die eine dieser Funktionen aufrufen, einmal anpassen:

| Gerät | alt | neu |
|---|---|---|
| KNX-Adressbuch | `KAB_` | `KCAB_` |
| Schalt-/Dimmaktor | `VKA_` | `KCSD_` |
| RGB(W)-Aktor | `VKRGB_` | `KCRGB_` |
| Tunable-White-Aktor | `VKTW_` | `KCTW_` |
| Szenen-Aktor | `VKSA_` | `KCSA_` |
| KNX-Szene | `KSZ_` | `KCSZ_` (z. B. `KCSZ_Run`) |
| Variablen-Connector | `VKK_` | `KCV_` |
| Geräte-Connector | `VKG_` | `KCG_` |
| Wetterstation | `VKW_` | `KCW_` |
| Uhrzeitgeber | `VKZ_` | `KCZ_` |

## Version 1.3

### Build 61 (15.12.2026)

#### Geändert
- **Geräte-Kopplung, Dialog beim Zahnrad:** jedes Adressfeld hat jetzt die Reihe Feld · **✕** (Feld leeren) · **Auswählen** · Name. „Auswählen“ öffnet das Auswahlfenster für genau dieses Feld (passender Datentyp, mit dem Variablennamen vorgesucht), „Übernehmen“ schreibt direkt ins Feld im Dialog. Der Name sitzt auf Höhe der Adresse.
- Geräte-Kopplung, **„Erweitert“** nach Abschnitten gegliedert (Zu 1 · Wert / Zu 2 · Dimmen / Zu 3 · Feste Werte), unter jeder Einstellung ein Satz, was sie bewirkt. „Nach dem Start“ heißt jetzt „Nach einem Neustart von Symcon“ mit den Möglichkeiten „nichts tun“, „aktuellen Wert auf den Bus senden“, „Wert vom Bus abfragen, Gerät darauf setzen“.
- Geräte-Kopplung, Knopf unter der Liste heißt **„Gruppenadresse zuordnen …“**. Im Fenster zuerst „Wofür ist die Adresse?“ – ohne Vorauswahl, benannt wie die Abschnitte im Dialog mit der jetzigen Adresse („1 · Lautstärke als Wert – Gruppenadresse Wert (jetzt 31/4/1)“). Die Liste erscheint erst danach, gefiltert nach Datentyp und mit dem Variablennamen vorgesucht.
- **Falscher Datentyp (alle Geräte):** passt der Datentyp aus der ETS nicht zum Feld (anderer Haupttyp), steht neben dem Feld rot und fett „Falscher Datentyp: in der ETS … – dieses Feld braucht …“. Die Prüfung meldet einen Fehler, und die Adresse wird nicht benutzt.
- **KNX-Adressbuch:**
  - Spalte „Verwendet“ nur noch als Zahl, „Beschreibung“ aus der Liste genommen.
  - Neuer Knopf **„Wo verwendet? …“** öffnet ein eigenes Fenster mit Adresse, Name · Datentyp · Quelle, der Tabelle ID | Instanz | Feld | Datentyp, „Instanz öffnen“ und „Ins Adressbuch übernehmen …“. Werden verschiedene Datentypen verwendet: rote Warnung und ⚠ in der Zeile. Der Bereich „Wo wird eine Adresse verwendet?“ unten entfällt.
  - Knopf „Adresse hinzufügen …“ heißt **„Neue Gruppenadresse erstellen …“**; „Löschen“ mit Abstand zu den anderen Knöpfen. Ohne markierte Zeile sind die Knöpfe grau (sonst Hinweis „Bitte eine Gruppenadresse in der Liste markieren.“).
  - **Ins Adressbuch übernehmen:** Ist die Adresse in einem Gerät eingetragen, steht ihr Datentyp fest („Festgelegt: …“). Der Name ist vorbelegt mit ID der Instanz, Gerät und Feld, z. B. „[12345] Deckenlautsprecher Steuerung Play“. Dafür meldet jedes Gerät seine Adressen samt Datentyp und Feld selbst.
  - **Pflichtfelder:** Name und – bei neuer Gruppe – die Namen von Haupt- und Mittelgruppe; leer rot markiert, ohne wird nicht gespeichert.
- **KNX-Szene, Assistent:** letzte Seite heißt „Schritt hinzugefügt“ und zeigt oben grün den neuen Schritt, darunter alle Schritte der Szene (der neue fett) und deutlich „Weiter: noch einen Schritt hinzufügen · Fertig: Fenster schließen“. Im Schritt-Dialog ein ✕ zum Leeren der Adresse.
- **Adressen in Suchfeldern:** „1 2 3“ wird auch in Suchfeldern sofort zu „1/2/3“ (Auswahlfenster, Assistent der KNX-Szene, Adressbuch).

#### Behoben
- Geräte-Kopplung, „Gruppenadresse zuordnen“: das Fenster zeigte „Wert“, eingetragen wurde aber als Status-Adresse.
- KNX-Adressbuch: nach dem Speichern sprang die Liste auf „alle Adressen“ zurück, obwohl oben eine andere Ansicht gewählt war.

### Build 60 (15.12.2026)

#### Neu
- **KNX-Adressbuch: Adressen in Symcon anlegen.** „Adresse hinzufügen …“ mit Gruppenadresse, Name, Datentyp, Haupt-/Mittelgruppe und Beschreibung; neben dem Adressfeld sofort „frei“, „schon im Adressbuch“ oder „wird verwendet in …“; **„Nächste freie“** schlägt zur Haupt-/Mittelgruppe die kleinste freie Unteradresse vor (weder im Adressbuch noch in einem Gerät). Gruppennamen werden aus vorhandenen Einträgen ergänzt.
- Solche Einträge haben die **Quelle „Symcon“**: nur sie lassen sich bearbeiten und löschen; ein neuer ETS-Import lässt sie stehen, kommt dieselbe Adresse aus der ETS, gilt der ETS-Eintrag. Haupt- und Mittelgruppe werden getrennt gespeichert (Vorbereitung für den Export).
- **„Ins Adressbuch übernehmen“:** in der Liste (Anzeigen → „verwendet, aber nicht im Adressbuch“), bei „Wo wird eine Adresse verwendet?“ und in allen Geräten im Auswahlfenster für eine getippte Adresse (Name aus Gerät und Feld, Datentyp des Felds, mit Rückfrage).
- Liste: Spalten **Quelle** und **Verwendet** („2× Wandlampe, Player Wohnzimmer“), Auswahl **Anzeigen**: alle / verwendet / in Symcon angelegt / verwendet, aber nicht im Adressbuch.

### Build 59 (15.12.2026)

#### Behoben
- Geräte-Kopplung, **Feste Werte per Taster:** Bei Zeilen aus Build 56 bzw. nach dem Dialog fehlte der zu setzende Wert – jedes Telegramm setzte die Variable auf 0 (z. B. „Zurück“ statt „Pause“). Der Wert kommt jetzt aus der Variable selbst (der n-te Wert ihrer Auswahl); im Debug steht „Fester Wert: Steuerung ← 2 (Pause 31/6/2)“. Ohne bekannten Wert wird nichts gesetzt.

#### Geändert
- Geräte-Kopplung, Prüfung: **dieselbe Gruppenadresse mehrfach eingetragen** wird gemeldet (z. B. „Wiedergabe · Wert“ und „Lautstärke · Dimmen“ auf 31/5/1) – sonst kämen Telegramme der einen Funktion bei der anderen an.
- Geräte-Kopplung, „Erweitert“: kürzere Texte in den Auswahlen „Datentyp Dimmen“ und „Datentyp feste Werte“ (wurden abgeschnitten).

### Build 58 (15.12.2026)

#### Behoben
- Geräte-Kopplung ließ sich nach dem Update auf Build 57 nicht laden („Access level to …::Migrate() must be public“): Eine interne Funktion hieß wie eine Funktion von Symcon selbst – umbenannt.

### Build 57 (15.12.2026)

#### Geändert
- **Geräte-Kopplung: eine Zeile je Variable statt einer Zeile je Art.** Der Dialog beim Zahnrad zeigt von Anfang an alles, was zur Variable passt, in drei nummerierten Abschnitten mit Erklärung und KNX-Datentyp in der Überschrift: **1 · Wert** (mit optionaler Status-Adresse und Richtung), **2 · Dimmen per Taster** (3.007 – lang drücken, loslassen = Stopp; Schrittweite, Ober- und Untergrenze), **3 · Feste Werte per Taster** (je Wert eine Adresse). Eine leere Adresse heißt „wird nicht benutzt“. Nicht Passendes steht grau mit Begründung; Datentypen, Wiederholzeit und Senden-Verhalten unter „Erweitert“. Kein Umstellen einer „Art“ mehr.
- Liste: **Haken „Aktiv“ ganz vorne**, direkt umschaltbar; Spalte **„Mit KNX verbunden“** in Worten („Wert 31/4/1 · Dimmen 31/4/3 · Pause 31/4/11“).
- Knöpfe unter der Liste: „Gruppenadresse aus dem Adressbuch …“ (mit Wahl, wofür die Adresse eingetragen wird), „Variable hinzufügen“, „Variable öffnen“ – mit gleichmäßigen Abständen. „Auslöser-Zeilen anlegen“ entfällt (steckt im Dialog).
- Einstellungen aus Build 56 werden beim Öffnen automatisch in die neue Form übernommen.
- **Auswahlfenster „Gruppenadresse wählen“ (alle Geräte):** eine vollständige Adresse im Suchfeld ist immer wählbar – steht sie nicht im Adressbuch, mit dem Vermerk „nicht im Adressbuch“; „Übernehmen“ ohne markierte Zeile nimmt die getippte Adresse.
- Adressfelder in den Dialogen der Geräte-Kopplung und beim Schritt „KNX-Wert senden“ der KNX-Szene: „31 4 1“ → „31/4/1“, daneben der Name aus dem Adressbuch (spätestens beim Speichern umgestellt).

### Build 56 (15.12.2026)

#### Neu
- **Geräte-Kopplung (Arbeitstitel):** verbindet ein ganzes Gerät in Symcon (Player, Wallbox, Zähler …) mit dem KNX-Bus – je Variable eine oder mehrere Zeilen in einer Tabelle mit Bearbeiten-Dialog. Arten je Zeile:
  - **Wert koppeln** – in eine oder beide Richtungen, wahlweise mit eigener Status-Adresse; je Zeile „Bei Änderung senden“, „Zyklisch senden“, „Nach dem Start“ (nichts / Gerätewert senden / Wert vom Bus abfragen) und „Leseanfragen beantworten“
  - **Auslöser** – ein Telegramm setzt die Variable auf einen festen Wert (z. B. Taster „Weiter“ → Steuerung = Weiter)
  - **Schritt** – lauter/leiser per Taster: 3.007 solange gedrückt (Stopp beim Loslassen), 1.007/1.008 je Druck ein Schritt; Schrittweite, Wiederholung und Grenzen einstellbar
- **„Variablen einlesen“** nur auf Knopfdruck: vorhandene Zeilen bleiben, neue Variablen bekommen eine Zeile mit Vorschlag (Datentyp aus Typ und Darstellung: Auswahl → 5.010, % → 5.001, W → 14.056, kWh → 13.013, Text → 16.000 …; Variable ohne Aktion → nur Gerät → KNX). Fehlende Variablen werden markiert und deaktiviert. Gruppenadressen bleiben leer.
- **„Auslöser-Zeilen anlegen“** für die markierte Variable: je fester Wert eine Zeile (1.017).
- **„Von anderer Geräte-Kopplung übernehmen“:** Zeilen eines gleichartigen Geräts, zugeordnet über den Ident der Variablen, ohne Gruppenadressen.
- „Gruppenadresse wählen“ / „Status-Adresse wählen“ für die markierte Zeile aus dem Adressbuch; Knopf zum Öffnen der Variable.
- Beide Anbindungen: direkt am KNX-Gateway (Standard) oder über KNX-Instanzen (Dimmen relativ über die Instanz mit Richtung und Schrittweite).
- Funktions-Präfix `VKG` (Arbeitsstand, Namensrunde folgt).

### Build 55 (15.12.2026)

#### Geändert
- KNX-Szene, Schritt „KNX-Wert senden“: Suche und Auswahl auf **einer** Seite – oben das Suchfeld, darunter erscheinen beim Tippen sofort die Treffer und der Datentyp. Der Datentyp folgt der gewählten Adresse. Bisher waren das zwei Seiten.

#### Neu
- Szenen-Aktor: Knopf **„Aus Adressbuch wählen“** neben dem Namen – holt Name und Szenen-Adresse in einem Schritt, wie bei der KNX-Kopplung.

### Build 54 (14.12.2026)

#### Geändert
- Adressbuch, „Wo wird eine Adresse verwendet?“: Eine eingetippte Adresse wie „1 1 8“ wird wie in den Geräten sofort als „1/1/8“ geschrieben.

### Build 53 (14.12.2026)

#### Geändert
- Adressbuch, „Wo wird eine Adresse verwendet?“: Der Knopf „Suchen“ entfällt – gesucht wird sofort beim Eintippen einer vollständigen Adresse, beim Markieren einer Zeile und beim Umschalten des Hakens. Neben der Adresse steht ihr Name aus dem Adressbuch bzw. „nicht im Adressbuch“; eine unvollständige Adresse leert die Liste.

#### Am echten System bestätigt
- „Wo wird eine Adresse verwendet?“ findet die KNX-Instanzen von Symcon (Haken an).

### Build 52 (14.12.2026)

#### Neu
- KNX-Szene: neue Schrittart **„KNX-Wert auf eine Gruppenadresse senden“** – Adresse aus dem Adressbuch suchen (oder direkt eintragen), Datentyp wird vorgeschlagen, Wert passend zum Datentyp. Gesendet wird über den Szenen-Aktor, zu dem die Szene gehört (nur direkt am KNX-Gateway). Ohne Aktor meldet die Prüfung den Schritt.
- Szenen-Aktor: Funktion `VKSA_SendValue` für diese Schritte.
- KNX-Adressbuch: **„Wo wird eine Adresse verwendet?“** – zeigt jede Stelle, an der eine Gruppenadresse eingetragen ist (Instanz und Feld, Listenzeile, Szenenschritt), mit Knopf zum Öffnen. Eine Zeile im Adressbuch markieren genügt. Wahlweise auch die KNX-Instanzen von Symcon durchsuchen. Funktion `KAB_Usage`.

### Build 51 (14.12.2026)

#### Geändert
- Szenen-Aktor: Die Test-Knöpfe heißen jetzt nach dem, was im Alltag passiert: **„Ausführen und auf den Bus senden“** (wie die Variable „Ausführen“ – die Szene läuft, ihre Nummer geht raus) und **„Nur in Symcon ausführen“** (wie vom Taster – die Szene läuft, nichts wird gesendet). Der bisherige Knopf „Auf den Bus senden“ schickte nur die Nummer, ohne die Szene auszuführen – das war missverständlich und entfällt.

#### Am echten Bus bestätigt
- Szenen-Aktor und KNX-Szene: Szenennummer vom Bus startet die Szene, nichts geht zurück; in Symcon ausgelöst geht die Nummer genau einmal raus, das eigene Echo startet die Szene nicht erneut. „KNX-Szene öffnen“ für die markierte Zeile funktioniert.

### Build 50 (14.12.2026)

#### Neu
- Szenen-Aktor: Knopf **„KNX-Szene öffnen“** unter der Liste – Zeile markieren, der Knopf zeigt dann auf diese Szene („Szene ‚Heim‘ öffnen“). Nach „Neue KNX-Szene“ zeigt er auf die neue Szene; der zweite Knopf „Szene öffnen“ unter der Liste aus Build 49 entfällt.
- Szenen-Aktor: Knopf **„Vorhandene KNX-Szene hinzufügen“** neben „Neue KNX-Szene“ – Fenster mit den freien KNX-Szenen und der nächsten freien Nummer. Das „Hinzufügen“ der Liste ist dafür abgeschaltet, weil dort nicht klar war, was hinzukommt.

#### Geändert
- **Eine KNX-Szene gehört zu genau einem Szenen-Aktor.** Die Auswahl bietet nur Szenen an, die keinem anderen Aktor gehören; steht eine Szene in zwei Aktoren, meldet die Prüfung das (Status Fehler), und die Szene selbst zeigt eine Warnung.
- KNX-Szene: Gehört sie noch zu keinem Aktor, empfiehlt ihr Formular „Neue KNX-Szene“ im Szenen-Aktor als üblichen Weg.

### Build 49 (14.12.2026)

#### Neu
- Szenen-Aktor: Nach „Neue KNX-Szene“ → „Anlegen“ bleibt das Fenster offen und bietet **„Szene öffnen“** an – damit geht es direkt in der neuen Szene mit den Schritten weiter. Derselbe Knopf steht auch unter der Liste.
- Szenen-Aktor: Knopf **„Im Objektbaum nach Nummer ordnen“** – setzt die Szenen unter dem Aktor auf die Position ihrer Nummer und „Letzte Szene“ ganz nach oben. Nur auf Klick; von allein ordnet der Aktor nie um.

#### Geändert
- Szenen-Aktor: Die Spalte **„KNX-Szene“** ist jetzt eine eigene Auswahl, die nur KNX-Szenen anbietet, kurz mit ID („Heim (56896)“). Bisher bot sie alle Instanzen an und zeigte den ganzen Pfad – die Einschränkung auf KNX-Szenen wirkte in Symcon nicht.
- Szenen-Aktor: „Letzte Szene“ wird ganz oben angelegt (Position 0), neue KNX-Szenen an der Position ihrer Nummer. Gilt für neu angelegte Objekte; vorhandene ordnet der neue Knopf.

### Build 48 (14.12.2026)

#### Neu
- **KNX-Szene:** eine Instanz pro Szene mit einem Ablauf aus Schritten – Variable ändern (umschalten, ein/aus, Wert setzen, erhöhen/verringern, Text), Skript starten oder eine andere KNX-Szene starten. Nach jedem Schritt eine einstellbare Pause; Reihenfolge per Drag-and-drop, Bearbeiten mit dem Stift, Hinzufügen über einen Assistenten. Einstellbar, ob ein erneutes Auslösen während des Ablaufs ignoriert wird oder die Szene von vorn beginnt. Schleifenschutz: Eine Szene startet sich nie selbst, auch nicht über Umwege. Variable „Ausführen“ als Schalter (auch für eine Sprachsteuerung geeignet) und „Status“, Funktion `KSZ_Run`. Das Formular zeigt, in welchem Szenen-Aktor die Szene verwendet wird.
- **Szenen-Aktor (virtuell):** hängt an einer Szenen-Adresse (DPT 17.001/18.001) und ordnet jeder Szenennummer 1–64 eine KNX-Szene zu. Kommt die Nummer vom Bus, läuft die Szene ab; wird die Szene in Symcon ausgelöst, sendet der Aktor ihre Nummer auf den Bus (abschaltbar). Was vom Bus kommt, wird nie zurückgesendet, das eigene Echo wird erkannt. Knopf „Neue KNX-Szene“ legt eine Szene unter dem Aktor an und trägt sie gleich in die Liste ein. Test-Knöpfe „Vom Bus simulieren“ und „Auf den Bus senden“. Beide Anbindungen (direkt am Gateway oder über eine KNX-Instanz), Auswahl und Vorschlag aus dem Adressbuch.

#### Geändert
- Adressbuch, Vorschläge und Prüfung aller Geräte: **Szenennummer (17.x) und Szenensteuerung (18.x) gehören zusammen.** „Auswählen“ für ein Szenen-Feld zeigt beide, und eine Adresse mit dem jeweils anderen Szenen-Datentyp gilt nicht mehr als „in der ETS mit anderem Datentyp angelegt“.

### Build 47 (14.12.2026)

#### Neu
- KNX-Kopplung: Liste **„Weitere Adressen (nur hören)“** – wie in der ETS mehrere Gruppenadressen an einem Objekt, für Zentral-Aus, Gruppen und Szenen. Je Zeile: Gruppenadresse, Datentyp (auch ein anderer als der der Hauptadresse), „Hört auf Wert“ (z. B. nur AUS, oder Szene 3) und „Gerät bekommt“ (z. B. AUS). Auf diesen Adressen wird nie gesendet. Mit „Aus Adressbuch hinzufügen“; über KNX-Instanzen stattdessen mit einer KNX-Instanz je Zeile.

### Build 46 (10.12.2026)

#### Neu (vorübergehend)
- **Diagnose der Sendeversuche.** Solange unklar ist, was bei einer Zeitüberschreitung am Gateway wirklich passiert, schreibt jedes Gerät dazu Zeilen mit „[Sendeversuch]“ ins Meldungsfenster: wann das Gateway nicht geantwortet hat, ob das Telegramm trotzdem auf dem Bus war, wann der erneute Versuch angenommen wurde und ob der Wert dadurch doppelt gesendet wurde. Ohne Störung schreibt die Diagnose nichts. Sie wird wieder ausgebaut, sobald das Verhalten geklärt ist.

### Build 45 (10.12.2026)

#### Neu
- **Erneuter Sendeversuch, wenn das Gateway nicht antwortet** (alle Geräte, direkt am Gateway). Bei „Zeitüberschreitung beim Warten auf Antwort“ ging das Telegramm bisher verloren, mit einer Warnung im Meldungsfenster. Jetzt wird es nach etwa 30 Sekunden erneut gesendet, bis zu dreimal. Ein neuerer Wert für dieselbe Adresse ersetzt den wartenden Versuch; Antworten auf Leseanfragen werden nicht wiederholt. Eine Meldung gibt es erst, wenn auch der letzte Versuch scheitert – die Versuche stehen im Debug.

### Build 44 (10.12.2026)

#### Neu
- KNX-Kopplung: Knopf **„Aus Adressbuch wählen“** neben dem Namen der Instanz. Eine Gruppenadresse auswählen, und Name der Instanz, Gruppenadresse sowie Datentyp und Einheit sind in einem Schritt gesetzt (vorhandene Einträge werden überschrieben; das Auswahl-Fenster weist darauf hin). Ohne Datentyp in der ETS bleibt der Datentyp stehen, mit Hinweis.

#### Geändert
- KNX-Kopplung: „Nachkommastellen der Variable“ hat die neue Standard-Wahl **„automatisch“**: Zähler (alle 12.x und 13.x – Zählimpulse, Energie, Volumen, Zeit) werden abgeschnitten, alles andere gerundet. Ein neuer Zähler ist damit von Anfang an richtig eingestellt; wer später von „runden“ auf „abschneiden“ umstellt, sieht den Wert sonst einmalig um 1 sinken. „runden“ und „abschneiden“ gibt es weiter als feste Wahl. Hinweis: Bestehende Kopplungen mit 12.x/13.x, die auf dem bisherigen Standard „runden“ standen, laufen jetzt auf „automatisch“ und können dabei einmalig um 1 sinken.

### Build 43 (10.12.2026)

#### Neu
- **Feld „Name der Instanz“ oben in allen Formularen.** Ändern benennt die Instanz sofort um (ohne „Änderungen übernehmen“); die Vorschläge aus dem Adressbuch suchen danach gleich nach dem neuen Namen.

#### Geändert
- **„Direkt am KNX-Gateway“ ist der Standard** bei neu angelegten Instanzen aller Geräte und steht in der Auswahl an erster Stelle. Bestehende Instanzen behalten ihre Einstellung.

#### Behoben
- **„Auswählen“ bei allen Geräten:** Beim Öffnen des Auswahl-Fensters erschien die Meldung „Warning: Array to string conversion“. Die Inhalte der Adressfelder wurden falsch verschachtelt übergeben; dadurch startete das Fenster auch nicht mit der passenden Vorauswahl (z. B. den Adressen zur schon eingetragenen Lampe) und zeigte stattdessen alle Adressen. Betroffen waren alle Felder mit Vorschlägen.
- KNX-Kopplung: „Auswählen“ richtet sich jetzt nach dem Datentyp, der gerade im Formular gewählt ist – auch wenn er noch nicht übernommen wurde. Vorher zeigte das Fenster nach einem Wechsel des Datentyps weiter die Adressen zum alten Typ. Auch die Beschriftung der Adressfelder („Gruppenadresse (DPT …)“), der Vorschlag daneben und „Übernehmen“ wechseln sofort mit.
- Wetterstation: Messwerte mit ganzzahligem Datentyp (UV-Index, Windrichtung, eigene Ganzzahl-Messwerte) werden wie bei der KNX-Kopplung erst gerundet und dann verglichen – dieselbe Zahl geht nicht mehr mehrfach auf den Bus.

#### Dokumentation
- README: Abschnitt „So nutzt man das Adressbuch am besten“ – die Reihenfolge beim Einrichten (Instanz benennen, Datentyp wählen, Vorschlag übernehmen, erst zum Schluss „Änderungen übernehmen“).

### Build 42 (10.12.2026)

#### Neu
- KNX-Kopplung: Schalter **„Bei Änderung senden“**. Aus = nur zyklisch senden; ist auch das zyklische Senden aus, geht der Wert nur auf Leseanfrage auf den Bus.
- KNX-Kopplung: Auswahl **„Nachkommastellen der Variable“** (runden / abschneiden) bei Datentypen, die nur ganze Zahlen übertragen. „Abschneiden“ passt zu Zählern: Der Wert springt genau dann um, wenn die nächste volle Einheit erreicht ist.

#### Behoben
- KNX-Kopplung: Bei Ganzzahl-Datentypen (z. B. 13.013 kWh) wurde der ungerundete Wert mit dem zuletzt gesendeten verglichen. Dadurch ging ein Telegramm an beliebiger Stelle „mittendrin“ raus und wurde erst dann gerundet, und ohne Mindeständerung wurde dieselbe Zahl bei jeder kleinen Änderung erneut gesendet. Jetzt wird zuerst die ganze Zahl gebildet und dann verglichen – jede Zahl geht nur einmal auf den Bus.

### Build 41 (09.12.2026)

#### Neu
- **Sendeversatz bei zyklischem Senden.** Jede Instanz hat einen eigenen, festen Versatz (aus der Instanz-ID berechnet). Das erste zyklische Telegramm nach Neustart, Modul-Update oder „Änderungen übernehmen“ kommt um diesen Versatz verschoben, danach läuft der eingestellte Abstand normal weiter. Ohne das hätten alle Instanzen mit gleichem Abstand dauerhaft in derselben Sekunde gesendet – bei vielen Instanzen zu viel für den Bus. Gilt für „Status regelmäßig wiederholen“ (Schalt-/Dimmaktor, RGB(W)-Aktor, TW-Aktor) und „Zyklisch senden“ (KNX-Kopplung).
- KNX-Kopplung: Auch das Senden bzw. Abfragen nach dem Start von Symcon ist verteilt (20 Sekunden plus 0 bis 19 Sekunden Versatz).

### Build 40 (09.12.2026)

#### Geändert
- KNX-Kopplung: Der Abgleich nach „Änderungen übernehmen“ läuft nur noch beim ersten Mal und wenn sich Datentyp, Gruppenadresse, Status-Adresse, Variable des Geräts, Richtung oder Anbindung geändert haben. Änderungen am Verhalten (Zyklus, Mindeständerung, Nachkommastellen …) senden nichts mehr.

### Build 39 (09.12.2026)

#### Neu
- KNX-Kopplung: **Abgleich nach „Änderungen übernehmen“.** Eine Sekunde danach wird einmal abgeglichen, damit Bus und die Variable „Wert“ sofort stimmen – der Wert des Geräts wird gesendet bzw. bei „nur KNX → Gerät“ vom Bus abgefragt. Auslöser (1.017) und Szenen werden dabei nicht gesendet.

### Build 38 (09.12.2026)

#### Geändert
- **Alle Formulare einheitlich aufgebaut** nach dem Vorbild der KNX-Kopplung: zuerst „KNX“, dann „Gerät in Symcon“, dann „Verhalten“. Es ändert sich nur die Anordnung – Einstellungen und gespeicherte Werte bleiben.
  - Schalt-/Dimmaktor, RGB(W)- und TW-Aktor: Bereiche „KNX – Eingänge“, „KNX – Rückmeldungen“, „Gerät in Symcon (die Lampe, optional)“ und „Verhalten“, alle aufgeklappt. „Werte melden“ und „Status regelmäßig wiederholen“ stehen jetzt oben in „Verhalten“. In „Gerät“ und „Verhalten“ höchstens zwei gleich breite Felder je Zeile.
  - TW-Aktor: Warmweiß/Kaltweiß und „Helligkeit über die Farbtemperatur“ stehen jetzt in „Verhalten“ (vorher „Grundeinstellungen“).
  - Uhrzeitgeber: Bereiche „KNX“ (Adressen, „Zeit anfordern“, Leseanfragen) und „Verhalten“ (wann gesendet wird).
  - Wetterstation: Die Zeilen „Quelle – Ziel“ bleiben; die Bereiche sagen im Namen, was sie enthalten, „In Betrieb“ und „Leseanfragen beantworten“ stehen bei den Messwerten, das Sendeverhalten heißt „Verhalten“.

### Build 37 (09.12.2026)

#### Geändert
- KNX-Kopplung: Bereich „Verhalten“ aufgeräumt – alle Felder gleich breit und sauber untereinander, „Nachkommastellen der Anzeige“ in eigener Zeile. Die Einheit des Datentyps steht jetzt direkt im Feld „Senden ab einer Änderung von“ statt als Text daneben.

### Build 36 (09.12.2026)

#### Neu
- KNX-Kopplung: Feld **„Nachkommastellen der Anzeige“** (0 bis 3) für die Variablen „Wert“ und „Status“ bei Kommazahlen. Betrifft nur die Darstellung, nicht den gesendeten Wert.

### Build 35 (09.12.2026)

#### Neu
- KNX-Kopplung: Variable **„Wert“** unter der Instanz (zuletzt gesendeter oder empfangener Wert, mit Einheit), mit separater Status-Adresse zusätzlich **„Status“**. Im Objektbaum steht bei der Instanz die Gruppenadresse.
- KNX-Kopplung: neben „Senden ab einer Änderung von“ steht die Einheit des gewählten Datentyps.

#### Geändert
- KNX-Kopplung: beim Abgleich heißt es „Gerät“ statt „Symcon“ („nur Gerät → KNX“, „nur KNX → Gerät“).
- KNX-Kopplung: „Zyklisch senden in Sekunden (0 = aus)“ – die Einheit steht jetzt in der Beschriftung.
- KNX-Kopplung: „Senden ab einer Änderung von“ wird nur bei Zahlen angezeigt.

#### Behoben
- KNX-Kopplung: Mit „Leseanfragen beantworten“ konnte die Kopplung ihre eigene Abfrage („Wert vom Bus abfragen“) selbst beantworten. Der Knopf wird jetzt ausgeblendet, solange Leseanfragen beantwortet werden; die Kombination mit „Nach dem Start: Wert vom Bus abfragen“ meldet die Prüfung; eine eigene Leseanfrage wird nie selbst beantwortet.

### Build 34 (09.12.2026)

#### Geändert
- KNX-Kopplung: Der Schalter heißt jetzt „Separate Adresse für den Status (Rückmeldung) verwenden“.
- KNX-Kopplung: „Leseanfragen beantworten“ steht direkt unter den Adressen; mit separater Status-Adresse lautet die Beschriftung „Leseanfragen beantworten (von Status-Adresse)“. Der Erklärtext steht darunter.

### Build 33 (09.12.2026)

#### Geändert
- **KNX-Kopplung: Formular neu aufgebaut** in drei Bereiche – „KNX“ (Datentyp, Gruppenadresse, Status-Adresse, Leseanfragen), „Gerät in Symcon“ (Variable, Umrechnung) und „Verhalten“ (Abgleich, Start, Senden).
- **Zyklisch senden jetzt in Sekunden** (0 = nicht zyklisch, bis 3600) statt einer Auswahl in Minuten. Wer in Build 31/32 „regelmäßig senden“ eingestellt hatte, trägt den Wert einmal neu ein.
- „Leseanfragen beantworten“ wird ausgeblendet, wenn nur vom Bus zum Gerät abgeglichen wird.

### Build 32 (09.12.2026)

#### Geändert
- **KNX-Kopplung: Datentypen mit Bezeichnung und Einheit** in der gewohnten Schreibweise, z. B. „9.007 - Luftfeuchte (%)“. Die zweite Auswahl heißt jetzt „Einheit“.
- Deutlich mehr Datentypen zur Wahl (rund 180 statt 50), darunter alle 4-Byte-Gleitkommatypen.
- Neuer allgemeiner Eintrag je Haupttyp (z. B. „9.* - 2-Byte Gleitkommawert“) für Werte ohne passenden Untertyp.

### Build 31 (09.12.2026)

#### Neu
- **Neues Gerät: KNX-Kopplung (virtuell).** Verbindet eine beliebige Variable in Symcon mit dem KNX-Bus.
  - Datentyp in zwei Stufen wählbar (Haupttyp, dann genauer): 1 Bit, Prozent/Zähler, Ganzzahlen, Gleitkomma, Text, Szene, Farbe
  - Abgleich in beide Richtungen, nur Symcon → KNX oder nur KNX → Symcon, mit Schleifenschutz
  - wahlweise eigene Adresse für den Status (Verhalten wie ein Aktor)
  - Umrechnung mit Faktor und Versatz, Mindeständerung, regelmäßiges Senden, Verhalten nach dem Start, Antwort auf Leseanfragen
  - Knöpfe „Wert jetzt senden“ und „Wert vom Bus abfragen“
  - Anbindung direkt am KNX-Gateway oder über KNX-Instanzen; direkt mit Auswahl, Namen und Vorschlägen aus dem KNX-Adressbuch

### Build 30 (07.12.2026)

#### Neu
- **Neues Gerät: Wetterstation (virtuell).** Gibt Wetterdaten aus beliebigen Symcon-Variablen als KNX-Wetterstation auf den Bus.
  - Messwerte: Außentemperatur, Luftfeuchte, Luftdruck, Windgeschwindigkeit, Windböen, Windrichtung, Regen, Regenmenge, UV-Index, Sonnenstrahlung; Wind und Luftdruck werden bei Bedarf umgerechnet (km/h → m/s, hPa → Pa)
  - bis zu vier Helligkeitsfühler mit eigenem Namen, daraus Dämmerungswert (Mittelwert oder ein bestimmter Fühler) und Tag/Nacht
  - eigene Messwerte mit frei gewähltem Namen und Datentyp
  - Schwellwerte als Liste: beliebig viele 1-Bit-Meldungen mit oberer/unterer Grenze, Wartezeiten, wählbarem Sendewert und Sperre
  - Senden bei Änderung (klein/mittel/groß) und/oder regelmäßig, Wiederholung der Meldungen, „In Betrieb“, Antwort auf Leseanfragen, Knopf „Alles jetzt senden“
  - Hinweis, wenn eine Quelle längere Zeit keinen neuen Wert geliefert hat
  - Anbindung direkt am KNX-Gateway oder über KNX-Instanzen; direkt mit Auswahl, Namen und Vorschlägen aus dem KNX-Adressbuch
- Prüfung: eigener Block „Quellen in Symcon“ mit Knopf „Öffnen“ je Quelle

### Build 29 (07.12.2026)

#### Neu
- **Neues Gerät: Uhrzeitgeber (virtuell).** Sendet Uhrzeit (DPT 10.001), Datum (DPT 11.001) und Datum + Uhrzeit (DPT 19.001) von Symcon auf den Bus.
  - Abgleich täglich, wöchentlich oder alle X Tage zu einer festen Uhrzeit
  - zusätzlich nach dem Start von Symcon und nach der Umstellung Sommer-/Winterzeit (beides abschaltbar)
  - auf Anforderung über einen 1-Bit-Eingang, bei Leseanfragen (direkt am Gateway) und von Hand über „Jetzt senden“
  - Anbindung direkt am KNX-Gateway oder über KNX-Instanzen; direkt mit Auswahl, Namen und Vorschlägen aus dem KNX-Adressbuch
  - Hinweis unter „Prüfung“, wenn ein anderes Gerät auf eine der Adressen schreibt (zweiter Zeitgeber in der Anlage)
  - Variable „Zuletzt gesendet“, Anzeige des nächsten Abgleichs

### Build 28 (06.12.2026)

#### Neu
- **Vorschläge aus dem Adressbuch auch im RGB(W)- und im Tunable-White-Aktor.** Weil dort viele Felder denselben Datentyp haben, entscheidet zusätzlich ein Stichwort im Namen der Gruppenadresse, zu welchem Feld sie passt (Rot, Grün, Blau, Weiß, Sättigung, Helligkeit, Farbton, HSV, Farbtemperatur, Kaltweiß, Warmweiß – jeweils auch in gängigen anderen Schreibweisen). Ohne passendes Stichwort gibt es für solche Felder keinen Vorschlag.
- Feld „Treppenlicht“ (alle Aktoren): Vorschlag, wenn eine passende Adresse „Treppenlicht“ o. Ä. im Namen trägt
- **Weitere Eingänge:** Knopf „Aus Adressbuch hinzufügen“ unter der Liste – wählt eine Adresse im Fenster und hängt sie als neue Zeile an; die Funktion stellt man danach in der Zeile ein
- **RGB(W)- und Tunable-White-Aktor auf dem Stand des Schalt-/Dimmaktors:**
  - Knopf „Mit Lampe abgleichen“ mit Ergebniszeile; Abgleich auch beim Übernehmen der Einstellungen und nach dem Start. Lässt sich aus den verknüpften Variablen nicht ablesen, ob die Lampe an ist, bleibt der Aktor unverändert.
  - Status Ein/Aus sofort, wenn der Aktor beim Dimmen ein- oder ausschaltet
  - Einstellungen „Werte melden“ (erst nach dem Dimmen / beim Dimmen alle 1, 5, 10, 20 %) und „Status regelmäßig wiederholen“

### Build 27 (06.12.2026)

#### Neu
- Rechts neben jedem gefüllten Adressfeld steht der Name mit Beschreibung aus dem KNX-Adressbuch (alle drei Aktoren) – sofort nach dem Eintippen, nach „Übernehmen“ und nach der Auswahl im Fenster. Mit Hinweis, wenn der Datentyp in der ETS nicht zum Feld passt, und „nicht im Adressbuch“, wenn die Adresse dort fehlt. Vorschläge bleiben kursiv und beginnen mit „Vorschlag:“.

#### Geändert
- Das Adressbuch heißt in „Instanz hinzufügen“ jetzt „KNX-Adressbuch (SYMAKTOR)“

### Build 26 (06.12.2026)

#### Neu
- Schalt-/Dimmaktor: **Vorschläge aus dem KNX-Adressbuch** rechts neben den Adressfeldern, jeweils mit eigenem Knopf „Übernehmen“. Eingetragen wird nie von selbst.
  - Ist schon eine Adresse eingetragen, wird für die leeren Felder die Adresse vorgeschlagen, deren Name die meisten Wörter mit ihr teilt (z. B. aus „X30 Wohnb. Ph. 2 schalten“ → „X30 Wohnb. Ph. 2 Dim-Relativ“) – unabhängig davon, wie die Gruppenadressen aufgebaut sind
  - Ist noch nichts eingetragen, wird nach dem Namen der Instanz in Name und Beschreibung der Adressen gesucht
  - Immer passend zum Datentyp des Felds; Status-Felder bekommen nur Adressen, die nach Rückmeldung klingen. Gibt es mehrere gleich gute Treffer, steht dort nur die Anzahl
  - Nach jedem Eintragen oder Übernehmen werden die Vorschläge der anderen Felder sofort neu berechnet
- „Auswählen“ öffnet das Fenster beim Schalt-/Dimmaktor vorgefiltert (Namensstamm einer eingetragenen Adresse, sonst Name der Instanz); findet das nichts, öffnet es ungefiltert

#### Geändert
- KNX-Adressbuch: Eingelesen wird nur noch der XML-Export der Gruppenadressen. Der Import von Projektdateien (.knxproj) ist entfernt – eine große Projektdatei brachte Symcon beim Hochladen zum Absturz („JSON parsing failed“). Die Dateiauswahl bietet nur noch .xml an.

### Build 25 (06.12.2026)

#### Geändert
- Prüfung in Blöcken: oben die Gruppenadressen als Text, darunter ein eigener Block „Lampe“ (und bei der Anbindung über KNX-Instanzen ein Block „KNX-Instanzen“), in dem jede Zeile den Knopf „Öffnen“ hat – die Knöpfe stehen so sauber untereinander

### Build 24 (06.12.2026)

#### Geändert
- Prüfung: Der Knopf „Öffnen“ steht jetzt vor dem Text, damit die Knöpfe untereinander ausgerichtet sind

### Build 23 (06.12.2026)

#### Neu
- Prüfung: Bei den Lampenvariablen steht der ganze Pfad im Objektbaum statt nur des Namens, und neben jeder Zeile mit einem Objekt (Lampe, KNX-Instanz) gibt es den Knopf „Öffnen“, der direkt dorthin springt (alle drei Aktoren)

### Build 22 (06.12.2026)

#### Behoben
- Fehlermeldung beim Modul-Update („InstanceInterface is not available … KNXAdressbuch::GetBook()“): Ein Aktor fragte das Adressbuch ab, während Symcon es gerade neu lud. Ist das Adressbuch nicht erreichbar, arbeitet der Aktor jetzt ohne Namen weiter, statt mit einem Fehler abzubrechen.

### Build 21 (06.12.2026)

#### Neu
- Gruppenadressen aus dem KNX-Adressbuch auswählen: Bei der Direktanbindung steht neben jedem Adressfeld der Knopf „Auswählen“ (alle drei Aktoren). Das Fenster zeigt nur Adressen, deren Datentyp zum Feld passt, lässt sich durchsuchen (Adresse wie „10 4 8“, Name, Gruppe) und mit „Nur Adressen mit Datentyp anzeigen“ einschränken. „Übernehmen“ trägt die Adresse ins Feld ein.
- Eintippen bleibt wie bisher möglich

### Build 20 (06.12.2026)

#### Geändert
- Das KNX-Adressbuch ist jetzt ein Konfigurator und steht im Objektbaum unter „Konfigurator Instanzen“. Eine in Build 18/19 angelegte Instanz bitte löschen und neu anlegen (danach die Datei noch einmal einlesen).
- Ein zweites KNX-Adressbuch meldet einen Fehlerstatus und nennt im Formular das Adressbuch, das die Aktoren verwenden (immer das mit der kleinsten ID)
- Die Aktoren zeigen bei der Direktanbindung unter „Prüfung“, aus welchem Adressbuch die Namen kommen – oder dass es noch keines gibt bzw. dass es leer ist

### Build 19 (06.12.2026)

#### Geändert
- Alle Geräte heißen in der Liste „Instanz hinzufügen“ jetzt „SYMAKTOR …“ (z. B. „SYMAKTOR KNX-Adressbuch“, „SYMAKTOR Schalt-/Dimmaktor (virtuell)“). Die Suche nach „SYMAKTOR“ zeigt damit genau die Geräte dieser Bibliothek; unter „KNX“ stehen sie weiter. Bestehende Instanzen behalten ihren Namen.

### Build 18 (06.12.2026)

#### Neu
- Neues Gerät **KNX-Adressbuch**: liest die Gruppenadressen aus der ETS ein (XML-Export der Gruppenadressen oder Projektdatei ohne Passwort; die Art der Datei wird erkannt) und zeigt sie in einer durchsuchbaren Liste mit Name, Datentyp, Gruppe und Beschreibung
- Alle drei Aktoren zeigen bei der Direktanbindung unter „Prüfung“ den Namen aus dem Adressbuch zur Gruppenadresse und weisen darauf hin, wenn der Datentyp in der ETS nicht zum Feld passt

### Build 17 (06.12.2026)

#### Neu
- RGB(W)-Aktor und Tunable-White-Aktor: Anbindung **direkt am KNX-Gateway**. Für jedes Objekt (auch Einzelkanäle, HSV einzeln und weitere Eingänge) lässt sich statt einer KNX-Instanz die Gruppenadresse eintragen, z. B. „12/5/3“ oder „12 5 3“.
- RGBW 6 Byte (DPT 251.600) direkt als ein Telegramm, beim Empfang mit Auswertung der Gültig-Bits; Kelvin (DPT 7.600), Farbton (DPT 5.003), RGB/HSV 3 Byte (DPT 232.600)
- Leseanfragen auf die Status-Adressen werden beantwortet (abschaltbar), Status nur bei Änderung, Debug mit `KNX ←` / `KNX →` / `KNX ✓` wie beim Schalt-/Dimmaktor

#### Geändert
- Die Anbindung über KNX-Instanzen bleibt unverändert und ist weiter die Voreinstellung; bestehende Instanzen müssen nicht angepasst werden

### Build 16 (06.12.2026)

#### Neu
- Schalt-/Dimmaktor: Knopf „Mit Lampe abgleichen“ im Formular. Liest die verknüpften Lampenvariablen, stellt den Aktor auf deren Stand, meldet den Status an den Bus und zeigt an, was gelesen wurde (z. B. „Lampe Ein/Aus = Aus, Lampe Helligkeit = 70 (70 %), Ein/Aus hat Vorrang“). Die Lampe selbst wird nicht geschaltet.

### Build 15 (06.12.2026)

#### Behoben
- Rückmeldung der Lampe ging verloren, wenn die Lampe innerhalb von 3 Sekunden nach einem Schreiben des Aktors oder während eines Dimmvorgangs geändert wurde – Aktor und Lampe blieben dann auseinander (z. B. Lampe an, Aktor aus). Solche Änderungen werden jetzt direkt danach nachgeprüft und übernommen (alle drei Geräte).
- Schalt-/Dimmaktor: Beim Übernehmen der Einstellungen und nach einem Symcon-Start gleicht der Aktor seinen Stand einmal mit der Lampe ab und meldet ihn an den Bus. Vorher blieb der alte Stand, bis sich die Lampe das nächste Mal änderte.

#### Dokumentation
- README: Zusammenspiel von „Lampe Ein/Aus“ und „Lampe Helligkeit“ (Reihenfolge beim Schalten, was bei der Rückmeldung Vorrang hat)

### Build 14 (05.12.2026)

#### Geändert
- Formulare: Texte bei Treppenlicht, Verzögerung und Status eigenständig formuliert (z. B. „Leuchtdauer“, „Warnzeit“, „Helligkeit beim Warnen“, „Dimmwert melden“, „Status regelmäßig wiederholen“). Einstellungen und Verhalten bleiben gleich, nichts muss neu eingestellt werden.

### Build 13 (05.12.2026)

#### Neu
- Status Ein/Aus wird sofort gesendet, sobald der Aktor ein- oder ausschaltet – auch beim Dimmen aus dem Aus (vorher erst beim Loslassen)
- Einstellung für den Dimmwert-Status: nach dem Dimmen (wie bisher) oder schon beim Dimmen in Schritten von 1 / 5 / 10 / 20 %
- Einstellung, den Status regelmäßig zu wiederholen (1 min bis stündlich) – Status Ein/Aus und Dimmwert, auch unverändert

#### Dokumentation
- README: Status-Einstellungen; Hinweis, welche Lampenvariablen für die Rückmeldung verknüpft werden müssen

### Build 12 (05.12.2026)

#### Behoben
- Direkt am KNX-Gateway: Telegramme werden im Empfang nur noch entgegengenommen und in einem eigenen Ablauf ausgewertet. Vorher lief das Schalten der Lampe (z. B. eines Netzwerkgeräts) noch im Empfang des Gateways – eine träge Lampe hielt den KNX-Empfang auf, und ein Telegramm, das in dieser Zeit kam, konnte verworfen werden („Sperre belegt“). Der Taster schaltete dann aus Sicht des Aktors nichts, kannte aber einen anderen Zustand – der nächste Tastendruck kam „verkehrt herum“.
- Ist der Aktor beschäftigt, wartet ein Telegramm jetzt, statt verworfen zu werden; die Reihenfolge bleibt erhalten
- Gesendet wird nie aus zwei Abläufen gleichzeitig (Reihenfolge Status Ein/Aus → Dimmwert bleibt)
- Keine Fehlermeldung mehr, wenn Symcon während eines Updates keine Daten der Instanz liefert

#### Neu
- Debug: `KNX ✓ 10/4/8 … ist auf dem Bus`, sobald das Gateway den eigenen Status bestätigt; schreibt ein anderes Gerät auf eine Status-Adresse, steht das ebenfalls im Debug

### Build 11 (05.12.2026)

#### Behoben
- Direkt am KNX-Gateway: Status und Antworten wurden direkt aus dem Empfang eines Telegramms gesendet. Das Gateway wartete dabei auf die Bestätigung der KNX-Schnittstelle, die es in diesem Moment nicht lesen konnte – der gesamte KNX-Empfang von Symcon hing jeweils rund 5 Sekunden, Telegramme gingen verloren, der Aktor reagierte kaum. Gesendet wird jetzt über eine Warteschlange und einen eigenen Timer, außerhalb des Empfangs und ohne die Sperre des Aktors.

#### Geändert
- Hinweis bei „Weitere Eingänge“ nennt KNX-Instanz bzw. Gruppenadresse

### Build 10 (05.12.2026)

#### Neu
- Schalt-/Dimmaktor: Anbindung **direkt am KNX-Gateway** – Gruppenadressen werden direkt eingetragen, KNX-Instanzen sind nicht mehr nötig (wahlweise weiter „Über KNX-Instanzen“)
- Eingabe der Gruppenadressen wie in der ETS: `12/5/3` oder `12 5 3` (wird zu `12/5/3`), Prüfung auf gültige Adressen beim Tippen
- Leseanfragen auf die Status-Adressen werden beantwortet (abschaltbar); Antwort-Telegramme schalten nichts
- Empfangsfilter: jeder Aktor bekommt nur Telegramme seiner eigenen Gruppenadressen; eigenes Echo wird erkannt
- Gemeinsame KNX-Bibliothek `libs/SymaktorKnx.php` (Kodierung für DPT 1.001, 3.007, 5.001, 5.003, 7.600, 232.600, 251.600) – Grundlage für RGB(W)- und TW-Aktor
- Installierte Version als letzte Zeile in jedem Formular

#### Geändert
- Eingabefeld-Beschriftungen höchstens 38 Zeichen (Symcon 9.1 legt längere über das Feld), betrifft drei Felder des RGB(W)-Aktors
- „Prüfung: gefundene Variablen“ heißt jetzt „Prüfung“

#### Dokumentation
- README: Abschnitte „Direkt am KNX-Gateway“ und „Fehlersuche“

## Version 1.2

### Build 9 (27.10.2026)

#### Neu
- Treppenlicht wie bei KNX-Aktoren für alle drei Geräte: eigenes Objekt „Treppenlicht“, Dauer, Verlängern (nichts / von vorn / anhängen), vorzeitiges Aus, Warnen vor dem Ausschalten (Warnhelligkeit, Vorwarndauer, hart/sanft; Schaltaktor: kurz aus/ein)
- Ein- und Ausschaltverzögerung für Schalt-Telegramme vom Bus
- Variable „Treppenlicht“ mit Ablaufzeit; Treppenlicht als Funktion in den weiteren Eingängen
- Laufendes Treppenlicht übersteht einen Symcon-Neustart

#### Geändert
- Gemeinsame Zeitsteuerung in `libs/SymaktorTimer.php`
- Texte in Formularen und Code ohne Herstellernamen, allgemein „KNX-Aktor“ bzw. „KNX-LED-Controller“

#### Dokumentation
- Treppenlicht und Verzögerung im README beschrieben
- README, CHANGELOG und Test-Liste ohne Herstellernamen

## Version 1.1

### Build 8 (23.10.2026)

#### Geändert
- RGB(W)-Aktor: Auswahl „Art des Aktors“ (RGB/RGBW) entfällt. Alle Felder sind immer sichtbar, der Weißkanal wird automatisch aktiv, sobald ein Weiß-Objekt eingetragen ist (Einzelkanal Weiß, RGBW 6 Byte, Lampe Weiß)

#### Dokumentation
- RGB/RGBW ohne Auswahl, 3 Byte oder 6 Byte erklärt

### Build 7 (23.10.2026)

#### Neu
- RGB(W)-Aktor: Eingang und Status „RGBW 6 Byte (DPT 251.600)“ im RGBW-Modus; Weiß-Bereich (0–100/0–255) wird aus der KNX-Variable erkannt, Status über `EIB_SetRGBW`
- Weitere Eingänge: Funktion „RGBW 6 Byte“

#### Dokumentation
- Unterschied RGB/RGBW und DPT 232.600/251.600 erklärt

### Build 6 (23.10.2026)

#### Geändert
- Hinweistexte bei Eingängen und Rückmeldungen in allen drei Geräten einheitlich

#### Dokumentation
- Erklärung zu den Status-Objekten (warum der Taster die Rückmeldung braucht) im README unter „Gut zu wissen“

### Build 5 (23.10.2026)

#### Neu
- Neues Gerät „Virtueller Tunable-White-Aktor“ nach Vorbild eines KNX-LED-Controllers: Schalten, Helligkeit und Farbtemperatur (% Kaltweiß / Kelvin) absolut und relativ, Einzelkanäle Kaltweiß/Warmweiß, alle Status-Objekte, weitere Eingänge
- Helligkeit über die Farbtemperatur konstant oder maximal, Dim2Warm, Einschaltverhalten, Dimmzeiten
- Lampe: Ein/Aus, Helligkeit, Farbtemperatur (Kelvin, Mired, %) und/oder Kanäle KW/WW, mit Rückmeldung

### Build 4 (23.10.2026)

#### Neu
- Neues Gerät „Virtueller RGB(W)-Aktor“ nach Vorbild eines KNX-LED-Controllers: Schalten, RGB/HSV 3 Byte, H/S/V absolut und relativ, Einzelkanäle R/G/B/W, alle Status-Objekte, weitere Eingänge
- Verhalten wie bei KNX-LED-Controllern: Einschaltverhalten, Ein-/Ausschaltzeit, Übergang absolut, Dimmzeiten für H/S/V, Einschalten mit H/S
- Lampe: Ein/Aus, Farbe (volle Farbe oder mit eingerechneter Helligkeit), Helligkeit, Weiß, Rückmeldung

#### Geändert
- Schalt-/Dimmaktor heißt in „Instanz hinzufügen“ jetzt „Virtueller Schalt-/Dimmaktor“ und steht wie der RGB(W)-Aktor unter Hersteller KNX
- Gemeinsame Funktionen beider Geräte in `libs/SymaktorHelper.php`

## Version 1.0

### Build 3 (23.10.2026)

#### Geändert
- Formular „Verhalten“ übersichtlicher: Zahlenfelder nebeneinander, kurze Beschriftungen ohne Abschneiden, Erklärungen als Hinweistext
- „Einschaltwert (%)“ erscheint nur bei „Beim Einschalten: Festen Wert“

### Build 2 (23.10.2026)

#### Neu
- Liste „Weitere Eingänge“: beliebig viele zusätzliche Gruppenadressen (z. B. Zentral-Aus, Raum-Aus, Panik-Ein, zweite Taste)
- Funktionen je Eingang: Schalten, Nur Ausschalten (bei 0), Nur Einschalten (bei 1), Ausschalten bei jedem Telegramm, Umschalten bei jedem Telegramm, Dimmen absolut, Dimmen relativ
- Prüfung meldet doppelt eingetragene Instanzen

### Build 1 (23.10.2026)

#### Neu
- Modul „Virtueller Schalt-/Dimmaktor“: bildet einen KNX-Schalt-/Dimmkanal nach
- Eingänge Schalten (1.001), Dimmen relativ (3.007), Dimmen absolut (5.001) über vorhandene KNX-Instanzen
- Rückmeldungen Status Ein/Aus (1.001) und Status Dimmwert (5.001)
- Zeitbasiertes Start-Stopp-Dimmen, Stufendimmen mit Telegrammwiederholung
- Einschaltverhalten (letzter/fester Wert), Mindesthelligkeit, Ausschalten beim Dunklerdimmen, Übergangszeit
- Verknüpfung einer Lampe (Ein/Aus- und Helligkeits-Variable, frei wählbarer Wertebereich) mit Rückmeldung
- Prüfung im Formular zeigt die gefundenen Variablen
- In „Instanz hinzufügen“ unter Hersteller KNX zu finden
