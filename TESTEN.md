# connect2KNX testen

Schön, dass du mittestest! connect2KNX lässt Symcon KNX-Geräte spielen: Alles, was in Symcon steckt, bekommt Gruppenadressen und lässt sich von Tastern, Panels und Visualisierungen am Bus bedienen, ganz ohne Skripte.

In der ersten Runde gibt es **keinen festen Testplan**. Verbinde einfach deine eigenen Geräte und probiere aus, was dich interessiert. Am meisten hilft uns zu erfahren, was klappt, was nicht klappt und **wo du nicht wusstest, was zu tun ist**. Die Formulare sollen sich selbst erklären, und jede Stelle, an der du hängen bleibst, ist eine wertvolle Rückmeldung.

---

## Was du brauchst

- **Symcon 9.1** oder neuer
- eine **KNX-Anbindung in Symcon** (IP-Schnittstelle oder IP-Router mit KNX-Gateway-Instanz)
- die **Einladung zum Testkanal** im Module Store
- empfohlen: den **XML-Export der Gruppenadressen aus der ETS**, damit Namen und Datentypen überall zur Auswahl stehen

## Bevor du anfängst

- **Backup von Symcon machen.** Es ist eine Testversion.
- **Zuerst mit freien Test-Gruppenadressen ausprobieren**, also mit Adressen, an denen kein Aktor hängt. Erst wenn alles so läuft, wie du es erwartest, echte Adressen verwenden.

## Installation

Nach der Einladung findest du connect2KNX im **Module Store** im Kanal **Testing**. Installieren wie jedes andere Modul. Die Geräte stehen danach unter „Instanz hinzufügen“ beim Hersteller **KNX**. Am schnellsten findest du sie, wenn du „connect2KNX“ ins Suchfeld tippst.

Ganz unten in jedem Formular steht die installierte Version, z. B. „connect2KNX 1.5 (Build 66) vom 16.12.2026“. Gib sie bitte bei jeder Meldung mit an.

## Einstieg (Vorschlag, keine Pflicht)

1. **connect2KNX Address Book** anlegen und den XML-Export der ETS importieren. In der ETS: Gruppenadressen → Rechtsklick → *Gruppenadressen exportieren* → Format XML.
2. **Ein Gerät verbinden:**
   - **connect2KNX Device**: ein ganzes Gerät (Player, Wallbox, Steckdose …), Variable für Variable
   - **connect2KNX Variable**: genau eine Variable, z. B. einen Sollwert oder eine Hilfsvariable
   - **connect2KNX Switch Dim Actuator**, **RGBW Actuator**, **Tunable White Actuator**: eine Lampe in Symcon wie einen KNX-Aktor bedienen
   - **connect2KNX Scene** und **Scene Actuator**: Szenen vom Bus in Symcon ausführen
3. In der ETS die Gruppenadressen wie gewohnt mit Tastern und Panels verbinden, dann ausprobieren.

Schritt für Schritt zur ersten Lampe führt die [Kurzanleitung](EINSTIEG.md). Was jedes Gerät kann, steht im [README](README.md). Der Knopf **„Dokumentation“** oben in jeder Instanz springt direkt zum passenden Abschnitt.

## Eine Bitte

Wer ein **Display, eine Zeitschaltuhr oder ein Panel mit Uhrzeit** am Bus hat: Probiere bitte **connect2KNX Clock** (Uhrzeit, Datum, Datum+Uhrzeit) und **connect2KNX Weather Station** aus und schreib, ob dein Gerät die Werte richtig anzeigt. Das können wir selbst nicht für alle Geräte prüfen.

Wer **Texte auf Displays** zeigt, z. B. Titel und Interpret vom Player: Seit Build 146 gibt es für Texte über 14 Zeichen „Kürzen“ und „Seiten im Wechsel“, dazu „Zusätze weglassen“ (connect2KNX Device: Zahnrad der Text-Zeile, Abschnitt 1; connect2KNX Variable: Abschnitt 1). Welche Art passt bei euch, wie schnell soll gewechselt werden – und fehlt eine Art, etwa der Text auf mehrere Zeilen verteilt?

