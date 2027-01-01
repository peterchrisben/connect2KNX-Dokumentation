# connect2KNX – Kurzanleitung

In zehn Minuten zur ersten Lampe am KNX-Taster. Alles Weitere steht im [README](README.md), wer mittestet, liest zusätzlich [TESTEN.md](TESTEN.md).

**Die Idee:** Geräte aus Symcon werden zu KNX-Teilnehmern. Eine Lampe, ein Player oder ein Messwert aus Symcon bekommt Gruppenadressen und verhält sich am Bus wie ein echter Aktor oder Sensor. Taster, Panels und Visualisierungen bedienen ihn wie gewohnt, ohne Skripte.

![Die Idee: ein Gerät aus Symcon als KNX-Teilnehmer](docs/einstieg-idee.svg)

---

## 1. Welches Modul für was?

| Ich möchte … | Modul |
|---|---|
| eine Lampe per Taster schalten und dimmen | **connect2KNX Switch Dim Actuator** |
| eine farbige Lampe (RGB/RGBW) bedienen | **connect2KNX RGBW Actuator** |
| Warmweiß/Kaltweiß einstellen | **connect2KNX Tunable White Actuator** |
| ein ganzes Gerät verbinden (Player, Wallbox, Steckdose, Zähler …) | **connect2KNX Device** |
| genau einen Wert verbinden (Sollwert, Messwert, Hilfsvariable) | **connect2KNX Variable** |
| Szenen vom Bus in Symcon ausführen | **connect2KNX Scene** und **Scene Actuator** |
| Uhrzeit und Datum auf den Bus senden | **connect2KNX Clock** |
| Ein Hausgerät aus Home Connect anzeigen (läuft, fertig, Restzeit, Programm) | **connect2KNX Appliance** |
| Licht bei Bewegung schalten, Nachlaufzeit per App einstellen | **connect2KNX Presence** |
| Wetterdaten auf den Bus senden | **connect2KNX Weather Station** |

Alle stehen unter *Instanz hinzufügen* – einfach „connect2KNX“ ins Suchfeld tippen.

## 2. Vorbereiten

1. **Backup von Symcon machen.**
2. **Adressbuch anlegen:** Instanz **connect2KNX Address Book** hinzufügen. In der ETS: Rechtsklick auf *Gruppenadressen* → *Gruppenadressen exportieren* → Format **XML**. Die Datei im Adressbuch auswählen und **Importieren** klicken.

Das Adressbuch ist keine Pflicht, spart aber viel Tipparbeit: Überall, wo eine Gruppenadresse gefragt ist, holt der Knopf **Auswählen** sie mit Namen und Datentyp aus der Liste.

## 3. Die erste Lampe

Das Beispiel nimmt den Schalt-/Dimmaktor. Die anderen Module sind genauso aufgebaut.

![Die erste Lampe: vier Gruppenadressen zwischen Taste und Aktor](docs/einstieg-lampe.svg)

**In der ETS** braucht der Taster keinen echten Aktor. Lege für die Lampe eigene Gruppenadressen an:

| Gruppenadresse für | Datentyp | verbinden mit |
|---|---|---|
| Schalten | 1.001 | Schaltobjekt der Taste |
| Dimmen relativ | 3.007 | Dimmobjekt der Taste |
| Status EIN/AUS | 1.001 | Status-Objekt der Taste |
| Status Dimmwert | 5.001 | Wert-Status der Taste (falls vorhanden) |

Für den allerersten Versuch am besten Adressen nehmen, an denen sonst nichts hängt.

**In Symcon:**

1. *Instanz hinzufügen* → „connect2KNX“ → **connect2KNX Switch Dim Actuator**.
2. Ganz oben steht die *Anbindung an den KNX-Bus* schon auf **Direkt am KNX-Gateway**. So bleibt sie.
3. Darunter die **Lampe** auswählen: bei *Lampe Helligkeit* die Variable für die Helligkeit, bei *Lampe EIN/AUS* die Variable für EIN/AUS, falls die Lampe eine eigene hat. Zum Ausprobieren reicht auch eine einfache Integer-Variable (0–100).
4. In den Abschnitten *1 · Schalten* und *2 · Dimmen* die vier Gruppenadressen eintragen – mit **Auswählen** aus dem Adressbuch oder getippt (`1/1/10` oder `1 1 10`).
5. **Änderungen übernehmen.**

**Ausprobieren:** Taste kurz drücken – die Lampe schaltet. Taste lang drücken – die Lampe dimmt, beim Loslassen bleibt sie stehen.

## 4. Läuft es?

Jedes Formular ist gleich aufgebaut, bei allen Modulen:

![So ist jedes Formular aufgebaut](docs/einstieg-formular.svg)

- **Ganz oben im Formular** steht der Zustand („● Bereit“) und darunter das letzte empfangene und gesendete Telegramm mit Uhrzeit, Gruppenadresse und Wert.
- **Ganz unten** fasst der *Überblick* zusammen, was eingetragen ist. „Überblick – alles in Ordnung“ heißt: fertig. Fehlt etwas oder passt etwas nicht, steht es dort rot ganz oben.
- **Im Objektbaum** zeigt die Spalte *Info* die Adressen mit Pfeil: **→** vom Bus zum Gerät, **←** vom Gerät auf den Bus, **⇄** beides.

## 5. Wenn es hakt

| Was passiert | Woran es meist liegt |
|---|---|
| Der Taster braucht zwei Drücke oder schaltet „verkehrt herum“ | Die Status-Adresse ist in der ETS nicht mit der Taste verbunden. Der Taster muss den Status hören, sonst weiß er nicht, ob das Licht an ist. |
| Es kommt gar nichts an | Oben im Formular prüfen, ob unter *Telegramme* etwas empfangen wird. Wenn nicht: Gruppenadresse und Verknüpfung in der ETS prüfen. |
| Eine Adresse wird rot markiert oder der Überblick meldet einen Datentyp | Die Gruppenadresse hat in der ETS einen anderen Datentyp, als die Funktion braucht. |

Mehr dazu im README unter [Fehlersuche](README.md#fehlersuche). Der Knopf **Dokumentation** oben in jeder Instanz springt direkt zum passenden Abschnitt.

## Wie geht es weiter?

- **Ein ganzes Gerät:** [connect2KNX Device](README.md#connect2knx-device) – Instanz wählen, unter „Schnell einrichten“ anhaken, was auf den Bus soll, und die Gruppenadressen eintragen.
- **Ein einzelner Wert:** [connect2KNX Variable](README.md#connect2knx-variable).
- **Szenen:** [Szenen](README.md#szenen).
- **Zentral-Aus und Gruppen:** Die drei Aktoren, das Device und die Variable haben „Hört auch auf“ – weitere Adressen am selben Objekt, wie in der ETS.
