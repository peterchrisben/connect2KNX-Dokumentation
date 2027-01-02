# connect2KNX – Schnittstelle für Module

*Stand 02.01.2027 – Version 1. In **connect2KNX Device** umgesetzt ab Build 149 (Datentyp-Vorschlag aus der Rolle, Werteliste im Zahnrad). Noch nicht umgesetzt: die Übersicht „Geräte finden“ und der Vorschlag eines passenden Aktors (Abschnitt 4).*

Diese Beschreibung richtet sich an Entwickler von Symcon-Modulen, deren Geräte sich mit **connect2KNX Device** besonders einfach an KNX bringen lassen sollen. Wählt man im Device ein Gerät, dessen Modul die Schnittstelle anbietet, ist bei jeder Variable gleich der passende Datentyp vorgeschlagen, und bei Zuständen steht dabei, was die Zahlen bedeuten. Nur die Gruppenadressen trägt man noch selbst ein.

**Das Besondere (ab Build 243): „Schnell einrichten“.** Bei Wallboxen, Klimaanlagen, Antrieben und Musik-Playern zeigt das Device statt der Variablen gleich die Funktionen, z. B. „Laden erlaubt“, „AUF/AB, lang drücken“ oder „Titel“, je mit einem Feld für die Gruppenadresse. Das Modul nennt dafür nur die Rollen seiner Geräteart, siehe [Zuerst die Geräteart](#zuerst-die-geräteart).

**KNX-Kenntnisse braucht man dafür nicht.** Das Modul sagt nur, *was* eine Variable ist, zum Beispiel „Lautstärke“ oder „Titel“. Welcher KNX-Datentyp dazu passt, ob man per Taster dimmen kann und wie Texte aufs Display kommen, weiß connect2KNX.

Die Schnittstelle ist freiwillig. Auch ohne sie lässt sich jedes Gerät mit connect2KNX verbinden (siehe [Ohne Schnittstelle](#ohne-schnittstelle)).

**Einbauen darf sie jeder.** Eine kurze Info im Forum (Thema 145230) wäre gut, dann tragen wir das Modul als unterstützt ein (siehe [Module mit Schnittstelle](#7-module-mit-schnittstelle)).

---

## 1. Was ein Modul tun muss

Eine öffentliche Methode in der `module.php`:

```php
public function GetKNXDescription(): string
```

Symcon macht daraus `<Präfix>_GetKNXDescription($InstanceID)`. Daran erkennt connect2KNX, dass ein Modul die Schnittstelle anbietet. Ist connect2KNX nicht installiert, wird die Methode einfach nie aufgerufen, es entsteht also keine Abhängigkeit.

**Regeln für die Methode:**

- Sie **liefert nur eine Beschreibung**. Sie legt nichts an und ändert nichts.
- Sie arbeitet **schnell und ohne Netzwerk**.
- Sie beschreibt **nur Variablen, die es in dieser Instanz gerade gibt**.
- Die Variablen liegen **direkt unter der Instanz**. In Unterordnern findet connect2KNX sie nicht.
- Hat die Instanz noch nichts anzubieten, gibt sie `''` zurück. Das gilt auch kurz nach einem Symcon-Neustart, wenn dem Modul noch Angaben fehlen: lieber `''` als eine unvollständige Liste. Bei `''` bleibt in connect2KNX alles, wie es war, und es erscheint kein Hinweis.
- Die Methode gehört in **jede Instanz mit eigenen Variablen**, auch in ein Gateway, das z. B. Störung oder Verbindung anzeigt. Reine Konfiguratoren brauchen sie nicht.

**Variablen behalten, nicht löschen:** Sperrt man im Modul die Steuerung, bleibt die Variable am besten stehen und verliert nur ihre Aktion. Wird sie gelöscht und später neu angelegt, hat sie eine neue ID. connect2KNX Device findet sie ab Build 236 von selbst über den Ident wieder, der deshalb immer gleich bleiben muss. Solange sie fehlt, geht nichts auf den Bus. Das gilt fürs Sperren und Freigeben. Schaltet der Nutzer eine Funktion bewusst ganz ab, darf das Modul deren Variablen löschen.

connect2KNX ruft sie **nur auf, wenn ein Formular gebaut wird**: beim Öffnen des Device, bei der Wahl des Geräts und im Dialog beim Zahnrad. Nie zyklisch, nie beim Start, nie im laufenden Betrieb. Liefert sie nichts, etwas Unbrauchbares oder einen Fehler, behandelt connect2KNX das Gerät wie eines ohne Schnittstelle.

## 2. Aufbau der Beschreibung

```json
{
  "version": 1,
  "device": "Musik-Player",
  "variables": [
    { "ident": "Volume",  "role": "volume" },
    { "ident": "Control", "role": "playback" },
    { "ident": "Title",   "role": "title" }
  ]
}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `version` | ja | derzeit `1` |
| `device` | nein | Art des Geräts für die Übersicht, z. B. „Musik-Player“, „Steckdose“, „Klimagerät“ |
| `variables` | ja | je Variable `ident` und `role`, mehr ist nicht nötig |

**Je Variable, optional:**

| Feld | Bedeutung |
|---|---|
| `name` | Bezeichnung, wenn sie vom Variablennamen abweichen soll (wird noch nicht ausgewertet) |
| `channel` | Kanal bei Geräten mit mehreren Kanälen, z. B. „Kanal 1“ (wird noch nicht ausgewertet) |
| `unit`, `max` | Einheit und Obergrenze, falls sie nicht in der Darstellung der Variable stehen, siehe [Welche Rolle nehme ich?](#welche-rolle-nehme-ich) (ab Build 217) |
| `values` | Bedeutung der Zahlenwerte, z. B. `{"0": "Offline", "3": "Lädt"}` – bei `status`, `mode`, `playback`, `climate_mode` und `duration` und bei allen Rollen einer Geräteart, in deren Tabelle `values` steht, siehe [Werte mit Bedeutung](#werte-mit-bedeutung) |
| `modes` | was die Zahlen heißen, mit festen Wörtern: bei `climate_mode`, siehe [Betriebsart einer Klimaanlage](#betriebsart-einer-klimaanlage), und ab Build 260 bei `playback`, siehe [Musik-Player](#musik-player) |
| `bus` | Ersatzzahl für Werte, die nicht auf den Bus passen, z. B. `{"-1": 6}`, siehe [Werte, die nicht auf den Bus passen](#werte-die-nicht-auf-den-bus-passen) |

## 3. Rollen

Die Rolle sagt, was die Variable ist. Den Rest leitet connect2KNX ab:

- **Richtung:** Hat die Variable eine Aktion, ist sie vom Bus aus bedienbar, und ihr Zustand geht als Status zurück. Ohne Aktion wird sie nur gemeldet.
- **Feste Werte per Taster (Play, Pause …):** Die kommen aus `values`, bei Variablen ohne `values` aus den Optionen der Darstellung. `values` nennt immer alle Werte, auch wenn die Darstellung gerade weniger anbietet, z. B. je nach Betriebsart (ab Build 218).
- **Einheit:** Die steht im Suffix der Darstellung, z. B. W oder kW, Wh oder kWh. Sonst nennt das Modul sie in `unit`, siehe [Einheit und Obergrenze](#einheit-und-obergrenze).

### Zuerst die Geräteart

Für einige Gerätearten gibt es eigene Rollen. Sie sagen genauer, was eine Variable ist: `charge_power` ist die Ladeleistung einer Wallbox, `power` irgendeine Leistung. Nur mit den genauen Rollen kann connect2KNX das Gerät unter „Schnell einrichten“ zeigen.

| Geräteart | Tabelle |
|---|---|
| Wallbox | [Wallbox](#wallbox) |
| Klimaanlage | [Klimaanlage](#klimaanlage) |
| Fenster, Rollladen, Markise | [Fenster, Rollläden und Markisen](#fenster-rollläden-und-markisen) |
| Musik-Player | [Musik-Player](#musik-player) |
| alle anderen | nur die allgemeinen Rollen, siehe [Welche Rolle nehme ich?](#welche-rolle-nehme-ich) |

**So geht es:**

1. Die Tabelle der Geräteart durchgehen. Passt eine Variable, bekommt sie diese Rolle.
2. Alle übrigen Variablen bekommen eine allgemeine Rolle aus [Welche Rolle nehme ich?](#welche-rolle-nehme-ich). Passt eine bisherige Rolle nach der Prüfliste nicht, wird sie dabei berichtigt.
3. **Jede Rolle der Geräteart je Instanz nur einmal.** Gibt es einen Wert doppelt, z. B. die Ladeleistung in kW und in W, bekommt die Hauptvariable die genaue Rolle und die andere die allgemeine (`power`). Steht eine Rolle zweimal da, lässt „Schnell einrichten“ sie weg, statt zu raten.
4. Kein Gerät muss alles haben. Was es nicht gibt, fehlt einfach, auch im Formular.

Was im Formular steht, in welcher Reihenfolge und mit welchem Namen, legt connect2KNX fest. Die Regeln unter [Welche Rolle nehme ich?](#welche-rolle-nehme-ich) gelten auch hier: kein KNX-Datentyp, und die Rolle bleibt gleich, auch wenn die Steuerung im Modul gerade gesperrt ist. Hat die Variable keine Aktion, zeigt connect2KNX nur die Rückmeldung.

### Wallbox

*Ab Build 258.* `device` ist „Wallbox“. Hat ein Gerät mehrere Ladepunkte, bekommt am besten jeder eine eigene Instanz.

**Steuern**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `charging_allowed` | Laden erlaubt: EIN = darf laden, AUS = darf nicht | Boolean | |
| `charge_power_set` | Ladeleistung vorgeben | Zahl | Einheit W oder kW |
| `charge_current_set` | Ladestrom vorgeben | Zahl | Einheit A |
| `charge_mode` | Lademodus, z. B. nur PV, PV mit Mindestleistung, sofort | Integer | `values` |
| `phase_select` | Phasenwahl, z. B. automatisch, 1-phasig, 3-phasig | Integer | `values` |
| `soc_limit` | Ladelimit des Fahrzeugs in % | Zahl | |

**Zur Anzeige**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `vehicle_connected` | Fahrzeug verbunden: EIN = angesteckt | Boolean | |
| `charging` | Lädt gerade: EIN = es fließt Strom ins Fahrzeug | Boolean | |
| `charge_power` | aktuelle Ladeleistung | Zahl | Einheit W oder kW |
| `session_energy` | Energie des laufenden bzw. letzten Ladevorgangs | Zahl | Einheit Wh oder kWh |
| `total_energy` | Zählerstand, läuft immer weiter | Zahl | Einheit Wh oder kWh |
| `charge_status` | Zustand als Zahl, z. B. „Kein Fahrzeug“, „Lädt“, „Fehler“ | Integer | `values` |
| `active_phases` | mit wie vielen Phasen die Wallbox lädt; lädt sie gerade nicht, darf die eingestellte Phasenzahl stehen bleiben | Integer | `values`, wenn eine Zahl mehr sagt als die Anzahl, z. B. 0 = „unbekannt“ |
| `cable_locked` | Kabel verriegelt: EIN = verriegelt | Boolean | |
| `vehicle_soc` | Ladestand des Fahrzeugs in % | Zahl | |
| `fault` | Störung: EIN = Störung; nur ein Fehlercode als Zahl geht auch | Boolean oder Integer | |

**Das sollte jede Wallbox nennen, wenn sie es hat:** `charging_allowed`, `vehicle_connected`, `charging`, `charge_power`, `session_energy` und `total_energy`.

Ströme und Spannungen je Phase, Temperaturen, Seriennummer, Firmware und alles andere bekommen die allgemeinen Rollen. Hat ein Gerät eine Störung als EIN/AUS **und** einen Fehlercode, ist die Störung `fault` und der Fehlercode `number`.

```json
{
  "version": 1,
  "device": "Wallbox",
  "variables": [
    { "ident": "Allowed",   "role": "charging_allowed" },
    { "ident": "Target",    "role": "charge_power_set" },
    { "ident": "Connected", "role": "vehicle_connected" },
    { "ident": "Charging",  "role": "charging" },
    { "ident": "Power",     "role": "charge_power" },
    { "ident": "Session",   "role": "session_energy" },
    { "ident": "Meter",     "role": "total_energy" },
    { "ident": "Status",    "role": "charge_status", "values": { "0": "Kein Fahrzeug", "1": "Bereit", "2": "Lädt" } },
    { "ident": "CurrentL1", "role": "current" }
  ]
}
```

### Klimaanlage

*Ab Build 258, `climate_mode` ab Build 214.* `device` ist „Klimaanlage“. Jedes Innengerät ist eine eigene Instanz.

**Steuern**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `climate_on` | Klimaanlage ein- und ausschalten | Boolean | |
| `climate_mode` | Betriebsart: Auto, Heizen, Kühlen, Nur Lüfter, Trocknen | Integer | `values` und `modes`, siehe [Betriebsart einer Klimaanlage](#betriebsart-einer-klimaanlage) |
| `setpoint` | Solltemperatur | Zahl | Einheit °C |
| `fan_speed` | Lüfterstufe | Integer | `values` |
| `vane` | Lamellen oder Swing, wenn eine Auswahl für alle Richtungen gilt | Integer oder Boolean | bei Integer `values` |
| `vane_vertical`, `vane_horizontal` | Lamellen auf/ab und links/rechts, wenn es zwei Variablen sind | Integer oder Boolean | bei Integer `values` |
| `climate_preset` | Sonderbetrieb als eine Auswahl, z. B. aus, Eco, Turbo, Leise | Integer | `values` |
| `eco`, `boost`, `quiet` | Eco, Turbo und Leise, wenn es einzelne Schalter sind | Boolean | |

**Zur Anzeige**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `room_temperature` | Raumtemperatur, mit der die Anlage regelt | Zahl | Einheit °C |
| `climate_state` | was sie gerade tut, z. B. heizt, kühlt, taut ab, wartet | Integer | `values` |
| `outdoor_temperature` | Außentemperatur am Außengerät | Zahl | Einheit °C |
| `window_open` | Fenster offen: EIN = offen | Boolean | |
| `fault` | Störung: EIN = Störung; nur ein Fehlercode als Zahl geht auch | Boolean oder Integer | |

**Das sollte jede Klimaanlage nennen, wenn sie es hat:** `climate_on`, `climate_mode`, `setpoint`, `fan_speed`, `room_temperature` und `fault`.

Weitere Temperaturen, Luftfeuchte, Leistung, Energie, Betriebsstunden, Filter und Timer bekommen die allgemeinen Rollen.

### Musik-Player

*`mute`, `favorite`, `source` und `modes` ab Build 260.* `device` ist „Musik-Player“. Jede Zone ist eine eigene Instanz.

**Steuern**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `volume` | Lautstärke in %, 0 bis 100. Das Dimmen per Taster macht connect2KNX daraus von selbst | Zahl | |
| `playback` | Wiedergabe: Play, Pause, Stopp, nächster und voriger Titel in einer Variable | Integer | `values` und `modes`, siehe unten |
| `mute` | Stumm: EIN = stumm | Boolean | |
| `favorite` | Favorit, Preset, Sender oder Wiedergabeliste aus einer festen Liste | Integer | `values` |
| `source` | Quelle oder Eingang, z. B. TV, Line-In, Bluetooth | Integer | `values` |

**Zur Anzeige**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `title` | Titel, der gerade läuft | String | |
| `artist` | Interpret | String | |

**Das sollte jeder Player nennen, wenn er es hat:** `volume`, `playback` mit `modes`, `mute`, `title` und `artist`.

Album, Sender (als Text), Zufall, Wiederholen, Klang, Gruppenlautstärke, Position, Dauer und Sleeptimer bekommen die allgemeinen Rollen.

**Player in Gruppen:**

- **Gruppenlautstärke** ist `level`. Sie lässt sich genauso per Taster dimmen wie `volume`. Unter „Schnell einrichten“ steht sie nicht von selbst, man nimmt sie dort dazu (ab Build 262).
- **Auswahl eines Raums,** z. B. „Spielen mit“, ist `mode` mit `values`. Jeder Raum behält seine Nummer. Fällt einer weg, wird die Nummer nicht neu vergeben. Am besten hat ein Raum in allen Playern dieselbe Nummer.
- Eigene Taster gibt es für die ersten 12 Einträge einer Werteliste, nach Nummer sortiert. Alle anderen gehen als Zahl auf den Bus.

**Welche Zahl ist Play?** Jedes Modul zählt anders. In `modes` sagt es mit festen Wörtern, was seine Zahlen heißen. Damit bietet connect2KNX für jede Taste eine eigene Gruppenadresse an:

```json
{ "ident": "Playback", "role": "playback",
  "values": { "0": "Zurück",   "1": "Play", "2": "Pause", "3": "Stopp", "4": "Weiter" },
  "modes":  { "0": "previous", "1": "play", "2": "pause", "3": "stop",  "4": "next" } }
```

| Wort in `modes` | Bedeutung |
|---|---|
| `play` | Play |
| `pause` | Pause |
| `stop` | Stopp |
| `next` | nächster Titel |
| `previous` | voriger Titel |

- Nur nennen, was die Variable kann. Zahlen ohne passendes Wort bleiben in `values` und fehlen in `modes`.
- Jedes Wort nur einmal.
- Anders als bei der Klimaanlage wird hier nichts umgerechnet. Auf den Bus geht immer die Zahl des Moduls.
- Fehlt `modes`, fehlen nur die einzelnen Tasten.
- Bedeutet eine Zahl als Befehl etwas anderes als gemeldet, stehen in `values` beide Texte, z. B. „Zurück (Zustand: –)“. Das Wort in `modes` gilt für den Befehl.
- Gibt es für „nächster Titel“ eine eigene Variable ohne Zustand, ist sie ein `trigger`.

### Welche Rolle nehme ich?

*Allgemeine Rollen, für alles, was in keiner Tabelle der Geräteart steht.*

**Vier feste Regeln:**

1. **Das Modul nennt nie einen KNX-Datentyp.** Es sagt, was die Variable ist. Den Datentyp wählt connect2KNX.
2. **Die Rolle hängt nicht davon ab, ob die Variable gerade schaltbar ist.** Gibt es im Modul einen Schalter wie „Steuerung freigeben“, bleibt die Rolle in beiden Stellungen gleich. Ob die Variable bedienbar ist, erkennt connect2KNX an ihrer Aktion.
3. **Alles angeben, was das Modul anzeigt,** auch Diagnosewerte, Version und Meldungen. Was davon auf den Bus geht, entscheidet der Nutzer in connect2KNX.
4. **Weglassen nur drei Dinge:**
   - Zeitpunkte mit Datum, die als Zahl gespeichert sind (Unix-Zeit, z. B. „Letzte Daten“). Dafür gibt es keine Rolle.
   - Texte mit HTML-Inhalt. Auch dafür gibt es keine Rolle.
   - Stillgelegte Variablen, die noch da sind, aber vom Modul keine Werte mehr bekommen, z. B. nach einem Wechsel des Gerätetyps.

   Eine Uhrzeit als Einstellung, z. B. Minuten seit Mitternacht, ist eine `number` ohne `unit`. Auf den Bus geht die Zahl, wie sie im Modul steht.

**Erst nach dem Typ der Variable schauen, dann von oben nach unten lesen. Die erste passende Zeile gilt.**

**Variable ist Wahr/Falsch (Boolean)**

| Die Variable ist … | Angabe im Modul |
|---|---|
| Stopp eines Antriebs (Fenster, Rollladen, Markise), bei dem jeder Wert anhält | `stop` |
| Fahrbefehl eines Antriebs: AUS = AUF / öffnen / einfahren, EIN = AB / schließen / ausfahren | `up_down` |
| Auslöser ohne eigenen Zustand, z. B. „nächster Titel“ | `trigger` |
| EIN/AUS, das man grundsätzlich schalten kann | `switch` |
| Ja/Nein, das nur gemeldet wird | `state` |

**Variable ist Text (String)**

| Die Variable ist … | Angabe im Modul |
|---|---|
| Titel, Interpret, Album oder Sender | `title`, `artist`, `album`, `station` |
| jeder andere Text, auch Schaltzeiten, Modell, Version, IP-Adresse oder eine Auswahl, die als Text gespeichert ist | `text` |

**Variable ist eine Zahl (Integer oder Float)**

| Die Variable ist … | Angabe im Modul |
|---|---|
| Betriebsart einer Klimaanlage (Integer) | `climate_mode` mit `values` und `modes` |
| Play/Pause/Stopp | `playback` mit `values` und `modes`, siehe [Musik-Player](#musik-player) |
| Szenennummer (Integer) | `scene` |
| Farbe (Integer, 0xRRGGBB) | `color` |
| Farbtemperatur von Licht | `color_temperature` |
| Zähler, der nur hochzählt: Starts, Tassen, **auch Betriebszeiten**; auch, wenn er jeden Tag wieder bei 0 beginnt | `counter`, bei Zeiten mit `unit` |
| Dauer oder Timer, bei dem die Zahl selbst die Zeit ist, auch mit festen Auswahlwerten (30 = „30 min“, 60 = „1 h“) | `duration` mit `unit`; nimmt das Gerät nur bestimmte Werte an, auch mit `values` |
| andere Auswahl aus einer festen Liste, die man grundsätzlich ändern kann, auch wenn im Text Zeiten stehen (2 = „3 × 3 min“) | `mode` mit `values` |
| Zustand, der nur gemeldet wird und bei dem das Modul die Bedeutung der Zahlen kennt, auch wenn es nur einen Teil kennt | `status` mit `values` |
| °C, das man grundsätzlich vorgeben kann | `setpoint` |
| °C, das gemessen wird | `temperature` |
| W, kW | `power` |
| Wh, kWh | `energy` |
| A, mA | `current` |
| V, mV | `voltage` |
| lx | `illuminance` |
| % Luftfeuchte | `humidity` |
| % Akku | `battery` |
| % Helligkeit einer Lampe | `brightness` |
| % Weißkanal einer Lampe | `white`, `white_cold`, `white_warm` |
| % Lautstärke | `volume` |
| % Position eines Antriebs, bei dem 0 % = offen (oben, eingefahren) und 100 % = zu (unten, ausgefahren) ist | `position` |
| % Öffnung eines Antriebs, bei dem 0 % = zu und 100 % = ganz offen ist, z. B. ein Dachfenster | `opening` |
| jeder andere Prozentwert, auch bis 255 % | `level`, über 100 % mit `max` |
| jede andere Zahl oder Einheit: K, bar, Hz, Drehzahl, dBm, Fehlercode, Kosten, auch MWh oder °F, Uhrzeiten und Versionen als Zahl und Zustände, bei denen das Modul keine einzige Bedeutung kennt | `number` |

### Fenster, Rollläden und Markisen

*`slat_position`, `slat_opening`, `shading`, `automatic`, `moving` und `closed` ab Build 261.* `device` ist die Art des Antriebs, z. B. „Rollladen“, „Jalousie“, „Markise“, „Dachfenster“ oder „Garagentor“. Jeder Antrieb ist eine eigene Instanz.

**Steuern**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `up_down` | Fahrbefehl: AUS = AUF, EIN = AB | Boolean | |
| `stop` | Stopp, jeder Wert hält an | Boolean | |
| `position` oder `opening` | Position in %, die Rolle richtet sich nach der Zählweise: `position` bei 0 % = offen, `opening` bei 0 % = zu | Zahl | |
| `slat_position` oder `slat_opening` | Neigung der Lamellen in %: `slat_position` bei 0 % = offen, `slat_opening` bei 0 % = zu | Zahl | |
| `shading` | Beschattung ein- und ausschalten | Boolean | |
| `automatic` | Automatik ein- und ausschalten, wenn ein Schalter für alles gilt | Boolean | |

**Zur Anzeige**

| Rolle | Was ist das? | Typ | dazu angeben |
|---|---|---|---|
| `moving` | Fährt gerade: EIN = fährt. Oder als Zahl mit Richtung, z. B. steht, hoch, runter | Boolean oder Integer | bei Integer `values` |
| `closed` | Geschlossen: EIN = ganz zu, z. B. beim Garagentor | Boolean | |
| `fault` | Störung: EIN = Störung; nur ein Fehlercode als Zahl geht auch | Boolean oder Integer | |

**Das sollte jeder Antrieb nennen, wenn er es hat:** `up_down`, `stop` und `position` oder `opening`.

Gibt es die Automatik getrennt für hoch und runter, sind das zwei `switch`. Verzögerungen, Grund der letzten Fahrt, Wind und Regen bekommen die allgemeinen Rollen.

Bei KNX zählt die Position eines Rollladens 0 % = offen und 100 % = geschlossen. Module zählen mal so, mal umgekehrt. Das Modul rechnet nichts um, es nennt nur die Rolle, die zu seiner Zählweise passt:

- **`position`:** 0 % = offen. Der Wert geht unverändert auf den Bus.
- **`opening`** (ab Build 228): 0 % = zu. connect2KNX dreht den Wert auf dem Bus um, aus 30 % Öffnung werden 70 %, damit er zum Auf/Ab-Taster passt. Dasselbe gilt für `slat_position` und `slat_opening`. Der Nutzer kann im Zahnrad auf „unverändert“ umstellen. Die Rolle passt auch für einen Rollladen, der im Modul so zählt.
- **`up_down`** (ab Build 228): Fahrbefehl als Boolean. **AUS = AUF, EIN = AB**, beim Fenster AUS = öffnen, EIN = schließen. Die Variable darf auch Fahrten melden, die woanders ausgelöst wurden. Auf den Bus geht das nur, wenn sich die Richtung ändert: Zweimal hintereinander „ab“ ergibt ein Telegramm. Das Modul darf den gleichen Wert trotzdem neu schreiben, es schadet nicht.
- **`stop`** (ab Build 228): Stopp als Boolean. **Jeder Wert hält an**, auch AUS und auch derselbe Wert noch einmal. connect2KNX schlägt vor, dass er nur vom Bus zum Gerät geht, damit ein Halt an diesem Antrieb keine anderen anhält. Er wird nie abgefragt und beim Start nie gesendet. Schreibt das Modul die Variable selbst, z. B. wenn der Antrieb vor dem Ziel anhält, wird das übergangen. Nur wenn der Nutzer die Richtung im Zahnrad umstellt, geht es bei einer Änderung auf den Bus.
- **Eine Variable für alles**, z. B. 0 = Auf, 1 = Stopp, 2 = Ab, ist ein `mode` mit `values`.

```json
{ "ident": "Opening", "role": "opening" },
{ "ident": "Drive",   "role": "up_down" },
{ "ident": "Stop",    "role": "stop" }
```

### Einheit und Obergrenze

connect2KNX liest beides aus der Darstellung der Variable (Suffix und Maximum). Steht es dort nicht oder anders geschrieben, gibt das Modul es an. Die Angabe des Moduls geht vor.

| Feld | Wann nötig | Beispiel |
|---|---|---|
| `unit` | bei `duration` und bei `counter` für Betriebszeiten immer angeben; bei `power`, `energy`, `current`, `voltage`, `temperature` und `setpoint`, wenn die Darstellung keine Einheit hat. Bei allen anderen Rollen nicht nötig, dort steht die Einheit schon mit der Rolle fest, z. B. % bei `position`, `opening` oder `brightness`. Bei `number` weglassen, auch bei Uhrzeiten | `{ "ident": "OffTimer", "role": "duration", "unit": "min" }` |
| `max` | ein Prozentwert geht über 100, höchstens bis 255 | `{ "ident": "PowerLimit", "role": "level", "unit": "%", "max": 254 }` |

**Die Einheit muss genau so geschrieben sein:** `s`, `min`, `h`, `W`, `kW`, `Wh`, `kWh`, `A`, `mA`, `V`, `mV`, `%`. Dazu kennt connect2KNX ab Build 218 `ms`, `MWh`, `°C`, `°F` und übliche deutsche und englische Schreibweisen wie „Minuten“ oder „hours“. Leerzeichen im Suffix („ %“) stören nicht. Andere Sprachen rechnet das Modul in `unit` um. Eine unbekannte Einheit wird nicht geraten, dann wählt der Nutzer den Datentyp.

**Zeiten:** Bei `duration` gehen höchstens 65535 auf den Bus, in Minuten sind das 45 Tage. Was immer weiter zählt, z. B. die Betriebszeit einer Heizung, ist deshalb ein `counter` mit 4 Byte. Auf den Bus geht jeweils die ganze Zahl.

**Schalten und Bedienen**

| Rolle | Was ist das? | connect2KNX macht daraus |
|---|---|---|
| `switch` | EIN/AUS | Schalten (1.001) |
| `trigger` | Auslöser ohne Zustand, z. B. „nächster Titel“ | Auslöser (1.017) |
| `brightness` | Helligkeit in % | Prozent (5.001), per Taster dimmbar |
| `volume` | Lautstärke in % | Prozent (5.001), per Taster lauter/leiser |
| `position` | Position in %, z. B. Rollladen (100 % = geschlossen) | Prozent (5.001) |
| `opening` | Öffnung in %, z. B. Dachfenster (100 % = ganz offen), ab Build 228 | Prozent (5.001), auf dem Bus umgedreht (0 % = offen), umstellbar |
| `up_down` | Fahrbefehl: AUS = AUF, EIN = AB, ab Build 228 | Auf/Ab (1.008) |
| `stop` | Stopp, jeder Wert hält an, ab Build 228 | Schritt (1.007), nur vom Bus zum Gerät |
| `level` | sonstiger Prozentwert | Prozent (5.001), über 100 % (5.004) |
| `setpoint` | Solltemperatur | Temperatur (9.001) |
| `playback` | Play/Pause/Stopp | feste Werte je Option, Status als Zählwert |
| `mode` | änderbare Auswahl, z. B. Phasenwahl, Lüfterstufe, Heizprogramm | feste Werte je Option, Status als Zählwert (5.010) |
| `climate_mode` | Betriebsart einer Klimaanlage: Auto, Heizen, Kühlen, Nur Lüfter, Trocknen (ab Build 214) | KNX-Betriebsart (20.105), umstellbar auf Zählwert (5.010) |
| `scene` | Szenennummer | Szene (17.001) |

**Licht und Farbe**

| Rolle | Was ist das? | connect2KNX macht daraus |
|---|---|---|
| `color` | Farbe (Symcon-Farbvariable, 0xRRGGBB) | RGB (232.600) bzw. zusammen mit `white` RGBW (251.600) |
| `white` | Weißkanal in % | W-Anteil von RGBW |
| `color_temperature` | Farbtemperatur | 7.600 Kelvin; Kelvin, Mired oder % je nach Darstellung |
| `white_cold` / `white_warm` | Kaltweiß- / Warmweiß-Kanal in % | Tunable White aus zwei Kanälen |

**Messwerte**

| Rolle | Was ist das? | connect2KNX macht daraus |
|---|---|---|
| `temperature` | Temperatur | 9.001 |
| `humidity` | Luftfeuchte | 9.007 |
| `illuminance` | Helligkeit in lx | 9.004 |
| `power` | Leistung | 14.056 (W) bzw. 9.024 (kW), je nach Suffix |
| `energy` | Energie, Zählerstand | 13.010 (Wh) bzw. 13.013 (kWh), je nach Suffix |
| `current` / `voltage` | Strom / Spannung | 14.019 / 14.027 |
| `battery` | Akku in % | Prozent (5.001) |
| `counter` | Zähler, nur positiv, auch fortlaufende Betriebszeiten | 12.001; mit Zeit 12.100 (s), 12.101 (min), 12.102 (h), ab Build 218 |
| `duration` | Dauer, Timer (ab Build 217) | 7.002 (ms), 7.005 (s), 7.006 (min) bzw. 7.007 (h) |
| `number` | sonstige Zahl | nach der Einheit, z. B. Hz oder K (9.002), sonst 14.000 (Kommazahl) bzw. 13.001 (Ganzzahl) |
| `state` | Zustand Wahr/Falsch, z. B. Kontakt, Bewegung, „Fahrzeug verbunden“ | 1.002 |
| `status` | Zustand als Zahl, nur gemeldet – z. B. Betriebszustand „Bereit / Lädt / Störung“ | Zählwert (5.010); die Bedeutung der Zahlen kommt aus `values` |

**Energie in kWh:** KNX kennt kWh nur als ganze Zahl (13.013) – so melden es auch KNX-Energiezähler. Aus 0,97 kWh wird auf dem Bus 0, ab 1,0 eine 1. Das ist kein Fehler des Moduls, und es muss dafür nichts tun. Wer Nachkommastellen auf dem Bus braucht, wählt in connect2KNX im Zahnrad statt 13.013 eine Kommazahl (14.x); die Einheit stellt man dann am Anzeigegerät ein.

**Texte**

| Rolle | Was ist das? | connect2KNX macht daraus |
|---|---|---|
| `title`, `artist`, `album`, `station` | Medien-Infos | Text mit Umlauten (16.001), fürs Display aufbereitet |
| `text` | sonstiger Text | Text (16.001) |

Eine unbekannte Rolle behandelt connect2KNX so, als gäbe es keine Beschreibung: Für diese Variable gilt dann der Vorschlag aus der Darstellung. Die Liste der Rollen kann wachsen. Neue Rollen schaden älteren connect2KNX-Versionen nicht.

### Werte mit Bedeutung

Ein Zustand wie „Lädt“ oder „Störung“ geht als Zahl auf den Bus. Was die 3 oder die 7 bedeutet, legt jedes Modul selbst fest – zwei Module für die gleiche Art Gerät zählen meist verschieden. Der Bus und das Bedienpanel wissen das nicht; dort ordnet man den Zahlen wieder Texte zu. Damit man dafür nicht im Modul oder Handbuch suchen muss, kann das Modul die Liste mitgeben:

```json
{ "ident": "Status", "role": "status",
  "values": { "0": "Kein Fahrzeug", "1": "Bereit", "2": "Lädt", "3": "Störung" } }
```

- **Ein Wert für „nichts gewählt“ gehört dazu,** z. B. 0 = „–“, wenn das Modul ihn meldet. Als Befehl darf das Modul ihn übergehen.
- **Nicht jede Zahl muss einen Text haben.** Kennt das Modul nur einen Teil, nennt es diesen. Alle anderen Zahlen von 0 bis 255 gehen trotzdem auf den Bus, nur ohne Erklärung im Zahnrad.
- `values` gehört zu `status`, `mode` und `climate_mode` und zu den Rollen einer Geräteart, in deren Tabelle es steht, z. B. `charge_status` oder `fan_speed`. Bei `playback` ist es freiwillig (ab Build 225), bei `duration` nur nötig, wenn das Gerät bestimmte Werte verlangt. Fehlt es, funktioniert alles, aber niemand sieht, was die Zahlen heißen.
- connect2KNX zeigt die Liste im Zahnrad der Zeile zum Nachlesen und Abschreiben („0 = Kein Fahrzeug · 1 = Bereit …“). Sie kommt bei jedem Einlesen frisch vom Modul und stimmt deshalb auch nach einer Erweiterung.
- Am besten liefert das Modul dieselbe Liste, aus der es auch die Darstellung der Variable baut – dann gibt es nur eine Quelle.
- Unterschied `mode` / `status`: `mode` kann man am Gerät grundsätzlich ändern, auch wenn die Steuerung im Modul gerade nicht freigegeben ist. `status` meldet immer nur.

### Betriebsart einer Klimaanlage

Jedes Modul zählt seine Betriebsarten anders, KNX hat dafür feste Zahlen. Mit `climate_mode` sagt das Modul in `modes`, was seine Zahlen heißen, und connect2KNX übersetzt in beide Richtungen. KNX-Zahlen braucht das Modul nicht zu kennen:

```json
{ "ident": "Mode", "role": "climate_mode",
  "values": { "1": "Heizen", "2": "Kühlen", "3": "Auto", "4": "Nur Lüfter", "5": "Trocknen" },
  "modes":  { "1": "heat",   "2": "cool",   "3": "auto", "4": "fan",        "5": "dry" } }
```

| Wort in `modes` | Bedeutung | auf dem Bus (20.105) |
|---|---|---|
| `auto` | Auto | 0 |
| `heat` | Heizen | 1 |
| `cool` | Kühlen | 3 |
| `fan` | Nur Lüfter | 9 |
| `dry` | Trocknen | 14 |

- Nur nennen, was das Gerät kann. Im Zahnrad steht auch nur das.
- Eine Betriebsart ohne passendes Wort bleibt in `values` und fehlt in `modes`. Sie geht dann nur mit 5.010 auf den Bus, mit 20.105 wird sie nicht gesendet.
- Haben zwei Zahlen dasselbe Wort, gehen beide mit derselben KNX-Zahl hinaus. Vom Bus her gilt dann die kleinere.
- AUS gehört nicht hierher: Ein- und Ausschalten ist eine eigene Variable mit der Rolle `climate_on` (ab Build 258, vorher `switch`).
- Im Zahnrad kann man auf 5.010 umstellen, dann gehen die Zahlen des Moduls unverändert auf den Bus.
- Fehlt `modes`, gilt 5.010. Eine ältere connect2KNX-Version kennt die Rolle nicht und nimmt den Vorschlag aus der Darstellung.

### Werte, die nicht auf den Bus passen

Eine Auswahl geht als Zahl von 0 bis 255 auf den Bus (5.010). Zählt ein Modul mit einer −1 oder über 255, **muss** es in `bus` eine freie Zahl dafür nennen, sonst wird dieser Wert nicht gesendet (bis Build 217 kam eine falsche Zahl an). Am Modul selbst ändert sich nichts:

```json
{ "ident": "Fan", "role": "mode",
  "values": { "-1": "Nacht (leise)", "0": "Auto", "1": "Stufe 1", "2": "Stufe 2" },
  "bus": { "-1": 6 } }
```

- connect2KNX setzt die Zahl in beide Richtungen um, und das Zahnrad sagt, was wofür steht.
- Die Ersatzzahl muss zwischen 0 und 255 liegen und darf bei `values` nicht vorkommen, sonst wird sie übergangen.
- Nur für Werte, die sonst nicht gingen. Alle anderen gehen unverändert auf den Bus.

## 4. Welches connect2KNX-Gerät passt? (geplant)

Aus den Rollen soll connect2KNX auch erkennen, **womit** ein Gerät am besten verbunden wird, und das passende vorschlagen. Das ist noch nicht gebaut:

| Rollen des Geräts | Vorschlag |
|---|---|
| `switch` + `brightness` | **connect2KNX Switch Dim Actuator**: verhält sich am Bus wie ein echter Dimmaktor |
| dazu `color` (und ggf. `white`) | **connect2KNX RGBW Actuator**: Farbe, Helligkeit und Dimmen wie ein KNX-RGBW-Aktor |
| dazu `color_temperature` bzw. `white_cold` + `white_warm` | **connect2KNX Tunable White Actuator** |
| alles andere, auch Fenster, Rollläden und Markisen | **connect2KNX Device**: Variable für Variable |

Die Aktoren tragen die Variablen der Lampe (Schalten, Helligkeit, Farbe, Farbtemperatur) dabei selbst ein. So wird zum Beispiel jeder RGBW-Controller, der in Symcon ein Modul hat, am Bus zu einem vollwertigen KNX-RGBW-Aktor.

## 5. Was connect2KNX daraus macht

Umgesetzt in connect2KNX Device (ab Build 149):

- **Datentyp-Vorschlag aus der Rolle** – für neue Zeilen und für Zeilen, die noch keinen Datentyp und keine Gruppenadresse haben. Ohne Rolle, bei unbekannter Rolle oder wenn der Datentyp der Rolle nicht zum Typ der Variable passt, gilt wie bisher der Vorschlag aus der Darstellung.
- **Ein Datentyp an einer benutzten Gruppenadresse wird nie geändert** – auch dann nicht, wenn die Rolle etwas anderes sagt.
- **Werteliste im Zahnrad:** Bei jeder Rolle mit `values` steht unter dem Datentyp, was die Zahlen bedeuten – immer mit den Zahlen, die beim gewählten Datentyp auf den Bus gehen.
- **Übersetzen (ab Build 214):** `modes` und `bus` merkt sich das Device je Zeile, sobald das Formular geöffnet und übernommen wird. Im laufenden Betrieb wird das Modul nicht gefragt.
- **„Schnell einrichten“ (ab Build 243):** Funktionen mit Adressfeld über der Liste. Benutzt werden dafür die Rollen aus [Zuerst die Geräteart](#zuerst-die-geräteart), bei Wallboxen und Klimaanlagen ab Build 258, beim Musik-Player erweitert ab Build 260, bei Antrieben ab Build 261. Jede dieser Rollen darf im Gerät nur einmal vorkommen, sonst lässt connect2KNX die Funktion weg, statt zu raten. Ab Build 262 kann man jede weitere Variable selbst dazunehmen und die Auswahl als Standard speichern. Die Rollen bestimmen, was von selbst da steht.
- **Spalte „wofür“ (ab Build 243):** sagt bei jeder Variable mit Rolle, was man am Bus damit macht, z. B. „Taster Stopp“ oder „Anzeige“.
- **Hinweis oben im Formular:** ein Block mit dem Symbol der Schnittstelle, dem Namen des Geräts und dem Satz „connect2KNX-Schnittstelle erkannt und genutzt.“ – dazu das Symbol klein ganz vorn in der ersten Zeile des Formulars.
- **Richtung** wie bisher: mit Aktion bedienbar, ohne Aktion nur gemeldet.
- **Gruppenadressen bleiben leer,** Zeilen werden nicht von selbst aktiviert. Alles ist nur ein Vorschlag und im Zahnrad änderbar.

Noch nicht ausgewertet werden `name` und `channel`, das Dimmen per Taster nach Rolle und die Aufbereitung der Medien-Texte nach Rolle.

## 6. Beispiel

```php
public function GetKNXDescription(): string
{
    $roles = ['Volume' => 'volume', 'Control' => 'playback', 'Title' => 'title', 'Artist' => 'artist', 'Mute' => 'mute'];
    $variables = [];
    foreach ($roles as $ident => $role) {
        if (@IPS_GetObjectIDByIdent($ident, $this->InstanceID) !== false) {   // nur vorhandene Variablen
            $variables[] = ['ident' => $ident, 'role' => $role];
        }
    }
    return $variables === [] ? '' : json_encode(['version' => 1, 'device' => 'Musik-Player', 'variables' => $variables]);
}
```

### Prüfliste für ein Modul

Damit lässt sich jedes Modul prüfen, ein neues genauso wie eines, das die Schnittstelle schon hat. Jede Antwort muss „ja“ sein:

1. Sind alle Variablen des Moduls genannt, auch die eines Gateways, außer Zeitpunkten mit Datum, HTML-Inhalten und stillgelegten Variablen?
2. Hat jede Variable die Rolle aus der ersten passenden Zeile unter [Welche Rolle nehme ich?](#welche-rolle-nehme-ich)?
3. Ist nirgends ein KNX-Datentyp angegeben? Das frühere Feld `dpt` entfällt.
4. Bleibt die Rolle gleich, wenn man die Steuerung im Modul freigibt oder sperrt?
5. Haben `mode`, `status` und `climate_mode` ihre `values`, ebenso die Rollen der Geräteart, in deren Tabelle `values` steht, und `climate_mode` und `playback` auch `modes`?
6. Liegen alle Zahlen bei Auswahlen und Zuständen mit `values` zwischen 0 und 255, oder steht eine Ersatzzahl in `bus`?
7. Haben alle Dauern und Betriebszeiten ein `unit` in der richtigen Schreibweise, und sind fortlaufende Betriebszeiten ein `counter`?
8. Haben Prozentwerte über 100 ein `max`?
9. Passt bei Antrieben die Zählweise: `position` nur bei 0 % = offen, `opening` nur bei 0 % = zu, `up_down` nur bei EIN = AB / schließen?
10. Liegen die Variablen direkt unter der Instanz, und fehlen in der Ausgabe alle, die es gerade nicht gibt?
11. Gibt es für die Geräteart eine Tabelle unter [Zuerst die Geräteart](#zuerst-die-geräteart)? Dann: Sind deren Rollen benutzt, jede höchstens einmal?

## 7. Module mit Schnittstelle

Diese Module bieten `GetKNXDescription` an. Die Liste wird mit jedem Modul ergänzt, das dazukommt.

| Modul | Geräteart (`device`) | Schnittstelle | Rollen |
|---|---|---|---|
| Easee Wallbox | Wallbox | Version 1, Wallbox-Rollen ab Build 36 | `charging_allowed`, `charge_power_set`, `phase_select`, `vehicle_connected`, `charging`, `charge_power`, `session_energy`, `total_energy`, `charge_status`, `active_phases`, `cable_locked`, dazu `switch`, `power`, `current`, `voltage`, `status`, `state`, `number` – Wertelisten bei Status, Phasenwahl, Strombegrenzung und Phasenmodus |
| Easee Equalizer | Stromzähler | Version 1 | `power`, `energy` |
| Alfen Wallbox | Wallbox | Version 1, Wallbox-Rollen ab Build 8 | `charging_allowed`, `charge_power_set`, `charge_current_set`, `phase_select`, `vehicle_connected`, `charging`, `charge_power`, `session_energy`, `total_energy`, `charge_status`, `active_phases`, dazu `current`, `voltage`, `energy`, `temperature`, `duration`, `state`, `text` – Wertelisten bei Status, Phasenwahl und Phasen |
| EMS-ESP Gateway | Heizungs-Gateway | Version 1, ab Build 27 | `state`, `text`, `counter` |
| EMS-ESP (Bereiche) | Wärmepumpe, Heizkessel, Heizkreis, Warmwasser, Solaranlage … | Version 1, ab Build 26, `duration` ab Build 27 | `switch`, `mode`, `setpoint`, `temperature`, `humidity`, `power`, `energy`, `current`, `voltage`, `level`, `counter`, `duration`, `status`, `state`, `number`, `text` – Wertelisten bei Betriebsarten und Zuständen |
| Samsung Klima | Klimaanlage | Version 1, ab Build 4, `duration` ab Build 6, Klima-Rollen ab Build 12 | `climate_on`, `climate_mode`, `setpoint`, `fan_speed`, `vane`, `climate_preset`, `room_temperature`, `climate_state`, `outdoor_temperature`, `window_open`, `fault`, dazu `switch`, `duration`, `temperature`, `humidity`, `power`, `energy`, `current`, `voltage`, `status`, `state`, `number`, `text` – Wertelisten bei Betriebsart, Lüfterstufe, Lamellen, Voreinstellung und Zuständen |
| BluConnector Zone | Musik-Player | Version 1, ab Build 1, `duration` ab Build 2, Player-Rollen ab Build 3 | `playback` mit `modes`, `volume`, `mute`, `favorite`, `source`, `switch`, `mode`, `title`, `artist`, `album`, `text`, `duration`, `state` – Wertelisten bei Wiedergabe, Preset, Eingang und Wiederholen |
| Push 4 Sonos Player | Musik-Player | Version 1, ab Build 8 | `playback` mit `modes`, `volume`, `mute`, `title`, `artist`, `album`, `station`, `switch`, `mode`, `level`, `status`, `text`, `battery`, `state` – Wertelisten bei Wiedergabe, Wiederholen, Raum dazuholen, Spielen mit und Gruppenrolle |
| SYMVelux Gerät | Dachfenster, Markise, Rollladen, Rollo, Raffstore, Garagentor … (Typ aus dem KLF 200) | Version 1, ab Build 13 | `opening`, `position`, `mode`, `up_down`, `stop`, `status`, `state`, `text` – Wertelisten bei Steuerung und letzter Auslösung |
| SYMVelux Gateway | KLF 200 | Version 1, ab Build 13 | `state`, `text`, `number` |
| SYMROLL Rollladen | Rollladen | Version 1, ab Build 8, Antriebsrollen ab Build 11 | `up_down`, `stop`, `position`, `moving`, `shading`, dazu `mode`, `switch`, `duration`, `status`, `text` – Wertelisten bei Steuerung, Bewegung und Fenster/Tür |
| SYMROLL Gruppe | Rollladen-Gruppe | Version 1, ab Build 8, Antriebsrollen ab Build 11 | `up_down`, `stop`, `position`, `shading`, dazu `mode`, `switch` – Werteliste bei Befehl |
| SYMROLL Zentrale | Rollladen-Zentrale | Version 1, ab Build 8 | `mode`, `switch`, `status`, `state`, `number` – Wertelisten bei Betriebsmodus und Tageszeit |

Wer die Schnittstelle in sein Modul einbaut, meldet sich gern im Forum (Thema 145230), dann kommt das Modul in die Liste – und erfährt, wenn sich an der Schnittstelle etwas ändert.

**Ändert ein Modul später seine Angaben** (andere Rolle, andere Einheit, Variable nicht mehr genannt), bemerkt connect2KNX Device das beim Öffnen seines Formulars (ab Build 172). Zeilen mit Gruppenadresse bleiben, wie sie sind, und bekommen einen Hinweis im Überblick und im Zahnrad, wenn der eingetragene Datentyp nicht mehr passt. Zeilen ohne Gruppenadresse übernehmen den neuen Vorschlag. Eine geänderte Rolle bricht beim Nutzer also nichts, gehört aber ins Changelog des Moduls.

## 8. Änderungen an der Schnittstelle

**So wird geändert:**

- **Neue Rollen und neue freiwillige Felder brechen nichts.** Die Version bleibt gleich. Ein Modul, das sie nicht kennt oder nicht liefert, arbeitet unverändert weiter; ein älteres connect2KNX übergeht, was es nicht kennt.
- **Ändert sich die Bedeutung einer Rolle oder ein Pflichtfeld, wird die Version erhöht.** connect2KNX versteht dann weiter auch die ältere Version, bis alle Module aus der Liste in Abschnitt 7 nachgezogen sind.
- Jede Änderung steht hier mit Datum, und die Module aus Abschnitt 7 werden einzeln angepasst, bevor die Änderung als abgeschlossen gilt.

| Datum | Version | Änderung |
|---|---|---|
| 16.12.2026 | 1 | erster Entwurf: Methode `GetKNXDescription`, Rollen |
| 21.12.2026 | 1 | Rolle `status` und Feld `values` (Bedeutung der Zahlenwerte); in connect2KNX Device ausgewertet ab Build 149 |
| 23.12.2026 | 1 | Klarstellung zu `energy`: kWh gehen nach KNX-Standard als ganze Zahl auf den Bus (13.013). Keine Änderung an der Schnittstelle, kein Modul muss etwas anpassen. |
| 24.12.2026 | 1 | connect2KNX Device (Build 172) merkt sich je Zeile die Angabe des Geräts und weist darauf hin, wenn sie sich ändert. Keine Änderung an der Schnittstelle, kein Modul muss etwas anpassen. |
| 27.12.2026 | 1 | Neue Rolle `climate_mode` mit dem Feld `modes` (Betriebsart einer Klimaanlage, 20.105) und neues Feld `bus` (Ersatzzahl für Werte wie −1), ab Build 214. Kein vorhandenes Modul muss etwas anpassen. |
| 27.12.2026 | 1 | Neuer Abschnitt „Welche Rolle nehme ich?“ mit Regeln und Tabelle. Keine Änderung an der Schnittstelle, kein Modul muss etwas anpassen. |
| 27.12.2026 | 1 | Neue Rolle `duration`, neue Felder `unit` und `max`, `level` auch über 100 %, ab Build 217. Das Feld `dpt` ist nicht mehr nötig und steht nicht mehr in der Beschreibung. Module, die es schon angeben, laufen unverändert weiter. |
| 27.12.2026 | 1 | Beschreibung vervollständigt: Rollentabelle nach Variablentyp, Schreibweise der Einheiten, fortlaufende Betriebszeiten als `counter`, neue Prüfliste, Rückfragen aus den ersten Prüfungen eingearbeitet. Keine Änderung an der Schnittstelle. Vorhandene Module bitte einmal mit der Prüfliste durchgehen. |
| 28.12.2026 | 1 | connect2KNX Build 218: `values` auch bei `duration` und als Quelle der festen Werte per Taster, mehr Schreibweisen bei `unit`, `counter` mit Zeit-Einheit wird 12.100 bis 12.102, `max` reicht bei `level` ohne `unit`. Kein vorhandenes Modul muss etwas anpassen. |
| 28.12.2026 | 1 | connect2KNX Build 225: `values` auch bei `playback`. Kein vorhandenes Modul muss etwas anpassen. |
| 29.12.2026 | 1 | Neue Rollen `opening`, `up_down` und `stop` für Fenster, Rollläden und Markisen, ab Build 228. Kein vorhandenes Modul muss etwas anpassen. |
| 29.12.2026 | 1 | Klarstellungen nach der Prüfung eines Moduls für Fenster und Rollläden: wann `unit` nötig ist, `values` nur zum Teil bekannt, gleicher Wert bei `up_down`, `stop` vom Modul geschrieben, abgeschaltete Funktionen, stillgelegte Variablen. Keine Änderung an der Schnittstelle. |
| 30.12.2026 | 1 | connect2KNX Build 243: „Schnell einrichten“ für Antriebe und Musik-Player und die Spalte „wofür“, beides aus den vorhandenen Rollen. Keine Änderung an der Schnittstelle, kein Modul muss etwas anpassen. |
| 31.12.2026 | 1 | Eigene Rollen für Wallboxen und Klimaanlagen und die gemeinsame Rolle `fault`, ab Build 258. Neuer Abschnitt „Zuerst die Geräteart“ mit einer Tabelle je Geräteart. Kein vorhandenes Modul muss etwas anpassen. Wallboxen und Klimaanlagen erscheinen unter „Schnell einrichten“ aber erst mit den neuen Rollen. Datentypen und Gruppenadressen beim Nutzer bleiben dabei, wie sie sind. |
| 31.12.2026 | 1 | Musik-Player: neue Rollen `mute`, `favorite` und `source`, Feld `modes` auch bei `playback` (welche Zahl ist Play), ab Build 260. Klargestellt: `values` bei den Rollen einer Geräteart, Bedeutung von `active_phases`. Kein vorhandenes Modul muss etwas anpassen. Musik-Player zeigen die einzelnen Tasten, Stumm, Favorit und Quelle erst mit den neuen Angaben. |
| 01.01.2027 | 1 | Antriebe: neue Rollen `slat_position`, `slat_opening`, `shading`, `automatic`, `moving` und `closed`, ab Build 261. Klargestellt: Wert für „nichts gewählt“, Zahlen mit zwei Bedeutungen bei `playback`. Kein vorhandenes Modul muss etwas anpassen. |
| 02.01.2027 | 1 | Push 4 Sonos in die Liste aufgenommen. Klargestellt: Gruppenlautstärke und Auswahl eines Raums bei Playern, eigene Taster für die ersten 12 Einträge einer Werteliste. Keine Änderung an der Schnittstelle, kein Modul muss etwas anpassen. |

## Ohne Schnittstelle

Auch ohne `GetKNXDescription` macht connect2KNX einen Vorschlag, und zwar anhand der **Darstellung** der Variable. Wer seinen Variablen eine passende Darstellung gibt (Schalter, Prozent, Suffix wie °C oder W, Auswahl mit Optionen), hilft also schon viel. Ab Build 262 lässt sich „Schnell einrichten“ auch ohne Schnittstelle nutzen, der Nutzer hakt die Variablen dann selbst an. Die Schnittstelle macht es eindeutig, etwa bei „Prozent“: Ist das Helligkeit, Lautstärke oder Akku?