Unten in jedem Formular steht der Bereich **Überblick**: zugeklappt, wenn alles in Ordnung ist, sonst offen mit den Hinweisen in Rot. Hilft er dir, oder schaust du da nie hin? Was fehlt dir dort, was ist zu viel?

Direkt unter dem einleitenden Text wählst du zuerst die **Anbindung an den KNX-Bus**: direkt am Gateway oder über KNX-Instanzen. Sobald Adressen verknüpft sind, ist sie gesperrt. Zum Wechseln muss man erst die Adressen löschen, beim Device gibt es dafür den Knopf „Alle Gruppenadressen löschen …“. Ist das für dich so verständlich und sinnvoll, oder stört dich die Sperre? Wie würdest du es lieber haben?

Ganz oben im Formular stehen jetzt **Zustand und Bus** der Instanz (z. B. „● Bereit · Wohnzimmer › Temperatur: 21,5 °C …“ und wann zuletzt etwas vom Bus kam bzw. auf den Bus ging). Hilft dir das, oder stört es? Probier ruhig auch, wie es ohne aussieht – mit dem Haken „Zustand oben im Formular anzeigen“ unten im Überblick. Fehlt dir dort etwas Wichtiges?

Im **Adressbuch** lassen sich jetzt auch **Adressen aus der ETS bearbeiten** (Schalter „ETS-Adressen bearbeiten“ über der Liste, dann das Zahnrad in der Zeile). Benutzt eine Instanz eine Adresse ohne Datentyp, trägt das Adressbuch ihren Datentyp selbst ein. Alles, was von der ETS abweicht, steht als „ETS, geändert“ in der Liste und oben im Bericht. Ist das verständlich? Würdest du so etwas nutzen, oder änderst du lieber gleich in der ETS?

Der **Schalt-/Dimmaktor** kann jetzt auch **Sperre, Nachtbetrieb, Störmeldung und Zähler** – jede Funktion mit eigenem Schalter in ihrem Abschnitt. Braucht ihr das? Fehlt euch eine Funktion, die euer echter Aktor hat (z. B. Szenen im Aktor oder Zwangsführung)?

## Fehler und Rückmeldungen melden

Bitte **alles im [Forum-Thread](https://community.symcon.de/t/145230)**, also nicht per Nachricht und nicht auf GitHub. So sehen alle Tester, was schon bekannt ist.

Für Fehler hilft dieses Schema (einfach kopieren):

```
Gerät/Modul:            z. B. connect2KNX Device mit Sonos-Player
Version:                letzte Zeile im Formular
Was habe ich gemacht:
Was habe ich erwartet:
Was ist passiert:
Anhänge:                Screenshot · Debug · ggf. Meldungen · ggf. Gruppenmonitor
```

**So kommst du an die Anhänge:**

- **Screenshot** vom Formular der Instanz, gern auch vom Dialog beim Zahnrad
- **Debug**: oben rechts in der Instanz auf das Debug-Symbol (Käfer), das Fenster offen lassen, den Fehler noch einmal auslösen, dann den Inhalt kopieren oder speichern
- **Meldungen**: im Reiter *Meldungen* der Symcon-Konsole die Einträge zur Uhrzeit des Fehlers
- **Gruppenmonitor der ETS** (Diagnose → Gruppenmonitor), wenn es um Telegramme auf dem Bus geht: Was kam an, was wurde gesendet?

Namen von Gruppenadressen oder Räumen darfst du vor dem Posten gern unkenntlich machen.

Auch Rückmeldungen ohne Fehler sind willkommen: „Das war unklar“, „Das hätte ich anders erwartet“, „Das fehlt mir“.

## Updates

Neue Builds kommen über den Testkanal, du aktualisierst wie gewohnt im Module Store. Was sich geändert hat, steht im [CHANGELOG](CHANGELOG.md).

**Meldung „Timer KnxSend existiert nicht“:** Kam bis Build 92 manchmal direkt nach einem Update – Symcon baut dabei jede Instanz neu auf, und ein Telegramm genau in diesem Moment fand den Timer noch nicht vor. Seit Build 93 ist das abgefangen: Das Telegramm wartet und wird mit dem nächsten verarbeitet, im Debug steht „Timer noch nicht bereit“. Taucht die Meldung trotzdem auf, bitte melden.

Danke fürs Mittesten!
