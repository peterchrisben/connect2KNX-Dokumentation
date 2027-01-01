# connect2KNX – Symcon-Geräte als KNX-Teilnehmer

Aktuelle Version: 1.5 (Build 272)

Diese Anleitung steht öffentlich unter [github.com/peterchrisben/connect2KNX-Dokumentation](https://github.com/peterchrisben/connect2KNX-Dokumentation) – dorthin führen auch der Doku-Link im Module Store und der Knopf „Dokumentation“ in den Formularen.

connect2KNX macht Geräte aus Symcon zu Teilnehmern am KNX-Bus. Die Bibliothek enthält:

- **[connect2KNX Switch Dim Actuator](#connect2knx-switch-dim-actuator)** – Schalt-/Dimmaktor: ein Kanal eines Schalt- oder Dimmaktors
- **[connect2KNX RGBW Actuator](#connect2knx-rgbw-actuator)** – RGB(W)-Aktor: der RGB/RGBW-Kanal eines KNX-LED-Controllers
- **[connect2KNX Tunable White Actuator](#connect2knx-tunable-white-actuator)** – ein Tunable-White-Kanal eines KNX-LED-Controllers
- **[connect2KNX Clock](#connect2knx-clock)** – Uhrzeitgeber: Uhrzeit und Datum auf den Bus
- **[connect2KNX Appliance](#connect2knx-appliance)** – Hausgeräte aus Home Connect: Waschmaschine, Trockner, Backofen, Kaffeevollautomat …
- **[connect2KNX Presence](#connect2knx-presence)** – virtueller Präsenz-/Bewegungsmelder: Licht bei Bewegung, Nachlaufzeit und Helligkeit per App
- **[connect2KNX Weather Station](#connect2knx-weather-station)** – Wetterstation: Messwerte aus beliebigen Quellen, Dämmerung und Schwellwerte
- **[connect2KNX Variable](#connect2knx-variable)** – eine beliebige Variable mit einer Gruppenadresse verbinden
- **[connect2KNX Device](#connect2knx-device)** – ein ganzes Gerät in Symcon (Player, Wallbox, Zähler …) mit dem Bus verbinden
- **[connect2KNX Scene und Scene Actuator](#szenen)** – Szenen vom Bus in Symcon ausführen und aus Symcon auf den Bus senden
- **[connect2KNX Address Book](#connect2knx-address-book)** – Adressbuch: Namen und Datentypen aus der ETS für Auswahl und Vorschläge

Alle stehen in „Instanz hinzufügen“ unter dem Hersteller **KNX** und beginnen mit **connect2KNX** – einfach „connect2KNX“ ins Suchfeld tippen. Der Name steht genauso in der Spalte „Typ“ im Objektbaum.

**Neu hier?** Die [Kurzanleitung](EINSTIEG.md) führt in zehn Minuten zur ersten Lampe am KNX-Taster.

**Mittesten?** Alles Nötige steht in [TESTEN.md](TESTEN.md).

connect2KNX ist ein privates Projekt für Symcon. Es ist kein KNX-Gateway zum Kaufen und hat nichts mit Produkten ähnlichen Namens zu tun; die Verbindung zum Bus stellt die KNX-Anbindung von Symcon her (IP-Schnittstelle oder IP-Router).

## connect2KNX Switch Dim Actuator

Das Modul verhält sich am Bus wie ein KNX-Schalt- oder Dimmaktor. Ein KNX-Taster sendet wie gewohnt *Schalten*, *Dimmen relativ* und *Dimmen absolut* – das Modul rechnet daraus EIN/AUS und eine Helligkeit von 0–100 %, meldet *Status EIN/AUS* und *Status Dimmwert* an den Bus zurück und steuert auf Wunsch eine beliebige Lampe in Symcon (Hue, Shelly, DALI, …).

Damit lässt sich jede Lampe, die Symcon schalten kann, wie ein normaler KNX-Dimmkanal bedienen – inklusive Start-Stopp-Dimmen per langem Tastendruck.

## Inhalt

- [Funktionen](#funktionen)
- [Voraussetzungen](#voraussetzungen)
- [Einrichtung](#einrichtung)
- [Einstellungen](#einstellungen)
- [Variablen](#variablen)
- [Funktionen für Skripte](#funktionen-für-skripte)
- [Direkt am KNX-Gateway](#direkt-am-knx-gateway)
- [Gut zu wissen](#gut-zu-wissen)
- [Fehlersuche](#fehlersuche)
- [connect2KNX RGBW Actuator](#connect2knx-rgbw-actuator)
- [connect2KNX Tunable White Actuator](#connect2knx-tunable-white-actuator)
- [Zustand ganz oben im Formular](#zustand-ganz-oben-im-formular-alle-module)
- [Spalte „Info“ im Objektbaum](#spalte-info-im-objektbaum-alle-module)
- [Treppenlicht und Verzögerung (alle Geräte)](#treppenlicht-und-verzögerung-alle-geräte)
- [Sendeversatz bei zyklischem Senden](#sendeversatz-bei-zyklischem-senden-alle-geräte)
- [Wenn das Gateway nicht antwortet](#wenn-das-gateway-nicht-antwortet-alle-geräte-direkt-am-gateway)
- [connect2KNX Clock](#connect2knx-clock)
- [connect2KNX Appliance](#connect2knx-appliance)
- [connect2KNX Presence](#connect2knx-presence)
- [connect2KNX Weather Station](#connect2knx-weather-station)
- [connect2KNX Variable](#connect2knx-variable)
- [connect2KNX Device](#connect2knx-device)
- [connect2KNX Group Address](#connect2knx-group-address)
- [Szenen](#szenen)
- [connect2KNX Address Book](#connect2knx-address-book)

## Funktionen

Die Kommunikationsobjekte entsprechen denen eines Dimmkanals eines KNX-Dimmaktors:

| Objekt | DPT | Richtung |
|---|---|---|
| Schalten | 1.001 | Bus → Modul |
| Dimmen relativ | 3.007 | Bus → Modul |
| Dimmen absolut | 5.001 | Bus → Modul |
| Status EIN/AUS | 1.001 | Modul → Bus |
| Status Dimmwert | 5.001 | Modul → Bus |

- **Start-Stopp-Dimmen**: Langer Druck dimmt zeitbasiert (einstellbare Dimmzeit 0 → 100 %), Loslassen stoppt.
- **Stufendimmen / Telegrammwiederholung**: Schrittweiten 50 % … 1,6 % werden wie beim echten Aktor umgesetzt.
- **Einschaltverhalten**: letzter Helligkeitswert oder fester Wert.
- **Mindesthelligkeit**, optional **Ausschalten beim Dunklerdimmen**.
- **Übergangszeit** für EIN/AUS und absolute Werte (Soft-EIN/AUS).
- **Lampe verknüpfen**: EIN/AUS-Variable und/oder Helligkeits-Variable, Wertebereich frei (100, 254, 255, 1 …).
- **Rückmeldung der Lampe**: Wird die Lampe außerhalb geändert (z. B. Hue-App), übernimmt das Modul den Wert und meldet ihn an den Bus.
- **Weitere Eingänge**: beliebig viele zusätzliche Gruppenadressen wie Zentral-Aus, Raum-Aus oder eine zweite Taste – wie mehrere Gruppenadressen am Schaltobjekt eines echten Aktors.
- **Schaltaktor-Modus**: nur EIN/AUS.

## Voraussetzungen

- Symcon 9.1 oder neuer (die Assistenten nutzen Fenster mit mehreren Seiten)
- KNX-Gateway in Symcon
- Anbindung **über KNX-Instanzen**: je Gruppenadresse eine KNX-Instanz (z. B. per Import aus der ETS)
- Anbindung **direkt am KNX-Gateway** (alle drei Geräte, siehe unten): keine KNX-Instanzen nötig

## Einrichtung

### 1. ETS

Der Taster braucht keinen echten Aktor. Lege für den „virtuellen Kanal“ Gruppenadressen an, z. B.:

| Gruppenadresse | Taster-Objekt |
|---|---|
| 1/1/x Schalten | Schalten |
| 1/2/x Dimmen relativ | Dimmen relativ |
| 1/3/x Dimmen absolut | (optional, z. B. für Szenen/Visu) |
| 1/4/x Status | Status-Objekt der Taste |
| 1/5/x Status Helligkeit | Wert-Status der Taste (falls vorhanden) |

Wichtig sind die Status-Adressen: Ohne sie weiß der Taster nicht, ob das Licht an ist, und braucht manchmal zwei Drücke.

### 2. Symcon

Alle Formulare sind gleich aufgebaut: ganz oben der Zustand und der Bereich *… und Anbindung* (Anbindung an den Bus, Gerät bzw. Variable bzw. Lampe, *Name dieser Instanz*); dann **nummerierte Abschnitte je Funktion** – die Überschrift sagt, was eingetragen ist, Unbenutztes steht als „nicht benutzt“ da und ist zugeklappt; zuletzt **Erweitert: …** (Zeiten, Sendeverhalten und alles Weitere, zugeklappt) und unten der *Überblick*.

1. Für jede Gruppenadresse eine KNX-Instanz anlegen (oder importieren). Die Status-Instanzen müssen senden dürfen.
2. **Instanz hinzufügen** → im Suchfeld „connect2KNX“ eingeben → **connect2KNX Switch Dim Actuator**.
3. Unter *Anbindung an den KNX-Bus* wählen: **Direkt am KNX-Gateway** (Standard – dann die Gruppenadressen eintragen, siehe [Direkt am KNX-Gateway](#direkt-am-knx-gateway)) oder **Über KNX-Instanzen** (dann in den Abschnitten *1 · Schalten*, *2 · Dimmen* usw. die KNX-Instanzen auswählen).
4. Oben im Bereich *Lampe und Anbindung* die echte Lampe auswählen: beim Dimmaktor *Lampe Helligkeit* (dazu *Lampe EIN/AUS* nur, wenn die Lampe dafür eine eigene Variable hat), beim Schaltaktor *Lampe EIN/AUS*; den Höchstwert ihrer Helligkeit unter *Erweitert* eintragen. Ohne Lampe arbeitet der Kanal nur mit seinen eigenen Variablen. Zum Testen reicht als „Lampe“ auch eine einfache Integer-Variable (0–100) – der Aktor schreibt seinen Wert hinein.

Das Formular ist nach Funktionen gegliedert wie die Objekte eines Kanals in der ETS: *1 · Schalten*, *2 · Dimmen* (nur Dimmaktor), *3 · Treppenlicht*, *4 · Hört auch auf*, *5 · Sperre*, *6 · Nachtbetrieb*, *7 · Störmeldung*, *8 · Zähler* – je Abschnitt Eingang und Status zusammen. Was nicht benutzt wird, bleibt zugeklappt, die Überschrift sagt „nicht benutzt“. Zeiten, Sendeverhalten und Lampen-Feinheiten stehen zugeklappt unter *Erweitert: Verhalten und Senden*.
5. **Änderungen übernehmen**, Formular schließen und neu öffnen. Unter *Überblick* steht, was gefunden wurde.

Das Modul sucht in den KNX-Instanzen selbst die passende Variable. Bei *Dimmen relativ* nimmt es die Boolean-Variable (Richtung) und die Integer-Variable (Schrittweite); gibt es nur eine Integer-Variable, wird sie als 4-Bit-Wert gelesen.

<a id="aktor-hoert"></a>

## Weitere Eingänge („Hört auch auf“)

Bei einem echten Aktor hängen am Objekt „Schalten“ oft mehrere Gruppenadressen (Taster, Raum-Aus, Zentral-Aus). Dafür gibt es den Abschnitt **4 · Hört auch auf** mit einer Liste. Je Zeile eine Gruppenadresse (bzw. KNX-Instanz) und ihre Funktion:

| Funktion | Wirkung | Beispiel |
|---|---|---|
| Schalten (EIN/AUS) | 1 = ein, 0 = aus | zweite Taste, Präsenzmelder |
| Nur Ausschalten (bei 0) | 0 = aus, 1 wird ignoriert | Zentral-Aus, Raum-Aus |
| Nur Einschalten (bei 1) | 1 = ein, 0 wird ignoriert | Panik/Alarm-Ein |
| Ausschalten bei jedem Telegramm | jeder Wert schaltet aus | Raum-Aus-Taste, die 0 und 1 im Wechsel sendet |
| Umschalten bei jedem Telegramm | jeder Wert wechselt EIN ↔ AUS | einfacher Taster ohne Statusobjekt |
| Dimmen absolut | Wert 0–100 % | Szene, Zentral-Wert |
| Dimmen relativ | wie die Hauptadresse | zweite Dimmtaste |

Dieselbe Zentral-Instanz darf in beliebig vielen virtuellen Aktoren stehen. Der Status wird bei jeder Änderung an den Bus gemeldet – egal, über welchen Eingang sie kam.

**Achtung bei „… bei jedem Telegramm“**: Auch Leseantworten zählen als Telegramm. Bei diesen Instanzen in Symcon die Abfrage beim Start bzw. zyklische Abfrage ausschalten, sonst schaltet z. B. ein Neustart das Licht aus oder um.

## Einstellungen

Im Formular steht am Ende jedes Abschnitts *Hilfe zu diesem Abschnitt* mit einem Knopf zur passenden Stelle hier. Eingeblendet wird nur, was gerade wirkt: die Einstellungen zum Treppenlicht erst mit dem Schalter „Treppenlicht benutzen“, „Dimmwert melden“ erst mit „Status Dimmwert“, der „Höchstwert Lampe“ erst mit einer Lampe. Eingestellte Werte bleiben gemerkt.

**Lampe und Anbindung:** die Art des Aktors (Dimmaktor oder Schaltaktor), die Anbindung (direkt am KNX-Gateway oder über KNX-Instanzen) und die Lampe.

<a id="aktor-schalten"></a>

### Switch Dim Actuator 1 · Schalten

- **Schalten** (1.001): EIN und AUS vom Taster.
- **Status EIN/AUS** (1.001): Darauf meldet der Kanal seinen Zustand. Ohne ihn weiß der Taster nicht, ob das Licht an ist, und braucht manchmal zwei Drücke.

<a id="aktor-dimmen"></a>

### Switch Dim Actuator 2 · Dimmen

Nur beim Dimmaktor.

- **Dimmen relativ** (3.007): lang drücken macht heller oder dunkler, loslassen stoppt.
- **Dimmen absolut** (5.001): ein fester Wert, z. B. 50 % aus einer Visualisierung.
- **Status Dimmwert** (5.001): die aktuelle Helligkeit, z. B. für ein Display.

Abschnitt 3 ist unter [Treppenlicht und Verzögerung](#treppenlicht-und-verzögerung-alle-geräte) beschrieben, Abschnitt 4 oben unter *Weitere Eingänge*, die Abschnitte 5 bis 8 im nächsten Kapitel.

<a id="aktor-erweitert"></a>

### Switch Dim Actuator · Erweitert: Verhalten und Senden

| Einstellung | Bedeutung |
|---|---|
| Beim Einschalten, Einschaltwert | nur Dimmaktor: letzter Helligkeitswert oder fester Wert |
| Mindesthelligkeit | nur Dimmaktor: tiefster Wert beim Dunklerdimmen |
| Dimmzeit 0–100 % | nur Dimmaktor: so lange dauert ein langer Tastendruck von 0 auf 100 % |
| Übergangszeit | nur Dimmaktor: sanftes EIN/AUS und sanfte absolute Werte, 0 = sofort. Ein Schaltaktor schaltet immer sofort |
| Beim Dunklerdimmen am Minimum ausschalten | nur Dimmaktor: Das Licht geht am Minimum aus |
| Dimmwert melden | erst nach dem Dimmen oder schon unterwegs alle 1 / 5 / 10 / 20 %. Status EIN/AUS kommt immer sofort, auch gleich beim Hochdimmen aus AUS |
| Status regelmäßig wiederholen | nein oder alle 1 min bis stündlich, auch wenn sich nichts geändert hat |
| Leseanfragen beantworten | nur direkt am Gateway: Antwort auf Leseanfragen wie ein echter Aktor |
| Höchstwert Lampe | 100 bei Prozent, 254 bei Hue/DALI, 255 bei 0–255, 1 bei 0–1 |
| EIN verzögern um, AUS verzögern um | siehe [Treppenlicht und Verzögerung](#treppenlicht-und-verzögerung-alle-geräte) |
| Aktualisieren alle (ms) | nur Dimmaktor: wie oft Anzeige und Lampe beim Dimmen nachgeführt werden. Die Helligkeit selbst wird immer zeitgenau berechnet |

Änderungen an der Lampe (z. B. aus der Hue-App) übernimmt der Aktor immer und meldet sie an den Bus – dafür die Variablen verknüpfen, die den echten Zustand der Lampe zeigen (EIN/AUS und Helligkeit), keine Szenen- oder Effektvariablen. (Bis Build 80 ließ sich das abschalten; der Schalter ist weg.)

## Sperre, Nachtbetrieb, Störmeldung, Zähler

Jede dieser Funktionen hat oben in ihrem Abschnitt einen eigenen Schalter („… benutzen“ bzw. „Zähler führen“). Ist er aus, ist nur der Schalter zu sehen und der Abschnitt bleibt beim nächsten Öffnen zu.

**Sperre und Tag/Nacht auch aus Symcon:** Statt einer Gruppenadresse (bzw. KNX-Instanz) kann der Eingang eine Boolean-Variable aus Symcon sein – Knopf **„Symcon-Variable …“** neben „Auswählen“. Es gilt entweder – oder: Mit der Variable wird die Adresse geleert, mit **„Gruppenadresse statt Variable“** die Variable. Die Variable wirkt wie ein Telegramm bei jeder Änderung; beim Übernehmen und nach dem Start gilt sofort ihr Stand. Beispiel: „Ist es Tag?“ aus dem Standort-Modul mit „Nacht ist: 0 (AUS)“.

<a id="aktor-sperre"></a>

**Sperre** (Eingang „Sperren“ 1.001, optional „Status Sperre“ 1.001)
- *Gesperrt bei* 1 oder 0. Gesperrt werden Taster, Zentral und die weiteren Eingänge nicht ausgeführt; mit **„Sperrt auch Visu und Skripte“** (Standard) auch die Variablen in Symcon, die Knöpfe im Formular und `C2KSD_SetState`/`C2KSD_SetBrightness`. Die Lampe selbst bleibt in Symcon bedienbar – der Status folgt ihr.
- Beim Sperren halten Treppenlicht, Verzögerungen, Dimmen und „Nachts aus nach“ an.
- *Beim Sperren*: nichts ändern, EIN, AUS oder eine Helligkeit (z. B. 100 % als Putzlicht).
- *Beim Entsperren*: nichts ändern, EIN, AUS, Helligkeit, **Zustand von vorher** (wie vor dem Sperren) oder **Zustand, der zuletzt kam** (der letzte Befehl während der Sperre; kam keiner, bleibt es, wie es ist).
- „Helligkeit“ gibt es nur beim Dimmaktor. Die Sperre bleibt über einen Neustart von Symcon erhalten.

<a id="aktor-nacht"></a>

**Nachtbetrieb** (Eingang „Tag/Nacht“ 1.001, z. B. von der Wetterstation)
- *Nacht ist* 1 oder 0.
- Nachts schaltet EIN (auch Umschalten, Treppenlicht und Visu) mit **„Nachts einschalten mit“** ein (nur Dimmaktor). Ein fester Wert oder Dimmen gilt wie gewohnt. Der Nachtwert wird nicht als „letzter Helligkeitswert“ gemerkt.
- **„Nachts aus nach“**: Nachts geht das Licht nach so vielen Minuten von selbst aus; jedes neue EIN startet die Zeit neu. 0 = nie. Wird es Tag, endet die Zeit.

<a id="aktor-stoerung"></a>

**Störmeldung** (Rückmeldung „Störung“ 1.005, nur mit Lampe)
- Störung, wenn die Instanz der Lampe nicht aktiv ist, die optionale Variable **„Lampe erreichbar“** auf AUS steht oder das Schalten der Lampe fehlschlägt. Viele Lampen-Instanzen bleiben aktiv, auch wenn die Lampe selbst nicht erreichbar ist – dann hilft „Lampe erreichbar“.
- Gemeldet wird jede Änderung, auch als Variable *Störung*.

<a id="aktor-zaehler"></a>

**Zähler** (optional „Betriebsstunden“ 7.007 und „Schaltungen“ 12.001)
- Mit „Zähler führen“ entstehen die Variablen *Betriebsstunden* (zählt, solange die Lampe an ist) und *Schaltungen* (jedes Einschalten). Die Zeit, in der Symcon aus war, zählt nicht.
- Auf den Bus: Betriebsstunden zu jeder vollen Stunde, Schaltungen bei jeder Änderung – und mit **„Zählerstand jetzt senden“** sofort. **„Zähler zurücksetzen …“** setzt beide auf 0 (mit Rückfrage).
- Schaltet man „Zähler führen“ wieder aus, bleiben die Variablen mit ihrem Stand stehen.

Oben in der Zustandszeile steht „gesperrt“, „Nacht“ oder „Störung“, sobald es zutrifft. Leseanfragen auf die Status-Adressen der Zusatzfunktionen beantwortet der Aktor wie die anderen.

## Variablen

| Name | Typ | Bedeutung |
|---|---|---|
| Status | Boolean | EIN/AUS, schaltbar |
| Helligkeit | Integer 0–100 % | nur beim Dimmaktor, Schieberegler |
| Störung | Boolean | nur mit „Störmeldung benutzen“ |
| Betriebsstunden | Float (h) | nur mit „Zähler führen“ |
| Schaltungen | Integer | nur mit „Zähler führen“ |

## Funktionen für Skripte

```php
C2KSD_SetState(int $InstanzID, bool $State);           // wie Schalt-Telegramm
C2KSD_SetBrightness(int $InstanzID, int $Brightness);  // wie Dimmen absolut (0 = aus)
```

## Direkt am KNX-Gateway

Statt für jede Gruppenadresse eine KNX-Instanz anzulegen und zu verknüpfen, hängt sich der Aktor selbst an die Instanz **KNX Gateway** von Symcon und tauscht die Telegramme direkt aus – genau wie die KNX-Instanzen von Symcon. Das geht bei allen drei Geräten. Beim RGB(W)-Aktor wird RGBW 6 Byte (DPT 251.600) dabei als ein Telegramm empfangen und gesendet; beim Empfang zählen nur die Kanäle, deren Gültig-Bit gesetzt ist. Die Farbtemperatur in Kelvin (DPT 7.600) und der Farbton (DPT 5.003) werden ebenfalls direkt umgerechnet.

**Einrichten:**
1. *Anbindung an den KNX-Bus* steht bei neuen Instanzen schon auf **Direkt am KNX-Gateway**. Das Modul verbindet sich mit dem vorhandenen KNX-Gateway; bei mehreren Gateways oben über **Gateway ändern** das richtige wählen.

   *Anbindung an den KNX-Bus* steht in allen Modulen **ganz oben** im Bereich *Anbindung …* (zusammen mit Gerät bzw. Variable bzw. Art und Lampe und dem Namen der Instanz) – sie ist die erste Entscheidung. Neu angelegt ist der Bereich offen, eingerichtet beim Öffnen zu; seine Überschrift zeigt dann, was verbunden ist und womit. Sobald Adressen verknüpft sind (direkt: Gruppenadressen, über Instanzen: KNX-Instanzen), ist sie **gesperrt** („Anbindung steht fest, weil schon Adressen verknüpft sind – zum Wechseln erst die Adressen löschen.“). Sonst wären die eingetragenen Adressen nach dem Umstellen gespeichert, aber ungenutzt. Beim connect2KNX Device gilt die Sperre zusammen mit dem Gerät; „Alle Gruppenadressen löschen …“ gibt beides frei. Der Satz daneben zeigt den Stand: mit welchem KNX-Gateway (Name und Nummer) die Instanz verbunden ist – in Rot, wenn es nicht aktiv ist – bzw. über wie viele KNX-Instanzen.
2. Die Gruppenadressen eintragen – wie in der ETS als `12/5/3` oder mit Leerzeichen `12 5 3` (wird sofort zu `12/5/3`). Erlaubt sind nur Ziffern, `/` und Leerzeichen, Hauptgruppe 0–31, Mittelgruppe 0–7, Untergruppe 0–255; ungültige Felder werden rot markiert.
3. In der Liste *Weitere Eingänge* steht die Gruppenadresse in der Spalte **Gruppenadresse**. Dort bleibt „12 5 3“ so stehen, wie es eingegeben wurde, wird aber richtig gelesen.
4. Unter *Überblick* stehen alle Adressen mit ihrem Datenpunkttyp.

**Wie ein echter Aktor:**
- Ausgewertet werden nur **Schreib-Telegramme**. Antworten auf Leseanfragen (z. B. beim Symcon-Start) schalten nichts – auch nicht bei „… bei jedem Telegramm“.
- **Leseanfragen** auf die Status-Adressen werden beantwortet (abschaltbar).
- Der Status wird bei Änderung gesendet: EIN/AUS sofort, der Dimmwert je nach Einstellung nach dem Dimmen oder schon unterwegs.
- Eigene Telegramme kommen über das Gateway zurück und werden erkannt; KNX-Instanzen von Symcon auf denselben Adressen bekommen den Status trotzdem mit.
- Jeder Aktor lässt nur seine eigenen Gruppenadressen durch (Empfangsfilter) – auch bei viel Verkehr auf dem Bus.

**Datenpunkttypen:** Schalten, Treppenlicht und Status EIN/AUS 1.001 · Dimmen relativ 3.007 · Dimmen absolut und Status Dimmwert 5.001.

**Hinweis:** Das Format zwischen Gateway und Geräten ist von Symcon nicht offiziell dokumentiert. Es wurde am echten Gateway nachvollzogen; ändert Symcon es in einem Update, muss das Modul angepasst werden. Die Anbindung über KNX-Instanzen bleibt deshalb weiter möglich.

## Lampe mit EIN/AUS und Helligkeit

Sind beide Variablen verknüpft, gilt:

**Aktor → Lampe**
- Einschalten/Dimmen: zuerst *EIN/AUS* auf EIN, dann die *Helligkeit*.
- Ausschalten: nur *EIN/AUS* auf AUS. Die Helligkeit der Lampe bleibt stehen.
- Geschrieben wird nur, was sich ändert.

**Lampe → Aktor** (Rückmeldung)
- *EIN/AUS* hat Vorrang: Steht es auf AUS, ist der Aktor aus – egal, welche Helligkeit die Lampe zeigt.
- Steht es auf EIN, gilt die *Helligkeit* der Lampe (mindestens 1 %).
- Kurz nach eigenem Schreiben (3 s) und während des Dimmens wartet der Aktor und prüft die Lampe direkt danach.
- Beim Übernehmen der Einstellungen und nach einem Symcon-Start gleichen die Aktoren einmal mit der Lampe ab. Beim RGB(W)- und TW-Aktor nur, wenn sich ablesen lässt, ob die Lampe an ist (über *EIN/AUS* oder eine Helligkeit).
- Von Hand geht das mit dem Knopf **„Mit Lampe abgleichen“** unten im Formular (alle drei Aktoren). Er zeigt auch an, welche Werte er an der Lampe gelesen hat – praktisch, wenn Aktor und Lampe nicht zusammenpassen.

**Aktor → Bus**: Der Status folgt immer dem Stand des Aktors, also *Status EIN/AUS* = Helligkeit über 0 und *Status Dimmwert* = Helligkeit. Woher die Änderung kam (Bus, Visu oder Lampe), spielt keine Rolle.

## Gut zu wissen

- Der Status wird an den Bus gesendet, wenn sich der Wert ändert. Status EIN/AUS sofort, sobald der Aktor ein- oder ausschaltet (auch beim Hochdimmen, wenn er vorher AUS war), den Dimmwert je nach Einstellung nach dem Dimmen oder schon unterwegs.
- Über KNX-Instanzen geht der Status per `RequestAction` an die KNX-Instanz. Hat deren Variable keine Aktion, steht eine Warnung in den Meldungen.
- Statusadresse und Schaltadresse dürfen dieselbe Instanz sein; das Modul erkennt sein eigenes Echo.
- Die Status-Gruppenadressen in der ETS mit den Status-Objekten von Taster bzw. Visu verbinden (z. B. LED-Rückmeldung, Wert-Status). Nur dann weiß der Taster, ob das Licht an ist, und schaltet bzw. dimmt beim nächsten Druck in die richtige Richtung – das gilt für alle drei Geräte.

## connect2KNX RGBW Actuator

Bildet den RGB/RGBW-Kanal eines KNX-LED-Controllers nach – mit den üblichen Objekten und ETS-Parametern. Alle Objekte sind optional: einfach die KNX-Instanzen eintragen, die es gibt.

**RGB oder RGBW – ohne Auswahl:** Eingetragen wird nur, was gebraucht wird. Der Weißkanal wird automatisch aktiv, sobald ein Weiß-Objekt eingetragen ist: Einzelkanal Weiß, RGBW 6 Byte (Eingang oder Status, auch in den weiteren Eingängen) oder Lampe Weiß. Erst dann gibt es die Variable *Weiß*. Ohne Weiß-Objekt arbeitet das Gerät als reiner RGB-Aktor.

**Tipp:** Hat der echte Aufbau Weiß als eigenen Dimmkanal (z. B. „RGB + W getrennt“), trage hier nur die RGB-Objekte ein und nimm für Weiß den normalen Schalt-/Dimmaktor.

**Aufbau des Formulars** (wie beim Schalt-/Dimmaktor): oben im Bereich *Lampe und Anbindung* die Lampe (EIN/AUS, Farbe, Helligkeit, Weiß); dann *1 · Schalten*, *2 · Farbe* (RGB, HSV, RGBW 6 Byte), *3 · Farbton, Sättigung, Helligkeit einzeln*, *4 · Einzelkanäle Rot, Grün, Blau, Weiß*, *5 · Treppenlicht*, *6 · Hört auch auf*, *7 · Sperre*, *8 · Nachtbetrieb*, *9 · Störmeldung*, *10 · Zähler* – je Abschnitt Eingang und Status zusammen, unbenutzt zugeklappt. Sperre, Nachtbetrieb, Störmeldung und Zähler arbeiten wie beim Schalt-/Dimmaktor (siehe [dort](#sperre-nachtbetrieb-störmeldung-zähler)); „Helligkeit“ meint hier die Helligkeit V, „Zustand von vorher“ und „Zustand, der zuletzt kam“ betreffen EIN/AUS und Helligkeit, nicht die Farbe. Nachts schaltet EIN mit dem Nachtwert als Helligkeit ein, die Farbe bleibt. Änderungen an der Lampe übernimmt der Aktor immer.

### Objekte

| Objekt | DPT | Richtung |
|---|---|---|
| Schalten | 1.001 | Bus → Modul |
| RGB-Farbe 3 Byte | 232.600 | Bus → Modul |
| HSV-Farbe 3 Byte (Byte 1 = H, 2 = S, 3 = V) | 232.600 | Bus → Modul |
| RGBW-Farbe 6 Byte | 251.600 | Bus → Modul |
| Farbton H absolut / relativ | 5.003 / 3.007 | Bus → Modul |
| Sättigung S absolut / relativ | 5.001 / 3.007 | Bus → Modul |
| Helligkeit V absolut / relativ | 5.001 / 3.007 | Bus → Modul |
| Einzelkanal R/G/B/W: Schalten, Dimmen relativ, Dimmen absolut | 1.001 / 3.007 / 5.001 | Bus → Modul |
| Status EIN/AUS | 1.001 | Modul → Bus |
| Status RGB 3 Byte, Status HSV 3 Byte | 232.600 | Modul → Bus |
| Status RGBW 6 Byte | 251.600 | Modul → Bus |
| Status H / S / V | 5.003 / 5.001 / 5.001 | Modul → Bus |
| Einzelkanal R/G/B/W: Status EIN/AUS, Status Wert | 1.001 / 5.001 | Modul → Bus |

Dazu die Liste **Hört auch auf** (weitere Eingänge) wie beim Dimmaktor (Zentral-Aus usw., zusätzlich „RGB 3 Byte“, „HSV 3 Byte“ und „RGBW 6 Byte“).

**3 Byte oder 6 Byte?** Viele KNX-LED-Controller nehmen die Farbe auch bei RGBW als 3 Byte RGB an, Weiß kommt dann über den Einzelkanal W. Viele Visus und DALI-Gateways senden dagegen RGBW als ein 6-Byte-Telegramm (DPT 251.600) – dafür gibt es die Felder „RGBW 6 Byte“. Eine 3-Byte-Gruppenadresse lässt sich in der ETS nicht mit einem 6-Byte-Objekt verbinden, deshalb gibt es beide. Symcons KNX-Instanz mit DPT 251.600 hat die Variablen *Farbe* (RGB) und *Weiß*; der Wertebereich von Weiß (0–100 oder 0–255) wird aus der Variable gelesen und unter *Überblick* angezeigt. Der Status RGBW wird über `EIB_SetRGBW` gesendet. Die „… ist gültig“-Schalter der Instanz werden beim Empfang nicht ausgewertet.

<a id="rgbw-farbe"></a>

### RGBW 2 · Farbe

Die Farbe als Ganzes. Eingetragen wird nur, was Taster und Visualisierung auch senden: **RGB 3 Byte** (üblich), **HSV 3 Byte** (gleicher Datentyp, aber andere Bedeutung, nicht mischen) oder **RGBW 6 Byte** (siehe oben).

<a id="rgbw-einzeln"></a>

### RGBW 3 · Farbton, Sättigung, Helligkeit einzeln

Für Taster, die einen Wert einzeln ändern: **absolut** setzt einen festen Wert, z. B. Farbton 120° = Grün. **Relativ** ändert, solange man drückt. Die Rückmeldungen zeigen den aktuellen Wert.

<a id="rgbw-kanaele"></a>

### RGBW 4 · Einzelkanäle Rot, Grün, Blau, Weiß

Jede Farbe wie ein eigener Dimmaktor. Sobald bei Weiß etwas eingetragen ist, gibt es den Weißkanal und die Variable *Weiß*.

<a id="rgbw-erweitert"></a>

### RGBW · Erweitert: Verhalten und Senden

Eingeblendet wird nur, was gerade wirkt: jede Dimmzeit nur, wenn sich dieser Wert per Taster dimmen lässt, das Einschalten mit Farbton/Sättigung erst mit einer Adresse dafür, die Einstellungen zur Lampe nur mit der passenden Lampen-Variable. Eingestellte Werte bleiben gemerkt.


- Farbe wird intern als Farbton H, Sättigung S, Helligkeit V (und Weiß W) geführt. Dimmen ändert nur die Helligkeit, die Farbe bleibt erhalten – auch über AUS/EIN.
- **Beim Einschalten**: letzter Wert oder feste Farbe/Helligkeit/Weiß.
- **Ein-/Ausschaltzeit** (sanftes EIN/AUS), **Übergang absolut** (Zeit für 100 % Änderung bei absoluten Werten), **Dimmzeiten** getrennt für Farbton (0–360°), Sättigung und Helligkeit.
- Wie bei KNX-LED-Controllern einstellbar: *Ausschalten mit relativem Dimmen der Helligkeit*, *Einschalten mit relativem Dimmen von Farbton/Sättigung*, *Einschalten mit absolutem Farbton/Sättigung* (sonst wird der Wert für das nächste Einschalten gemerkt).
- Status geht nach Abschluss eines Übergangs bzw. nach dem Loslassen an den Bus.

### Lampe

| Feld | Bedeutung |
|---|---|
| Lampe EIN/AUS | Boolean der Lampe |
| Lampe Farbe | Integer-Farbe (RGB-Hex) der Lampe |
| Farbe an die Lampe | *Volle Farbe, Helligkeit getrennt* (z. B. Hue) oder *Helligkeit in die Farbe eingerechnet* (RGB-Controller ohne eigene Helligkeit) |
| Lampe Helligkeit / Höchstwert | Helligkeit der Lampe (z. B. 0–254) |
| Lampe Weiß / Höchstwert | Weißkanal (aktiviert Weiß) |

### Variablen

| Name | Typ | Bedeutung |
|---|---|---|
| Status | Boolean | EIN/AUS |
| Helligkeit | Integer 0–100 % | Helligkeit V |
| Farbe | Integer (Farbauswahl) | Farbe bei voller Helligkeit |
| Weiß | Integer 0–100 % | nur wenn ein Weiß-Objekt eingetragen ist |

### Funktionen für Skripte

```php
C2KRGB_SetState(int $InstanzID, bool $State);
C2KRGB_SetBrightness(int $InstanzID, int $Brightness);  // V in %
C2KRGB_SetColor(int $InstanzID, int $Color);            // z. B. 0xFF0000
C2KRGB_SetWhite(int $InstanzID, int $White);            // nur mit Weiß-Objekt
```

## connect2KNX Tunable White Actuator

Bildet einen Tunable-White-Kanal eines KNX-LED-Controllers nach – mit den üblichen Objekten und ETS-Parametern. Alle Objekte sind optional.

**Aufbau des Formulars** (wie beim Schalt-/Dimmaktor): oben im Bereich *Lampe und Anbindung* die Lampe (EIN/AUS, Helligkeit, Farbtemperatur oder Kaltweiß/Warmweiß); dann *1 · Schalten*, *2 · Helligkeit*, *3 · Farbtemperatur*, *4 · Einzelkanäle Kaltweiß, Warmweiß*, *5 · Treppenlicht*, *6 · Hört auch auf*, *7 · Sperre*, *8 · Nachtbetrieb*, *9 · Störmeldung*, *10 · Zähler* – je Abschnitt Eingang und Status zusammen, unbenutzt zugeklappt. Dim2Warm und die übrigen Einstellungen stehen unter *Erweitert: Verhalten und Senden*. Sperre, Nachtbetrieb, Störmeldung und Zähler arbeiten wie beim Schalt-/Dimmaktor (siehe [dort](#sperre-nachtbetrieb-störmeldung-zähler)); „Zustand von vorher“ und „Zustand, der zuletzt kam“ betreffen EIN/AUS und Helligkeit, nicht die Farbtemperatur. Nachts schaltet EIN mit dem Nachtwert als Helligkeit ein. Änderungen an der Lampe übernimmt der Aktor immer.

### Objekte

| Objekt | DPT | Richtung |
|---|---|---|
| Schalten | 1.001 | Bus → Modul |
| Helligkeit absolut / relativ | 5.001 / 3.007 | Bus → Modul |
| Farbtemperatur absolut (Anteil Kaltweiß in %) | 5.001 | Bus → Modul |
| Farbtemperatur absolut (Kelvin) | 7.600 | Bus → Modul |
| Farbtemperatur relativ (wärmer/kälter) | 3.007 | Bus → Modul |
| Einzelkanal Kaltweiß/Warmweiß: Schalten, Dimmen relativ, Dimmen absolut | 1.001 / 3.007 / 5.001 | Bus → Modul |
| Status EIN/AUS | 1.001 | Modul → Bus |
| Status Helligkeit | 5.001 | Modul → Bus |
| Status Farbtemperatur (% Kaltweiß / Kelvin) | 5.001 / 7.600 | Modul → Bus |
| Einzelkanal Kaltweiß/Warmweiß: Status EIN/AUS, Status Wert | 1.001 / 5.001 | Modul → Bus |

Dazu die Liste **Weitere Eingänge** (Zentral-Aus usw., zusätzlich Farbtemperatur absolut).

<a id="tw-helligkeit"></a>

### Tunable White 2 · Helligkeit

**Absolut** (5.001) setzt einen festen Wert, **relativ** (3.007) dimmt, solange man drückt. **Status Helligkeit** (5.001) meldet den aktuellen Wert.

<a id="tw-temperatur"></a>

### Tunable White 3 · Farbtemperatur

Als **Kelvin** (7.600), als **% Kaltweiß** (5.001, 0 % = ganz warm, 100 % = ganz kalt) oder **relativ** (3.007: wärmer/kälter, solange man drückt). Ist Dim2Warm an, bewirken Vorgaben für die Farbtemperatur nichts.

<a id="tw-kanaele"></a>

### Tunable White 4 · Einzelkanäle Kaltweiß, Warmweiß

Beide wie zwei eigene Dimmaktoren.

<a id="tw-erweitert"></a>

### Tunable White · Erweitert: Verhalten und Senden

Eingeblendet wird nur, was gerade wirkt: „Helligkeit über die Farbtemperatur“ nur, wenn Kaltweiß und Warmweiß als Kanäle benutzt werden, die Schwellen nur mit Dim2Warm. Dann entfallen dafür die Felder, die die Farbtemperatur vorgeben. Eingestellte Werte bleiben gemerkt.

- **Warmweiß / Kaltweiß (Kelvin)**: Bereich der Farbtemperatur (Standard 2700 K / 6000 K).
- **Helligkeit über die Farbtemperatur**: *Konstant* (KW + WW = Helligkeit) oder *Maximal* (in der Mitte beide Kanäle voll).
- **Beim Einschalten**: letzter Wert oder feste Helligkeit + Farbtemperatur.
- Mindesthelligkeit, Ein-/Ausschaltzeit, Übergang absolut, Dimmzeiten für Helligkeit und Farbtemperatur.
- *Ausschalten mit relativem Dimmen der Helligkeit*, *Einschalten mit relativem Dimmen der Farbtemperatur*, *Einschalten mit absoluter Farbtemperatur vom Bus* (sonst wird sie für das nächste Einschalten gemerkt).
- **Dim2Warm**: Die Farbtemperatur folgt der Helligkeit – unter der Schwelle „dunkel“ warm, über „hell“ kalt, dazwischen gleitend. Vorgaben für die Farbtemperatur werden dann ignoriert.

### Lampe

Entweder **Helligkeit + Farbtemperatur** (Farbtemperatur der Lampe in Kelvin, Mired, % Kaltweiß oder % Warmweiß) oder die beiden **Kanäle Kaltweiß/Warmweiß** – oder beides. Dazu EIN/AUS und die Rückmeldung wie bei den anderen Geräten.

### Variablen

| Name | Typ | Bedeutung |
|---|---|---|
| Status | Boolean | EIN/AUS |
| Helligkeit | Integer 0–100 % | Helligkeit |
| Farbtemperatur | Integer (Kelvin) | Schieberegler zwischen Warm- und Kaltweiß, bei Dim2Warm nur Anzeige |

### Funktionen für Skripte

```php
C2KTW_SetState(int $InstanzID, bool $State);
C2KTW_SetBrightness(int $InstanzID, int $Brightness);
C2KTW_SetTemperature(int $InstanzID, int $Kelvin);
```

## In welche Variablen connect2KNX schreibt (alle Module)

Lampen der Aktoren, die Variable von connect2KNX Variable und die Schritte „Variable ändern“ der KNX-Szene werden **über ihre Aktion** geschaltet (wie in der Visualisierung) – dann schaltet das Gerät wirklich. Hat eine Variable keine Aktion, schreibt connect2KNX den Wert nur hinein, wenn sie dem Nutzer gehört: frei im Objektbaum (z. B. in einer Kategorie) oder unter einem Dummy-Modul. In die Variable einer anderen Instanz (z. B. eines Geräts) ohne Aktion schreibt connect2KNX nie – das verbieten die Regeln des Module Stores, und das Gerät bekäme davon ohnehin nichts mit. Der *Überblick* sagt dann, welche Variable betroffen ist.

Zum Ausprobieren ohne echte Lampe reicht eine eigene Integer-Variable (0–100) in einer Kategorie als *Lampe Helligkeit*.

## Zustand ganz oben im Formular (alle Module)

Ganz oben in jedem Formular stehen kurz die wichtigsten Angaben zur Instanz – sie laufen mit, solange das Formular offen ist:

- **Zustand:** „● Bereit“ und das Wichtigste der Instanz, kurz gehalten – was schon in der Überschrift „… und Anbindung“ darunter steht (Gerät, Pfad, Lampe), steht hier nicht noch einmal. Z. B. Variable und Wert („Luftfeuchte 50 % · 15/3/31 · nur Gerät → KNX“), Zustand der Lampe, Gerät mit Anzahl der verbundenen Variablen, zuletzt aufgerufene Szene, nächster Abgleich der Uhrzeit. Fehlt noch etwas, steht dort „○“ und der nächste Schritt. Hat der *Überblick* Hinweise, steht darüber in Rot „⚠ n Hinweise – Details unten im Überblick“.
- **Telegramme** (Module mit Bus-Anbindung): eine Zeile, vorne fett „Telegramme“, dahinter die Werte als einzelne Felder – `↓ empfangen  04:44:36  1/1/10  Ein` und `↑ gesendet  05:09:49  1/1/11  Ein`, jeweils Uhrzeit, Gruppenadresse (bzw. »KNX-Instanz«) und Wert. Es zählen nur die eigenen Gruppenadressen, und es steht nur die Richtung da, die die Instanz benutzt: Ein reiner Sender (z. B. connect2KNX Variable „nur Gerät → KNX“, die Wetterstation) zeigt nur „↑ gesendet“ – vom Bus bekommt er höchstens Leseanfragen, dann steht `↓ Leseanfrage  05:12:03` dabei. Gezählt wird ab dem Start von Symcon bzw. dem letzten Update von connect2KNX; ist seitdem nichts passiert, steht dort „noch nichts seit 05:31:12“. Eigene Telegramme, die über das Gateway zurückkommen, zählen nicht als „empfangen“. Fragt das Modul nach dem Speichern, einem Start oder einem Update von selbst einen Wert ab, steht dort „Abgleich (Leseanfrage)“, per Knopf ausgelöst nur „Leseanfrage“.

Der Satz darunter, der erklärt, wofür das Gerät da ist, steht nur beim ersten Öffnen einer Instanz; danach beginnt das Formular gleich mit dem Zustand. Nachlesen lässt er sich hier in der Anleitung (Knopf „Dokumentation“ oben rechts im Formular).

Ausblenden lässt sich das je Instanz mit dem Haken **„Zustand oben im Formular anzeigen“** unten im *Überblick* (beim KNX-Adressbuch am Ende des Formulars) – wirkt sofort, ohne „Übernehmen“.

## Spalte „Info“ im Objektbaum (alle Module)

Direkt am Gateway zeigt die Spalte „Info“ im Objektbaum die Gruppenadressen der Instanz mit einem Pfeil – die Adresse steht dabei fürs Gerät: **→ Adresse** = vom Bus zum Gerät, **← Adresse** = vom Gerät auf den Bus, **⇄** = beides auf einer Adresse. Bis zu zwei Adressen stehen einzeln da, sonst gezählt („← 7 Adressen“).

| Modul | Info |
|---|---|
| Schalt-/Dimmaktor, RGBW, Tunable White | → Schalten · ← Status |
| connect2KNX Variable | ⇄ Adresse; mit Status-Adresse → Wert · ← Status; nur eine Richtung → bzw. ← |
| Szenen-Aktor | ⇄ Szenen-Adresse |
| Uhr | ← Uhrzeit/Datum, → Anfordern |
| Wetterstation | ← Messwerte |
| connect2KNX Presence | alle Melder, dahinter die Leuchte: → 7/4/20, 7/4/21 · ← 1/1/5. Mehrere Leuchten werden gezählt („← 3 Leuchten“), ein Melder ohne Gruppenadresse steht mit dem Namen seiner Variable da |
| connect2KNX Group Address | Pfeil und Adresse ihrer Zeile im Device |
| connect2KNX Device | Name des Geräts (die Adressen zeigen die Group Address darunter) |

Über KNX-Instanzen bleibt die Spalte leer – die KNX-Instanzen zeigen ihre Adressen selbst.

<a id="aktor-treppenlicht"></a>

## Treppenlicht und Verzögerung (alle Geräte)

Alle drei Geräte haben ein zusätzliches Objekt **Treppenlicht (DPT 1.001)** und die Einstellungen im Abschnitt *Treppenlicht*, die Verzögerungen stehen unter *Erweitert* – wie bei KNX-Aktoren üblich. Treppenlicht gibt es außerdem als Funktion in den *Weiteren Eingängen*, z. B. für Bewegungsmelder.

Oben im Abschnitt steht der Schalter **„Treppenlicht benutzen“**, wie bei Sperre, Nachtbetrieb, Störmeldung und Zähler. Ist er aus, bewirkt weder die Adresse noch die Funktion *Treppenlicht* in *Hört auch auf* etwas. Der Überblick weist darauf hin, wenn noch etwas eingetragen ist.

| Einstellung | Wirkung |
|---|---|
| Leuchtdauer (Sek.) | so lange bleibt das Licht nach einem EIN-Telegramm an (Standard 90 s) |
| Ein während der Leuchtdauer | *ändert nichts*, *startet die Dauer von vorn* oder *hängt die Dauer hinten an* (jedes weitere EIN verlängert um eine volle Dauer) |
| AUS-Telegramm auf „Treppenlicht“ beendet es sofort | sonst wird ein AUS auf diesem Objekt ignoriert |
| Vor dem Ausschalten warnen | Dimmer/RGB(W)/TW: Ist die Leuchtdauer um, geht das Licht auf die **Warnhelligkeit** (sofort oder weich in 1 s) und nach der **Warnzeit** aus. Schaltaktor: blinkt einmal kurz, nach der Warnzeit aus |
| Ein verzögern um / Aus verzögern um (Sek.) | Schalt-Telegramme vom Bus werden verzögert ausgeführt; ein gegenteiliges Telegramm bricht die wartende Aktion ab |

**Zusammenspiel:**
- EIN-Telegramm auf **Treppenlicht** startet die Zeit – auch wenn das Licht schon an ist.
- Ein neues EIN-Telegramm während der **Vorwarnung** holt die Helligkeit zurück und startet die Zeit neu.
- **Schalten EIN** (normales Schaltobjekt, Visu) beendet das Treppenlicht: Das Licht bleibt dauerhaft an, bei laufender Vorwarnung mit der Helligkeit von vorher.
- **AUS** von irgendwoher (Schalten, Zentral-Aus, Visu, Lampe) beendet das Treppenlicht.
- **Dimmen** während des Treppenlichts ändert nur die Helligkeit, die Zeit läuft weiter.
- Die Vorwarn-Helligkeit wird nicht als „letzter Wert“ gemerkt.
- Läuft das Treppenlicht, wird AUS nicht verzögert (wie bei KNX-Aktoren üblich). Verzögerungen gelten nur für Telegramme vom Bus, nicht für Visu und Skripte.
- Die Variable **Treppenlicht** zeigt „läuft bis 08:31:20“, „Vorwarnung, aus um …“ oder „aus“. Sie wird nur angelegt, wenn ein Treppenlicht-Objekt eingetragen ist, und nur bei Start, Verlängerung und Ende geschrieben.
- Nach einem Symcon-Neustart läuft ein Treppenlicht weiter; war die Zeit schon abgelaufen, geht das Licht aus.

## Sendeversatz bei zyklischem Senden (alle Geräte)

Wer viele Instanzen hat, die regelmäßig senden („Status regelmäßig wiederholen“ bei den Aktoren, „Zyklisch senden“ bei connect2KNX Variable), würde ohne Gegenmaßnahme ein Problem bekommen: Nach einem Neustart von Symcon oder einem Modul-Update starten alle Instanzen im selben Augenblick. Mit gleichem Abstand liefen ihre Timer danach dauerhaft im Gleichtakt – alle würden in derselben Sekunde senden. Der KNX-Bus überträgt aber nur rund 20 Telegramme je Sekunde; bei 200 Instanzen gäbe es alle paar Minuten einen Stau von etwa zehn Sekunden, in dem auch ein Tastendruck warten müsste.

Deshalb hat jede Instanz einen **eigenen, festen Versatz**:

- **Zyklisches Senden:** Das erste Telegramm kommt nicht nach dem vollen Abstand, sondern nach dem Versatz der Instanz – irgendwo zwischen 0 und dem eingestellten Abstand. Danach läuft der Abstand normal weiter. Bei 300 Sekunden sendet die eine Instanz also immer zur Sekunde 12, die andere zur Sekunde 187 und so weiter.
- **Nach dem Start von Symcon** (connect2KNX Variable, „Wert des Geräts senden“ bzw. „vom Bus abfragen“): 20 Sekunden Wartezeit, bis das Gateway sicher verbunden ist, plus 0 bis 19 Sekunden Versatz.

Der Versatz wird aus der Instanz-ID berechnet, ist also bei jedem Neustart derselbe – die Verteilung bleibt dauerhaft erhalten, ohne dass man etwas einstellen muss. Echte KNX-Geräte machen es genauso: Dort heißt die Einstellung meist „Sendeverzögerung nach Reset“ oder „… nach Busspannungswiederkehr“.

Nicht betroffen ist alles, was ein Ereignis auslöst: Ein Tastendruck, eine Änderung am Gerät oder eine Leseanfrage werden sofort verarbeitet.

## Wenn das Gateway nicht antwortet (alle Geräte, direkt am Gateway)

Gelegentlich nimmt das KNX-Gateway von Symcon ein Telegramm nicht rechtzeitig an; im Meldungsfenster stand dann „Zeitüberschreitung beim Warten auf Antwort“, und das Telegramm war verloren. Die Geräte dieser Bibliothek fangen das ab:

- Das Telegramm bleibt in der Warteschlange und wird nach etwa **30 Sekunden** erneut gesendet (plus bis zu 9 Sekunden Versatz je Instanz, damit nicht alle zugleich nachsenden) – insgesamt bis zu **dreimal**.
- Steht für dieselbe Gruppenadresse inzwischen ein **neuerer Wert** an, entfällt der erneute Versuch – es kommt nie ein alter Wert nach einem neuen auf den Bus.
- **Antworten auf Leseanfragen** werden nicht wiederholt; nach einer halben Minute wartet der Fragende nicht mehr darauf.
- Im Meldungsfenster steht erst dann etwas, wenn auch der letzte Versuch scheitert. Die einzelnen Versuche sieht man im Debug der Instanz („Gateway antwortet nicht – erneuter Versuch in … s“).

**Diagnose (vorübergehend):** Zu jedem solchen Vorfall stehen im Meldungsfenster Zeilen mit „[Sendeversuch]“ – nach diesem Wort filtern. Sie zeigen, ob das Telegramm trotz der Zeitüberschreitung auf dem Bus war und ob der erneute Versuch den Wert doppelt gesendet hat („DOPPELT“). Diese Zeilen fallen später wieder weg.

Unklar ist bei einer Zeitüberschreitung, ob das Gateway das Telegramm nicht doch noch gesendet hat. Dann kommt derselbe Wert zweimal – für Status- und Messwerte ohne Bedeutung. Bei Auslösern und Szenen kann der erneute Versuch die Aktion ein zweites Mal auslösen.

## connect2KNX Clock

Die Instanz **connect2KNX Clock** (Uhrzeitgeber) gibt Uhrzeit und Datum von Symcon auf den Bus, damit Taster mit Anzeige, Panels und Zeitschaltuhren ihre Uhr danach stellen. Symcon holt seine Zeit vom Betriebssystem (in der Regel per Internet-Zeitdienst) – genauer als die meisten Uhren in KNX-Geräten.

In einer Anlage sollte **nur ein Gerät** die Zeit vorgeben. Gibt es schon eines (z. B. eine IP-Schnittstelle oder Wetterstation mit Zeitfunktion), dort das Senden abschalten oder andere Gruppenadressen verwenden. Schreibt ein anderes Gerät auf eine der eingetragenen Adressen, steht das unter *Überblick*.

### Objekte

| Objekt | Datentyp | Richtung |
|---|---|---|
| Uhrzeit (mit Wochentag) | 10.001 | Symcon → Bus |
| Datum | 11.001 | Symcon → Bus |
| Datum und Uhrzeit (mit Kennung Sommerzeit) | 19.001 | Symcon → Bus |
| Zeit anfordern | 1.017 | Bus → Symcon |

Eingetragen wird nur, was gebraucht wird – manche Geräte erwarten Uhrzeit und Datum getrennt, andere beides in einem Telegramm. Anbindung wie bei den Aktoren: *Direkt am KNX-Gateway* (Gruppenadressen, mit Auswahl und Vorschlägen aus dem [KNX-Adressbuch](#connect2knx-address-book)) oder *Über KNX-Instanzen*.

Jede Überschrift im Formular zeigt den Stand, z. B. „3 · Abgleich – täglich um 04:00, nach dem Start, bei Zeitumstellung“. Am Ende jedes Abschnitts steht zugeklappt **Hilfe zu diesem Abschnitt**, mit Knopf zur passenden Stelle hier.

<a id="clock-senden"></a>

### Clock 1 · Senden

- **Uhrzeit, Datum, Datum und Uhrzeit:** Eingetragen wird nur, was die Geräte brauchen. Eine leere Adresse heißt: wird nicht benutzt.
- **Leseanfragen beantworten** (nur direkt am Gateway, abschaltbar): So holen sich viele Geräte nach einem Neustart die Zeit.

<a id="clock-anfordern"></a>

### Clock 2 · Zeit anfordern

Nur nötig, wenn ein Gerät die Zeit über eine eigene Adresse anfordert. Kommt dort eine 1, wird sofort gesendet.

<a id="clock-abgleich"></a>

### Clock 3 · Abgleich

Täglich, wöchentlich oder alle X Tage zu einer festen Uhrzeit. Dazu wahlweise nach dem Start von Symcon und nach der Zeitumstellung. Einmal am Tag oder seltener genügt, die Uhren in den Geräten laufen selbst weiter.

### Wann gesendet wird

- **Abgleich** täglich, wöchentlich (Wochentag wählbar) oder alle X Tage – jeweils zu einer festen Uhrzeit (Standard: täglich 04:00). Die Zeit dient nur zum Stellen der Uhren; öfter ist nicht nötig.
- **Nach dem Start von Symcon** (abschaltbar), etwa 30 Sekunden nachdem alles läuft.
- **Nach der Umstellung auf Sommer- bzw. Winterzeit** (abschaltbar), wenige Sekunden danach.
- **Auf Anforderung:** Kommt auf *Zeit anfordern* eine 1, wird sofort gesendet. Direkt am Gateway werden außerdem Leseanfragen auf die drei Adressen beantwortet (abschaltbar) – so holen sich viele Geräte nach einem Neustart die Zeit.
- **Von Hand** mit dem Knopf *Jetzt senden*; darunter steht, was wohin gesendet wurde.

Unter *Überblick* steht der nächste Abgleich, die Variable *Zuletzt gesendet* zeigt den letzten.

### Über KNX-Instanzen

Symcon bildet die Zeit-Datentypen je nach Version unterschiedlich ab. Der Uhrzeitgeber schreibt in eine Zahl-Variable den Zeitstempel und in eine Text-Variable die Zeit lesbar (`14:35:20`, `07.12.2026`). Kommt auf dem Bus nicht das Richtige an, die Anbindung *Direkt am KNX-Gateway* nehmen – dort baut der Uhrzeitgeber die Telegramme selbst.

## connect2KNX Appliance

Die Instanz **connect2KNX Appliance** bringt ein Hausgerät aus dem Symcon-Modul *Home Connect* auf den KNX-Bus – Waschmaschine, Trockner, Geschirrspüler, Backofen, Kaffeevollautomat und andere. Das Home-Connect-Modul führt die meisten Werte als Text mit einem langen Schlüssel und Zeiten in Sekunden. Hier wird daraus, was am Bus gebraucht wird. Eine Instanz je Gerät genügt.

Die Instanz sendet die Werte bei jeder Änderung und beantwortet Leseanfragen; das lässt sich je Wert mit dem Haken *Leseanfragen* abschalten. Was Home Connect ändern lässt, lässt sich auch vom Bus steuern, siehe [Steuern vom Bus](#steuern-vom-bus).

<a id="appliance-einrichten"></a>

### Einrichten

1. Instanz *connect2KNX Appliance* anlegen und das KNX-Gateway wählen.
2. Unter *Gerät und Anbindung* das **Home-Connect-Gerät** wählen. Der Gerätetyp wird erkannt, die Tabellen zeigen die Werte dieses Geräts und was es gerade meldet.
3. Im Zahnrad einer Zeile die **Gruppenadresse** eintragen oder mit *Auswählen* aus dem Adressbuch holen und einstellen, wie der Wert auf den Bus geht. Mit der ersten Adresse wird die Zeile *Aktiv*.
4. *Änderungen übernehmen*. **Werte senden** schickt zum Testen alles einmal auf den Bus.

Je benutzter Gruppenadresse liegt eine *connect2KNX Group Address* unter der Instanz und zeigt, was zuletzt auf dem Bus war – wie beim connect2KNX Device. Eine Status-Adresse steht als eigene Instanz „… (Status-GA)“ direkt darunter. Die Anbindung geht direkt über das KNX-Gateway, nicht über KNX-Instanzen.

<a id="appliance-werte"></a>

<a id="appliance-zusatz"></a>

### Werte

Angeboten wird, wozu die Home-Connect-Instanz eine Variable hat, auch wenn das Gerät gerade aus ist. Bereich 2 zeigt die Werte von Home Connect. Läuft, Fertig, Fehler, Start möglich, Programmende, Laufzeit, Wecker Restzeit und Wecker abgelaufen bildet das Modul selbst, sie stehen in Bereich 3 „Zusätzliche Werte (optional)“.

| Wert | Datentyp | Bedeutung |
|---|---|---|
| Ein/Aus | 1.001 | 1 = eingeschaltet; Standby und ausgeschaltet = 0 |
| Betriebszustand | 5.010 / 16.001 | 0 Inaktiv, 1 Bereit, 2 Startet später, 3 Läuft, 4 Pause, 5 Eingriff nötig, 6 Fertig, 7 Fehler, 8 Bricht ab |
| Läuft | 1.001 | 1 bei Läuft, Pause und Eingriff nötig – die Maschine ist belegt |
| Fertig | 1.001 | 1, solange das Gerät „Fertig“ meldet |
| Fehler | 1.005 | 1 bei Fehler |
| Tür offen | 1.019 | 1 = offen; zu und verriegelt = 0 |
| Tür verriegelt | 1.001 | 1 = verriegelt |
| Restzeit | 7.006 / 7.005 / 16.001 | Minuten (aufgerundet), Sekunden oder Text |
| Programmende | 16.001 | Uhrzeit als Text, z. B. „18:07“ |
| Laufzeit | 7.006 / 7.005 / 16.001 | tatsächliche Dauer von „Läuft“ bis „Fertig“ oder Abbruch, vom Modul gezählt |
| Fortschritt | 5.001 | 0–100 % |
| Wecker Restzeit | 7.006 / 7.005 / 16.001 | so lange dauert es noch, bis der Wecker am Gerät klingelt, vom Modul gezählt; Sekunden gehen alle 10 Sekunden weiter |
| Wecker abgelaufen | 1.001 | 1, solange der Wecker klingelt; 0 nach dem Quittieren, bei Löschen von Hand kommt keine 1 |
| Start möglich | 1.001 | 1, wenn das Gerät verbunden und bereit ist, Fernstart erlaubt ist und niemand am Gerät bedient |
| Verbunden | 1.001 | 1 = das Gerät ist erreichbar |
| Aktives Programm | 5.010 / 16.001 | feste Nummer, 0 = keines, oder Name |
| Gewähltes Programm | 5.010 / 16.001 | das am Gerät gewählte Programm, gleiche Nummern |

Optionen und Einstellungen je Gerät:

| Gerät | Werte | Datentyp |
|---|---|---|
| Alle | Kindersicherung, Fernstart erlaubt, Fernbedienung aktiv, Bedienung am Gerät, Innenbeleuchtung | 1.001 |
| Alle | Wecker (eingestellte Zeit, zählt nicht herunter) | wie Restzeit |
| Alle mit Programmen | Abgelaufene Zeit, Fertig in, Start in, Gesamtlaufzeit (geschätzt), Dauer | wie Restzeit |
| Waschmaschine | Waschtemperatur | 9.001 (°C) / 16.001 |
| | Schleuderdrehzahl | 7.001 / 16.001 |
| | Vorwäsche, Leiser waschen, varioSpeed, Bügelleicht, Intensiv Plus, Wasser Plus, Spülstopp, Einweichen, Miniload, Bedampfen, i-Dos 1 und 2 aktiv | 1.001 |
| | Extra Spülen, Antiflecken, Prozessphase | 5.010 / 16.001 |
| | Energieprognose, Wasserprognose | 5.001 |
| | Beladungsempfehlung | 14.051 (kg) |
| | i-Dos 1 und 2 Grundmenge | 7.001 (ml) |
| Trockner | Trockenziel, Feinanpassung, Knitterschutz | 5.010 / 16.001 |
| | Schontrocknen | 1.001 |
| Kaffeevollautomat | Stärke, Kaffeetemperatur | 5.010 / 16.001 |
| | Heißwassertemperatur | 9.001 (°C) / 16.001 |
| | Name des eigenen Getränks | 16.001 |
| | Füllmenge | 7.001 (ml) |
| | Doppelbezug | 1.001 |
| | Getränkezähler, Heißwasser | 12.001 |
| Backofen | Garraumtemperatur, Solltemperatur | 9.001 |
| | Nachgardauer | wie Restzeit |
| | Schnellaufheizen, Sabbat-Modus | 1.001 |
| Geschirrspüler | Intensivzone, Glanztrocknen, VarioSpeed Plus, Leise auf Abruf, Halbe Beladung, Extra trocken, Hygiene Plus, Eco-Trocknen, Zeolith-Trocknen | 1.001 |

Ein Waschtrockner bekommt die Werte von Waschmaschine und Trockner.

<a id="appliance-zahnrad"></a>

### Zahnrad: wie ein Wert auf den Bus geht

| Art | Einstellungen |
|---|---|
| Zeiten | Minuten, Sekunden, Text oder Zahl und Text zusammen; Form des Textes, je nach Wert: „1:17 h“, „77 min“, „noch 1:17 h“, beim Wecker „3 min“, „noch 3 min“, „2:30 min“ |
| Zustand, Programm, Listen | Zahl, Text oder beides; der Text lässt sich je Eintrag ändern (höchstens 14 Zeichen), die Spalte *So geht er auf den Bus* zeigt, was ankommt |
| Ein/Aus | umkehren |
| Gewähltes Programm | vom Bus gewähltes Programm sofort starten |
| Fortschritt | nach dem Programmende 100 %, solange „Fertig“ gemeldet wird, oder 0 % |
| Fertig | mindestens so lange auf EIN (Sekunden), 0 = aus |
| alle | Leseanfragen beantworten, bei steuerbaren Werten auch die Richtung |
| Fortschritt, Zeiten, Temperaturen | Filter „Wartezeit (Sekunden)“, 0 = aus |
| alle übrigen | Filter „Unverändert seit (Sekunden)“, 0 = aus |
| Fortschritt, Zeiten, Temperaturen | Filter „Mindeständerung“, 0 = aus |

Zahl und Text haben je eine eigene Gruppenadresse, Minuten und Sekunden auch. Der Datentyp einer eingetragenen Adresse ändert sich dadurch nie. Wird *Übergeben als* umgestellt, wird die Adresse des Felds geleert, das nicht mehr dazugehört.

Das Zahnrad hat je Aufgabe einen Rahmen: oben Übergabe und Gruppenadresse, darunter *Optionen*, *Nummern und Texte*, *Filter* und die *Erklärung*, was der Wert bedeutet. Der Stand steht in der Überschrift („Filter – ab 10 %“); wo nichts eingestellt ist, bleibt der Rahmen zu.

**Feste Nummern:** Programme und Listenwerte behalten ihre Nummer. Welche Nummer was bedeutet, steht im Zahnrad. AUS ist in jeder Liste die 0; meldet ein Gerät später etwas Neues, bekommt es die nächste freie Nummer.

### Steuern vom Bus

Die Spalte *steuerbar* zeigt mit „ja“, was Home Connect bei diesem Gerät ändern lässt. Mit einer Gruppenadresse lassen sich diese Werte vom Bus schalten. Soll ein Wert nur angezeigt werden, stellt man im Zahnrad die *Richtung* auf „Symcon → KNX“ – wie beim connect2KNX Device. Die Adressen ändern sich dadurch nicht.

| Eingetragen | Symcon → KNX | KNX ↔ Symcon (Vorgabe) |
|---|---|---|
| Wert | ← sendet | ⇄ schaltet und sendet |
| Wert und Status | Status ← sendet, die Wert-Adresse ist ohne Funktion und steht ohne Pfeil da | Wert → schaltet, Status ← sendet |

Wer sendet, beantwortet auch die Leseanfragen, wenn der Haken *Leseanfragen* gesetzt ist.

Gesteuert wird über die Zahl, nicht über den Text. Dazu kommen zwei reine Befehle:

| Befehl | Datentyp | Verhalten |
|---|---|---|
| Start/Stopp | 1.017 oder 1.010 | getrennte Adressen: nur eine 1 löst aus; eine Adresse: 1 = Start, 0 = Stopp |
| Pause/Weiter | 1.017 oder 1.001 | getrennte Adressen: nur eine 1 löst aus; eine Adresse: 1 = Pause, 0 = Weiter |

- **Voraussetzungen von Home Connect:** Am Gerät muss der Fernstart erlaubt sein, und es darf gerade niemand daran bedienen. Optionen lassen sich nur ändern, wenn das gewählte Programm sie hat.
- **Geht ein Befehl nicht, wird er verworfen** und nicht später nachgeholt. Danach geht der echte Wert auf den Bus, damit eine Anzeige nicht falsch stehen bleibt. Unter der Tabelle steht, was aus dem letzten Befehl geworden ist; auf Wunsch kommen nicht ausgeführte Befehle auch ins Log von Symcon.
- **Nur Schreib-Telegramme zählen.** Antworten auf Leseanfragen lösen nichts aus. Derselbe Befehl innerhalb von 3 Sekunden zählt einmal, bei mehreren Werten schnell hintereinander zählt der letzte, denn Home Connect erlaubt nur 1000 Anfragen am Tag.
- **Ein/Aus:** AUS heißt je nach Gerät ausgeschaltet oder Standby. Manche Geräte lassen sich über Home Connect nicht schalten.
- **Gewähltes Programm:** gleiche Nummern wie „Aktives Programm“. Mit *sofort starten* im Zahnrad beginnt das Gerät ohne Rückfrage – beim Kaffeevollautomaten auch ohne Tasse.

### Gut zu wissen

- **Nicht verbunden ist kein Fehler.** Manche Geräte trennen sich ausgeschaltet vom WLAN. Dann stehen *Verbunden* und *Ein/Aus* auf 0, der Zustand auf „Inaktiv“.
- **Werte gehen so weiter, wie Home Connect sie meldet**, ohne Verzögerung – außer im Zahnrad ist ein Filter eingestellt. Gesendet wird nur, wenn sich ein Wert ändert. Gehört eine Option nicht zum gewählten Programm, wird dafür nichts gesendet.
- **Filter:** Mit „Unverändert seit“ geht ein neuer Wert erst auf den Bus, wenn er so lange unverändert geblieben ist. Bei Werten, die laufend zählen (Fortschritt, Zeiten, Temperaturen), heißt er „Wartezeit“: Danach geht der aktuelle Wert raus, und springt er vorher zurück, gar nichts. Beispiel Fortschritt: Beim Start meldet Home Connect manchmal kurz noch die 100 % vom letzten Programm; 3 Sekunden fangen das ab. Eine Leseanfrage bekommt so lange den zuletzt gesendeten Wert. *Werte senden* und *Änderungen übernehmen* senden ohne Wartezeit.
- **Mindeständerung:** Manche Geräte melden den Fortschritt jede Sekunde. Mit 10 % geht nur noch jeder zehnte Schritt auf den Bus. 0 % und 100 %, bei Zeiten die 0 und der Endwert der Laufzeit gehen immer raus.
- **„Fertig“ nur kurz:** Ein Kaffeevollautomat meldet „Fertig“ oft nur für einen Augenblick. Mit *Mindestens auf EIN* bleibt es so lange stehen, dass eine Anzeige es zeigt; startet vorher ein neues Programm, geht es sofort auf AUS.
- **Von Home Connect noch nicht übernommen:** Meldet das Gerät Variablen, die dieses Modul nicht kennt, stehen sie im Formular in einem eigenen Bereich. Ein Bild davon im Forum hilft, sie zu ergänzen.
- **Laufzeit** beginnt bei 0, wenn „Läuft“ auf EIN geht, und bleibt nach „Fertig“ oder einem Abbruch bis zum nächsten Start stehen. Pausen zählen mit. Ist das Gerät zwischendurch nicht verbunden, bleibt sie stehen und zählt danach vom alten Start weiter; nach mehr als einer Stunde gilt es als neues Programm. *Gesamtlaufzeit (geschätzt)* kommt dagegen vom Gerät und zählt bei manchen herunter wie die Restzeit.
- **„Fertig“** kann ein Gerät auch nach einem Abbruch melden.
- **Programmende** ist eine Prognose des Geräts. Kleine Sprünge bis zwei Minuten ändern die Uhrzeit nicht. Steht eine Maschine am Schluss länger auf „1 Minute“, rückt die Uhrzeit nach.
- **Haken „Aktiv“:** Er geht mit der ersten Gruppenadresse von selbst an und ohne Adresse aus. Von Hand setzen lässt er sich nur, wenn eine Adresse eingetragen ist.
- **Haken „Aktiv“ entfernt:** Die Adresse bleibt eingetragen, gesendet wird nichts mehr, und die Group Address darunter verschwindet. Ist ihr Wert archiviert oder liegen eigene Objekte darunter, bleibt sie stehen; der Überblick weist darauf hin.
- **Dieselbe Adresse in zwei Zeilen:** Bei verschiedenem Datentyp steht es rot im Zahnrad, und die zweite Zeile benutzt die Adresse nicht. Bei gleichem Datentyp bleibt es beim blauen Hinweis.

## connect2KNX Presence

Die Instanz **connect2KNX Presence** ist ein virtueller Präsenz- oder Bewegungsmelder: Die echten Melder liefern nur die Bewegung, geschaltet wird hier. **Nachlaufzeit, Helligkeitsschwelle und Automatik lassen sich in der App ändern, ohne die ETS zu öffnen.** Das passt für KNX-Melder an KNX-Aktoren genauso wie für Funkmelder (Z-Wave, Zigbee) und Funklampen, auch gemischt.

### Einrichten

Ein Melder und eine Leuchte reichen. Alles andere ist optional.

| Abschnitt | Was |
|---|---|
| 1 · [Melder](#presence-melder) | Wer die Bewegung meldet |
| 2 · [Leuchten](#presence-leuchten) | Womit geschaltet wird |
| 3 · [Was passiert](#presence-was-passiert) | Bei Bewegung und nach dem Nachlauf, dazu die Nachlaufzeit |
| 4 · [Helligkeit](#presence-helligkeit) (optional) | Nur einschalten, wenn es dunkel ist |
| 5 · [Nicht einschalten, solange …](#presence-nicht-einschalten) (optional) | Zum Beispiel, wenn der Fernseher läuft |
| 6 · [Licht von Hand geschaltet](#presence-licht-von-hand-geschaltet) (optional) | Woran das zu erkennen ist und was dann gilt |
| 7 · [Später alles ausschalten](#presence-später-alles-ausschalten) (optional) | Nach längerer Zeit ohne Bewegung auch andere Leuchten |
| 8 · [Zu bestimmten Zeiten anders](#presence-zu-bestimmten-zeiten-anders) (optional) | Zum Beispiel nachts nur die Stufen |

Im Formular erscheint nur, was mit der aktuellen Auswahl auch wirkt. Fehlt noch etwas, trägt der Abschnitt ein ⚠, und im Überblick steht, was. Überall, wo eine Gruppenadresse *oder* eine Variable möglich ist, verschwindet das andere Feld, sobald eines ausgefüllt ist.

Am Ende jedes Abschnitts im Formular steht **Hilfe zu diesem Abschnitt** mit einer kurzen Erklärung je Feld. Der Knopf **In der Doku lesen** springt an die passende Stelle hier.

<a id="presence-melder"></a>

### Presence 1 · Melder

**Melder hinzufügen**, dann im Zahnrad ausfüllen: Gruppenadresse (1.001, auch aus dem Adressbuch) oder Variable in Symcon, dazu *Nachlaufzeit startet*.

**Alle Melder zusammen wirken wie einer:** Einer genügt zum Einschalten, und jede Bewegung an einem davon startet die gemeinsame Nachlaufzeit neu. Je Melder wird nur eingestellt, wie sein Signal zu verstehen ist. Soll einer etwas anderes tun, dafür eine zweite Instanz anlegen.

| Der Melder | Nachlaufzeit startet |
|---|---|
| sendet bei jeder Bewegung EIN. Ob kurz danach AUS kommt, ist egal | *bei jedem EIN* (Vorgabe) |
| bleibt auf EIN, solange jemand da ist (viele Funkmelder und Präsenzmelder) | *erst beim AUS*, sonst geht das Licht aus, obwohl noch jemand im Raum ist |

**Unsicher?** Einmal durch den Raum gehen und den Wert des Melders beobachten: Geht er schnell wieder auf AUS, oder bleibt er auf EIN?

**Einstellungen am Melder selbst:** eigene Helligkeitsschwelle aus und eigene Nachlaufzeit so kurz wie möglich. Dann kommt jede Bewegung an, und Zeit und Helligkeit werden hier eingestellt.

<a id="presence-leuchten"></a>

### Presence 2 · Leuchten

Nur, *womit* geschaltet wird: **Leuchte hinzufügen**, dann im Zahnrad ausfüllen, *KNX-Aktor* (Schalten und Status 1.001, Dimmwert 5.001) oder *Variable in Symcon* (EIN/AUS oder Helligkeit). Höchstens 6. Ohne Status-Adresse erkennt das Modul nur von Hand Geschaltetes, das über dieselbe Schalt-Adresse läuft.

<a id="presence-was-passiert"></a>

### Presence 3 · Was passiert

Jede Leuchte aus Abschnitt 2 steht hier von selbst in der Tabelle, zuerst auf EIN bei Bewegung und AUS nach dem Nachlauf. Wer nichts Besonderes will, muss nichts ändern. Im Zahnrad lässt sich je Leuchte wählen: *EIN*, *AUS*, *Dimmwert* oder *bleibt, wie sie ist*. Beispiel:

| Leuchte | Bei Bewegung | Nach dem Nachlauf |
|---|---|---|
| Spots | Dimmwert 40 % | AUS |
| Wandlampe | EIN | Dimmwert 10 % (Orientierungslicht) |
| Stufen-LED | bleibt, wie sie ist | AUS |

- **Dimmwert** gibt es bei Leuchten mit einer Dimmwert-Adresse (5.001) oder einer Helligkeits-Variable.
- **EIN bei einer dimmbaren KNX-Leuchte** schaltet nur ein, wie hell, entscheidet der Aktor. War sie vorher durch Presence gedimmt, gehen 100 % hinaus, sonst bliebe sie so dunkel.
- **KNX-Szene statt Leuchten:** getrennt wählbar für „Bei Bewegung“ und „Nach dem Nachlauf“. Zur Auswahl stehen alle Szenen, die unter einem [Szenen-Aktor](#connect2knx-scene-actuator) hängen. Wird die Szene später geändert, gilt das hier sofort mit.
- **Leuchten, die schon an sind:** Mit *nicht anfassen* (Vorgabe) bleibt an, was jemand anderes eingeschaltet hat, z. B. die Abendbeleuchtung. Das gilt auch, wenn sie erst dazukommt, während Presence die Leuchte schon an hat, sofern das EIN auf der Schalt-Adresse der Leuchte kommt. Mit *mit übernehmen* geht nach dem Nachlauf alles aus. Dafür braucht die Leuchte ihre Status-Adresse. Wird „von Hand“ über den Status erkannt (Abschnitt 6), entfällt diese Einstellung.
- Das Feld ist nur da, wo Presence selbst Leuchten schaltet. Laufen bei Bewegung und nach dem Nachlauf KNX-Szenen und schaltet auch keine Ausnahme Leuchten, ist es ausgeblendet.
- **Nachlaufzeit:** Voreinstellung in Sekunden (daneben steht, wie viele Minuten das sind) und der Bereich, in dem sie sich in der App ändern lässt. Eine Änderung in der App bleibt bestehen, bis im Formular eine andere Voreinstellung übernommen wird.

<a id="presence-helligkeit"></a>

### Presence 4 · Helligkeit

In Lux (9.004 oder Variable) mit Schwelle, oder Hell/Dunkel als EIN/AUS. Am besten eine allgemeine Helligkeit, nicht die des Melders, denn der misst die eigene Lampe mit.

**Bei genug Tageslicht ausschalten** (ab Werk aus): Ist es durchgehend lange genug heller als die zweite Schwelle, geht das Licht aus, auch wenn noch jemand da ist. Die Schwelle muss höher sein als die zum Einschalten. Von Hand eingeschaltetes Licht bleibt an.

**Rollläden:** Sind alle eingetragenen zu, gilt der Raum als dunkel. Ist einer offen, zählt die Helligkeit. Die Liste erscheint, sobald bei *Helligkeit kommt von* etwas gewählt ist.

**Nur Rollläden**, ganz ohne Helligkeit: bei *Helligkeit kommt von* **nur Rollläden** wählen.

- Alle zu: Bei Bewegung geht das Licht an.
- Mindestens einer offen: Das Licht bleibt aus.
- Position noch unbekannt: Das Licht bleibt aus. Wie Presence sie erfährt, steht unter [Abgleich mit dem Bus](#presence-abgleich).
- *Bei genug Tageslicht ausschalten* heißt dann: Wird ein Rollladen geöffnet, geht das Licht nach den eingestellten Minuten aus.

<a id="presence-nicht-einschalten"></a>

### Presence 5 · Nicht einschalten, solange …

Einträge wie „Fernseher ist EIN“. Solange einer zutrifft, schaltet Bewegung das Licht nicht ein. Ist das Licht schon an, gilt je Eintrag **Licht ausschalten**:

- **nach letzter Bewegung** (Vorgabe): Das Licht geht nach dem Nachlauf aus, wie sonst auch.
- **nach fester Zeit:** 0 bis 300 Sekunden, 0 = sofort. Dann passiert schon jetzt, was sonst nach dem Nachlauf passiert. Beispiel Flur: Geht die LED-Treppe an, gehen die Strahler gleich aus.

Zur festen Zeit:

- Sie läuft, sobald der Eintrag zutrifft, auch wenn noch Bewegung da ist.
- Trifft er vorher nicht mehr zu, verfällt sie.
- Ist der Nachlauf früher fertig, geht das Licht schon damit aus.
- Treffen mehrere Einträge zu, gilt die kürzeste Zeit.
- Von Hand eingeschaltetes Licht bleibt an.

Trifft kein Eintrag mehr zu und ein Melder mit „erst beim AUS“ steht noch auf EIN, geht das Licht wieder an. Bei Meldern mit „bei jedem EIN“ geht es mit der nächsten Bewegung an.

<a id="presence-licht-von-hand-geschaltet"></a>

### Presence 6 · Licht von Hand geschaltet

Am Status einer Leuchte ist nur zu sehen, dass sie an ist, nicht wer sie eingeschaltet hat. Eine Abendbeleuchtung sieht genauso aus wie ein Tastendruck. Deshalb ist wählbar, was als „von Hand“ zählt:

| Von Hand erkennen | Wirkung |
|---|---|
| nicht benutzt (Vorgabe) | Presence kümmert sich nur um das, was es selbst eingeschaltet hat |
| über einen Taster-Eingang | Der Taster sendet auf eine **eigene Adresse** (1.001, nicht die der Leuchte) oder schreibt eine Variable, und Presence schaltet die Leuchten. **Taster sendet EIN:** Die Leuchten gehen an wie bei Bewegung. **Taster sendet AUS:** Alle Leuchten gehen aus. |
| über den Status der Leuchten | Jede Änderung zählt als von Hand, auch durch eine Zeitschaltung oder Szene |

Der Schalter **Licht** in der App geht immer. Ist dieser Abschnitt nicht benutzt, gilt: **Auf EIN geschaltet** wirkt er wie eine Bewegung. **Auf AUS geschaltet** bleibt das Licht aus, solange jemand im Raum ist. Sonst gelten die beiden folgenden Einstellungen auch für ihn.

- **Von Hand eingeschaltet:** *nach dem Nachlauf ausschalten*, *bleibt an, bis jemand ausschaltet* oder *schaltet nach einer festen Zeit aus*.
- **Feste Zeit:** 10 Sekunden bis 4 Stunden, gezählt ab dem Einschalten.
  - Ist dann niemand mehr da, geht das Licht gleich aus.
  - Ist noch jemand da, bleibt es an und geht nach dem Nachlauf aus. Jede weitere Bewegung verlängert das, wie sonst auch.
  - Noch einmal EIN am Taster oder in der App startet die Zeit von vorne, AUS schaltet jederzeit aus.
  - Die Zeit sollte länger sein als der Nachlauf. Ist sie kürzer, geht das Licht erst nach dem Nachlauf aus.
  - *Später alles ausschalten* mit den Leuchten aus Abschnitt 2 kann das Licht vorher ausschalten, wenn so lange niemand da war.
  - Beispiel: Zeit 15 Minuten, Nachlauf 1:10 Minuten. War die letzte Bewegung nach 14:30 Minuten, geht das Licht nach 15:40 Minuten aus.
- **Von Hand ausgeschaltet:** *bleibt aus, solange jemand im Raum ist* (z. B. zum Fernsehen; als leer gilt der Raum, wenn eine ganze Nachlaufzeit lang keine Bewegung war) oder *nach kurzer Pause wieder automatisch*. Die Pause reicht, um den Raum zu verlassen, ohne dass das Licht gleich wieder angeht.
- **Wird eine Leuchte am Taster ausgeschaltet,** den Presence nicht kennt, bleibt sie aus, bis niemand mehr da ist. Ist dieser Abschnitt nicht benutzt, gilt das nur für Licht, das Presence eingeschaltet hat. Hatte es jemand selbst eingeschaltet, schaltet die nächste Bewegung wieder ein. Mit *über den Status der Leuchten* gilt „Von Hand ausgeschaltet“ für beides, auch ohne Taster-Eingang. Bei mehreren Leuchten zählt es, sobald die letzte aus ist.

<a id="presence-später-alles-ausschalten"></a>

### Presence 7 · Später alles ausschalten

Für Leuchten, die gern vergessen werden. Beispiel Flur: Die Strahler gehen bei Bewegung an und nach 3 Minuten aus. Was sonst noch jemand eingeschaltet hat, bleibt zunächst an und geht erst aus, wenn 15 Minuten niemand da war.

- **Leuchten aus Abschnitt 2:** wahlweise auch ausschalten, dann auch die, die jemand anderes eingeschaltet hat.
- **Zusätzlich ausschalten:** je Zeile eine Gruppenadresse (1.001) oder Variable. Gesendet wird *AUS*, für Zentral-Adressen, die mit EIN ausschalten, *EIN*.
- Die Zeit muss länger sein als die Nachlaufzeit. Jede Bewegung startet sie neu. Ohne vorherige Bewegung passiert nichts.

<a id="presence-zu-bestimmten-zeiten-anders"></a>

### Presence 8 · Zu bestimmten Zeiten anders

Nur für Ausnahmen. Ohne Eintrag gilt immer Abschnitt 3, und nach einer Ausnahme gilt er von selbst wieder. Beispiel:

| Gilt | Bei Bewegung | Nach dem Nachlauf | Nachlaufzeit |
|---|---|---|---|
| 22:00 bis 06:00 | Stufen-LED ein | alles aus | 1 min |
| solange Nacht gemeldet ist | Spots 70 % · Wandlampe ein | wie immer | wie immer |

- **Gilt:** *von … bis …* (auch über Mitternacht, zweimal dieselbe Uhrzeit heißt den ganzen Tag), *solange Nacht gemeldet ist* oder *solange Tag gemeldet ist*. Tag/Nacht kommt von KNX oder aus einer Variable, z. B. von der [Wetterstation](#connect2knx-weather-station), selbst erkennt Presence das nicht.
- **Treffen mehrere Zeilen zu,** gilt die obere.
- **Nur eintragen, was anders ist:** Alles andere bleibt auf „wie immer“ und folgt Abschnitt 3.
- **Eine Leuchte, die nur in der Ausnahme angeht** (hier die Stufen-LED), steht in Abschnitt 3 am besten auf *bleibt, wie sie ist* und nach dem Nachlauf auf *aus*. Sonst bliebe sie an, wenn die Ausnahme endet, während sie noch leuchtet.
- **Wechsel, während Licht an ist:** *bei der nächsten Bewegung umstellen*, *sofort umstellen* oder *erst, wenn niemand mehr da war*. Ist niemand da und noch ein Orientierungslicht an, wird es sofort angepasst.

<a id="presence-ueberblick"></a>

### Was dieser Melder macht

Der *Überblick* unten im Formular fasst alle Abschnitte in einer Tabelle zusammen (ab Build 268), mit den eigenen Namen und Zeiten. So ist schnell zu sehen, ob der Melder tut, was er soll. Beispiel:

| | Erkannt | Aktion |
|---|---|---|
| | Bewegung eines Melders erkannt | Spots EIN · Spiegel EIN |
| aber | Helligkeit über eingestelltem Wert (50 lx) | Licht bleibt AUS |
| oder | „Badewanne“ steht auf EIN | Licht bleibt AUS |
| | Keine Bewegung innerhalb 5:00 min (Nachlauf) | Spots AUS · Spiegel AUS |
| | Nacht (22:00 – 06:00): Bewegung eines Melders erkannt | Spots 10 % |
| | Alle Leuchten von Hand ausgeschaltet | bleibt AUS bis zum Ende des Nachlaufs (5:00 min) |
| | Licht von Hand eingeschaltet | bleibt EIN, bis es von Hand ausgeschaltet wird |
| | Keine Bewegung innerhalb 15:00 min | Lüfter AUS |

- **aber / oder:** Jede dieser Bedingungen genügt, damit Bewegung das Licht nicht einschaltet.
- Was nicht benutzt wird, hat keine Zeile. Bei einer Ausnahme steht nur, was anders ist.
- Nachlaufzeit und Helligkeit sind die Werte, die gerade gelten, auch wenn sie in der App geändert wurden.
- Die Tabelle zeigt den gespeicherten Stand. Nach „Änderungen übernehmen“ das Formular neu öffnen.

### Variablen für die App

| Variable | Bedeutung |
|---|---|
| Automatik | aus = die Melder schalten weder ein noch aus, das Licht bleibt, wie es ist |
| Nachlaufzeit | in Sekunden, gilt sofort, auch für einen laufenden Nachlauf; nicht für Ausnahmen mit eigener Zeit |
| Einschalten unter | Schwelle in Lux, nur mit einer Quelle in Lux |
| Licht | an, solange eine der Leuchten an ist; zugleich Schalter, wirkt wie von Hand geschaltet |
| Letzter Grund | warum zuletzt geschaltet wurde oder nicht, z. B. „Bewegung, nicht eingeschaltet: zu hell (120 lx)“ |

<a id="presence-abgleich"></a>

### Abgleich mit dem Bus

Presence hört nur mit. Bei Gruppenadressen sendet es in genau drei Fällen von sich aus eine **Leseanfrage**, je Adresse einmal:

- nach „Änderungen übernehmen“
- nach einem Start von Symcon
- nach einem Update des Moduls

So weiß es gleich, was gerade gilt, z. B. ob eine Leuchte an ist oder ein Rollladen zu. Danach fragt es nicht mehr ab, sondern übernimmt jede Änderung vom Bus.

- **Abgefragt werden:** Status der Leuchten, Helligkeit, Tag/Nacht, Rollläden und die Einträge aus Abschnitt 5.
- **Nie abgefragt werden:** Melder und Taster.
- **Kommt keine Antwort,** bleibt der letzte bekannte Zustand, bis das Gerät von selbst etwas meldet. In der ETS fehlt dann meist das L-Flag an dem Gerät, dem der Wert gehört.
- **Hat Presence eine Adresse noch nie gehört,** gilt sie als unbekannt: Es wird eingeschaltet, nur bei *nur Rollläden* bleibt das Licht aus. Wird eine Adresse geändert, ist ihr alter Wert vergessen.
- **Oben im Formular** steht dazu „gesendet … Abgleich (Leseanfrage)“.
- **Leseanfragen beantwortet Presence nicht,** denn die Werte gehören den anderen Geräten.

Über KNX-Instanzen gibt es keinen Abgleich, dort kennt Symcon die Werte schon.

### Verhalten

- **Zu hell oder ein Eintrag aus Abschnitt 5 verhindert zunächst nur das Einschalten.** Ist das Licht schon an, läuft der Nachlauf weiter und das Licht geht danach aus. Früher geht es mit „Bei genug Tageslicht ausschalten“ bzw. in Abschnitt 5 „nach fester Zeit“.
- Steht ein Melder mit „erst beim AUS“ noch auf EIN und wird es dunkel oder fällt ein Eintrag weg, geht das Licht dann an.
- Ist die Helligkeit noch unbekannt, wird eingeschaltet. Ein Rollladen ohne Wert zählt als offen. Bei *nur Rollläden* bleibt das Licht dann aus.
- Meldet eine Leuchte gleich nach dem Schalten etwas anderes, wartet Presence kurz ab. Kommt keine neue Meldung, gilt diese.
- Ganz oben im Formular steht, wann die letzte Bewegung war und wann das Licht ausgeht.

## connect2KNX Weather Station

Die Instanz **connect2KNX Weather Station** gibt Wetterdaten aus Symcon als KNX-Wetterstation auf den Bus. Woher die Werte kommen, ist egal – eine Wetterstation im Netzwerk, eigene Fühler, ein Wetterdienst: Man wählt je Messwert die Variable in Symcon (Quelle) und das Ziel auf dem Bus. Ausgefüllt wird nur, was vorhanden ist.

Anbindung wie bei den Aktoren: *Direkt am KNX-Gateway* (Gruppenadressen, mit Auswahl und Vorschlägen aus dem [KNX-Adressbuch](#connect2knx-address-book)) oder *Über KNX-Instanzen*.

**Aufbau des Formulars:** *1 · Messwerte*, *2 · Helligkeit*, *3 · Dämmerung und Tag/Nacht*, *4 · Eigene Messwerte*, *5 · Schwellwerte* und *Erweitert: Senden und Überwachung*. Jede Überschrift zählt auf, was benutzt wird („1 · Messwerte – 6 von 10: …“, „5 · Schwellwerte – 2: Windalarm, Frost“, „nicht benutzt“). Ist schon ein Messwert eingerichtet, ist beim Öffnen alles zugeklappt; neu ist *1 · Messwerte* offen. Am Ende jedes Abschnitts steht zugeklappt **Hilfe zu diesem Abschnitt**, der Knopf darin öffnet die passende Stelle hier.

<a id="wetter-messwerte"></a>

### Weather Station 1 · Messwerte

| Messwert | Datentyp | Hinweis |
|---|---|---|
| Außentemperatur | 9.001 | °C |
| Luftfeuchte | 9.007 | % |
| Luftdruck | 9.006 | Quelle in hPa oder Pa – auf den Bus geht Pa |
| Windgeschwindigkeit, Windböen | 9.005 | Quelle in km/h oder m/s – auf den Bus geht m/s |
| Windrichtung | 5.003 | Grad |
| Regen | 1.005 | ja/nein (bei einer Zahl als Quelle: größer 0 = Regen) |
| Regenmenge | 9.026 | l/m² |
| UV-Index | 5.010 | |
| Sonnenstrahlung | 9.022 | W/m² |
| Helligkeit (bis zu vier Fühler) | 9.004 | Lux |
| Dämmerung | 9.004 | Mittelwert aller Fühler oder ein bestimmter |
| Tag/Nacht | 1.024 | aus der Dämmerung |
| In Betrieb | 1.011 | Lebenszeichen in festem Abstand |

Eine Quelle ohne Ziel auf dem Bus ist erlaubt – der Wert dient dann nur den Schwellwerten.

*Quelle liefert* erscheint erst mit einer Quelle, der Abstand für *In Betrieb* erst mit einer Adresse dafür.

<a id="wetter-helligkeit"></a>

### Weather Station 2 · Helligkeit

Fühler 1 ist immer da; mit dem Haken *Weiteren Fühler hinzufügen* kommen bis zu drei dazu. Jeder bekommt einen eigenen Namen (*Terrasse*, *Süd* …), der im Überblick und bei den Schwellwerten erscheint.

<a id="wetter-daemmerung"></a>

### Weather Station 3 · Dämmerung und Tag/Nacht

Sinkt der Dämmerungswert auf *Nacht bei höchstens* (Standard 10 Lux), wird Nacht gemeldet, ab *Tag bei mindestens* (30 Lux) wieder Tag – jeweils erst, wenn der Wert so lange ansteht wie eingestellt (60 s). Gesendet wird Nacht = 1, auf Wunsch umgekehrt.

Die Felder für die Grenzen erscheinen, sobald Tag/Nacht eine Adresse hat.

<a id="wetter-eigene"></a>

### Weather Station 4 · Eigene Messwerte

Für alles Weitere (CO₂, Taupunkt, Bodenfeuchte …) gibt es eine Liste. **Messwert hinzufügen** legt eine Zeile an, das Zahnrad daran öffnet Name, Quelle, Datentyp und Gruppenadresse mit Auswahl aus dem Adressbuch. Zur Wahl stehen 1 Bit, Prozent, Zähler, Ganzzahlen mit 2 und 4 Byte sowie Gleitkomma mit 2 und 4 Byte; der Wert wird unverändert gesendet. Ein anderer Datentyp leert die Gruppenadresse, wenn der Wert damit anders auf den Bus käme.

Jeder eigene Messwert steht gleich bei den Schwellwerten zur Wahl. Wird er umbenannt, folgen die Schwellwerte.

<a id="wetter-schwellwerte"></a>

### Weather Station 5 · Schwellwerte

Jede Zeile der Liste macht aus einem Messwert eine 1-Bit-Meldung, etwa *Windalarm*, *Frost* oder *Regenmeldung*. Es gibt beliebig viele, auch mehrere zum selben Messwert. Bearbeitet wird jede Zeile über ihr Zahnrad.

- **EIN ab / AUS bis:** Ab der oberen Grenze geht die Meldung an, erst bei der unteren wieder aus. Dazwischen bleibt sie, wie sie ist. Die Grenzen gelten in der Einheit der Quell-Variable (Wind in km/h, wenn die Quelle km/h liefert). Bei Regen ja/nein: oben 1, unten 0.
- **EIN nach / AUS nach:** So viele Sekunden muss der Wert ununterbrochen über bzw. unter der Grenze liegen. Für eine Windböe, die keinen Alarm auslösen soll, oder damit eine Markise nach dem Wind nicht sofort wieder ausfährt.
- **Bei EIN senden:** 1 oder 0 – je nachdem, was der Empfänger erwartet.
- **Sperren:** optionaler 1-Bit-Eingang. Solange dort eine 1 anliegt, sendet der Schwellwert nichts; nach der Freigabe kommt der aktuelle Zustand.

<a id="wetter-senden"></a>

### Weather Station · Erweitert: Senden und Überwachung

- **Messwerte bei Änderung:** schon bei kleinen, bei mittleren oder nur bei großen Änderungen – gemessen am zuletzt gesendeten Wert. Das bedeutet z. B. bei der Temperatur 0,2 / 0,5 / 1 °C, bei der Feuchte 1 / 2 / 5 %, beim Luftdruck 0,5 / 1 / 2 hPa, beim Wind 0,5 / 1 / 2 m/s, bei der Windrichtung 10 / 20 / 45°, bei Helligkeit, Strahlung und eigenen Messwerten 5 / 10 / 20 %.
- **Messwerte regelmäßig:** alle 1 bis 60 Minuten, unabhängig von Änderungen. Steht beides auf *nein*, gibt es die Werte nur auf Abfrage.
- **Schwellwerte und Tag/Nacht wiederholen:** Viele Jalousieaktoren überwachen einen Windalarm und erwarten ihn regelmäßig.
- **Leseanfragen** werden direkt am Gateway mit dem aktuellen Wert beantwortet (abschaltbar).
- Nach *Änderungen übernehmen* und nach dem Start von Symcon wird alles einmal gesendet; der Knopf **Alles jetzt senden** tut das von Hand.

#### Wenn eine Quelle ausfällt

Liefert eine Quelle nichts mehr (Batterie leer, Internet-Dienst gestört), bleibt ihr letzter Wert stehen – auf dem Bus sieht das aus wie gleichbleibendes Wetter. Die Wetterstation meldet das unter *Überblick* und im Meldungsfenster, sobald eine Quelle länger als eingestellt (Standard 1 Stunde) keinen neuen Wert geschrieben hat. **Gesendet wird unverändert weiter.** Wer mit einem Schwellwert etwas schützt (Markise, Dachfenster), sollte das bei der Wahl der Quelle bedenken.

In einer Anlage mit echter Wetterstation eigene Gruppenadressen verwenden – zwei Geräte, die auf dieselbe Adresse senden, überschreiben sich gegenseitig.

## connect2KNX Variable

Die Instanz **connect2KNX Variable** verbindet genau eine Variable in Symcon mit dem KNX-Bus – in eine oder in beide Richtungen. Damit wird jeder Wert eines beliebigen Geräts zu einem KNX-Wert, ohne Skript und ohne Ereignisse: der Sollwert eines Thermostats, der Zustand einer Funksteckdose, ein Zählerstand, ein Titeltext. Eine Instanz koppelt einen Wert.

**Aufbau wie der Zahnrad-Dialog im connect2KNX Device:** Eine neue Instanz zeigt zuerst nur das Feld **Variable des Geräts** (und den Knopf **Experte**). Ist die Variable gewählt, ist alles vorbereitet, ein Satz unter der Variable sagt, was gewählt wurde. Darunter:

- **1 · … als Wert (Datentyp)** – Datentyp, Gruppenadressen und Richtung
- **2 · Hört auch auf (Zentral, Gruppen)** – weitere Adressen, nur hören. Fehlt bei *nur Gerät → KNX*.
- **Erweitert: Umrechnung und Senden** – die Überschrift nennt nur, was es mit Datentyp und Richtung auch gibt, z. B. *Erweitert: Umrechnung* bei *nur KNX → Gerät*.

Am Ende jedes Abschnitts steht zugeklappt **Hilfe zu diesem Abschnitt** mit einer kurzen Erklärung je Feld. *In der Doku lesen* öffnet die passende Stelle hier. Zu sehen sind immer nur Felder, die mit Datentyp und Richtung auch wirken.

<a id="variable-anbindung"></a>

### Variable · Variable und Anbindung

Eine Instanz verbindet genau eine Variable mit dem Bus.

Datentyp und Richtung werden aus der Variable gewählt, z. B. Kommazahl in % nur lesbar → 9.007 Luftfeuchte, Richtung nur Gerät → KNX; Ganzzahl in % von 0 bis 255 wie die Hue-Helligkeit → 5.001 Prozent mit Umrechnung Faktor 0,3922, also 255 = 100 %.

**Woher der Vorschlag für den Datentyp kommt:** aus der Darstellung der Variable – oder, bei Variablen mit einem klassischen Profil, aus dem Profil (ab Build 154): Einheit, Minimum, Maximum und Auswahlliste. Eine Lautstärke in % wird so 5.001, eine Wiedergabesteuerung mit Auswahlliste 5.010. Nach dem Namen der Variable wird nie entschieden.

**Variable ohne Einheit** (z. B. ein Messwert „Value“ aus MQTT): Dann kommen mehrere Datentypen in Frage – geraten wird nicht. Oben steht **„Bitte wählen“**, ein Satz dazu und der Knopf **Datentyp-Helfer …**; die Adressfelder sind gesperrt, bis ein Datentyp gewählt ist. Wer den Datentyp kennt, wählt ihn direkt. Der Helfer fragt in Alltagssprache: *Was ist „Value“?* (Temperatur, Leistung, Energie/Zählerstand, Spannung, Prozent … oder *etwas anderes*), wo nötig *In welcher Einheit?* (z. B. W oder kW) – bei *etwas anderes* zählt, was in der ETS an der Gruppenadresse steht (2 Byte 9.xxx, 4 Byte 14.xxx …). Ein grüner Satz zeigt das Ergebnis, **Übernehmen** setzt den Datentyp. Angeboten wird nur, was zur Variable passt. Erkannt werden Einheiten großzügig (W, kW, kWh, Wh, V, A, Hz, lx/Lux, °C, m/s, km/h, ppm … – groß oder klein, mit oder ohne Leerzeichen).

Stehen schon Adressen da, wenn die Variable gewechselt wird, ändert sich der Datentyp nicht von selbst – es erscheint nur „Vorschlag aus der Variable: …“ mit **Übernehmen** (ein anderer Datentyp kann die Adressen leeren). **Experte** zeigt das ganze Formular leer, z. B. um zuerst die Gruppenadresse aus dem Adressbuch zu holen; gemerkt wird das nicht.

**Einrichten mit dem Adressbuch – zwei Wege:**

- **Weg 1, alles aus dem Adressbuch:** Instanz anlegen (Variable wählen oder *Experte*), neben *Name dieser Instanz* auf **Aus Adressbuch wählen** klicken, die Gruppenadresse suchen und übernehmen. Damit sind in einem Schritt der Name der Instanz (er heißt dann wie die Gruppenadresse in der ETS), die Gruppenadresse sowie Datentyp und Einheit gesetzt. **Was dort schon eingetragen war, wird überschrieben.** Kennt die ETS zu der Adresse keinen Datentyp (oder einen, den der Connector nicht anbietet), bleibt der Datentyp stehen und ein Hinweis bittet darum, ihn zu wählen.
- **Weg 2, eigener Name:** Soll die Instanz anders heißen als die Gruppenadresse, gibt man ihr beim Anlegen (oder oben im Formular) ihren Namen, wählt Datentyp und Einheit und übernimmt den Vorschlag neben der Gruppenadresse – siehe [KNX-Adressbuch](#connect2knx-address-book).

Bei beiden Wegen gilt: Auch der Name gilt erst mit *Änderungen übernehmen*. Mit *Änderungen verwerfen* bleibt der alte.

<a id="variable-wert"></a>

### Variable 1 · Wert

- **Datentyp:** Muss zur Gruppenadresse in der ETS passen.
- **Gruppenadresse Wert:** Auf dieser Adresse kommt der Wert vom Bus. Ohne Status-Adresse geht er auch auf ihr hinaus.
- **Gruppenadresse Status (optional):** Ist sie eingetragen, meldet das Gerät seinen Wert nur dort, wie ein KNX-Aktor. Das Feld gibt es bei *in beide Richtungen*. Bei *nur Gerät → KNX* reicht eine Adresse; steht dort schon eine Status-Adresse, bleibt sie sichtbar und der Wert geht auf sie.
- **Richtung:** siehe [Richtung und Status](#richtung-und-status).

### Datentyp

Gewählt wird in zwei Stufen: erst der Haupttyp, dann die Bedeutung – Nummer vorne wie in der ETS, z. B. „9.007 – Luftfeuchte (%)“. Zur Wahl stehen rund 180 Datentypen; dieselbe Liste nutzt auch der connect2KNX Device. Gibt es keinen passenden, nimmt man den allgemeinen Eintrag ganz oben (z. B. „9.* – 2-Byte Gleitkommawert“); er wird genauso übertragen.

| Haupttyp | Beispiele | Passende Variable |
|---|---|---|
| 1 – Schalten, Melden | 1.001 Schalten, 1.008 Auf/Ab, 1.017 Auslöser | Boolean |
| 5 – Prozent, Zähler | 5.001 Prozent, 5.003 Winkel, 5.010 Zähler | Zahl |
| 7, 8, 12, 13 – Ganzzahlen | Zähler, Zeiten, Energie | Zahl |
| 9, 14 – Gleitkomma | Temperatur, Lux, Leistung, Spannung | Zahl |
| 16 – Text | 14 Zeichen je Telegramm, längere Texte siehe unten | Text |
| 17 – Szene | 17.001 Szenennummer, 18.001 Szene abrufen | Zahl 1–64 |
| 20 – Betriebsart | 20.105 Klima/Heizung: 0 Auto, 1 Heizen, 3 Kühlen, 9 Nur Lüfter, 14 Trocknen | Zahl |
| 232 – Farbe | 232.600 RGB | Zahl (Farbwert) |

Passt der Typ der Variable nicht zum Datentyp, steht das unter *Überblick*.

### Text länger als 14 Zeichen

Ein Text-Telegramm fasst in KNX 14 Zeichen. Beim Datentyp Text steht in Abschnitt 1 unter *Richtung* deshalb der Block **Text länger als 14 Zeichen** – im [connect2KNX Device](#connect2knx-device) im Zahnrad jeder Text-Zeile genauso. Kürzere Texte gehen unverändert auf den Bus.

| Langer Text | Was auf den Bus geht |
|---|---|
| **Kürzen mit „...“** (Vorgabe) | Die ersten 11 Zeichen und drei Punkte: aus „Bohemian Rhapsody Live at Wembley“ wird „Bohemian Rh...“ |
| **Seiten im Wechsel** | Der Text wird an Wortgrenzen in Seiten zu höchstens 14 Zeichen geteilt („Bohemian“ · „Rhapsody Live“ · „at Wembley“). Seite 1 geht sofort raus, die nächsten folgen im Abstand *Nächste Seite nach (Sekunden)*. Nach den eingestellten *Durchläufen* bleibt Seite 1 stehen; 0 heißt dauernd. |

- **Zusätze weglassen** entfernt vor dem Kürzen oder Teilen Klammern samt Inhalt – „(Remastered 2011)“, „[Live]“ – und „feat. …“. Der Haken ist anfangs aus, damit kein Text ungefragt verändert wird.
- **Beispiel im Formular:** Unter den Feldern steht ein Beispieltext und fett, was mit den gewählten Einstellungen daraus wird. Die Zeile ändert sich mit jeder Einstellung.
- **Neuer Text:** beginnt sofort mit Seite 1, ein laufender Wechsel endet. Wird die Variable nur aktualisiert und der Text ist derselbe, läuft der Wechsel ungestört weiter.
- **Leseanfrage:** Die Antwort ist Seite 1, danach laufen die übrigen Seiten noch einmal durch – ein Display, das nach einem Neustart abfragt, bekommt so den ganzen Text.
- Der Block erscheint nur, wenn gesendet wird (nicht bei *nur KNX → Gerät*).
- **Testen:** „Jetzt senden“ (Device) und „Wert jetzt senden“ (Variable) schicken Seite 1 und lassen die übrigen Seiten laufen, wie bei einem neuen Text.

### Richtung und Status

- **In beide Richtungen:** Ändert sich die Variable, geht der Wert auf den Bus; kommt ein Wert vom Bus, wird er in die Variable geschrieben. Ein Schleifenschutz verhindert, dass ein Wert vom Bus gleich wieder zurückgesendet wird.
- **Nur Gerät → KNX:** Die Variable wird gesendet, Telegramme vom Bus bleiben ohne Wirkung.
- **Nur KNX → Gerät:** Die Variable folgt dem Bus, gesendet wird nichts.

Geschrieben wird in die Variable über ihre Aktion (so, als würde man sie in der Visualisierung bedienen); hat sie keine, wird der Wert direkt gesetzt.

**Status-Adresse (optional):** Leer heißt: alles läuft über eine Gruppenadresse (einen eigenen Schalter dafür gibt es nicht mehr). Mit Status-Adresse verhält sich die Instanz wie ein Aktor: Was auf der ersten Adresse ankommt, geht an die Variable – und der Wert der Variable wird auf der Status-Adresse gemeldet. Das ist die übliche Aufteilung, wenn ein Taster schaltet und eine Anzeige den Zustand zeigt.

<a id="variable-hoert-auch"></a>

### Variable 2 · Hört auch auf

Wie in der ETS, wo man an ein Objekt mehrere Gruppenadressen hängt: In der Liste unter **2 · Hört auch auf (Zentral, Gruppen)** stehen Adressen, die die Variable zusätzlich setzen – Zentral-Aus, Gruppenadressen. Wie in der ETS haben sie **denselben Datentyp** wie die Gruppenadresse oben, und ihr Wert landet einfach in der Variable. Auf diesen Adressen wird **nur gehört**, nie gesendet und nie auf Leseanfragen geantwortet. Für Szenen gibt es den [connect2KNX Szenenaktor](#szenen).

| Spalte | Bedeutung |
|---|---|
| Gruppenadresse | über **Aus Adressbuch hinzufügen …** (das Fenster zeigt nur Adressen mit passendem Datentyp) oder im Feld **oder Gruppenadresse eintippen** + **Hinzufügen** – einheitlich geschrieben (31 2 46 → 31/2/46); doppelte und ungültige werden nicht angehängt, ein Satz unter dem Feld sagt warum. Über KNX-Instanzen: Auswahl einer KNX-Instanz + **Hinzufügen**, die Liste zeigt dann den Namen der Instanz |
| Name im Adressbuch | füllt das Modul; „– nicht im Adressbuch –“, wenn die Adresse dort fehlt |

- Die Liste wirkt bei *in beide Richtungen* und *nur KNX → Gerät*.
- **Einträge aus früheren Builds** mit anderem Datentyp (z. B. Szene), *Hört auf Wert* oder *Gerät bekommt* bleiben stehen, sind aber **gesperrt**: Zeile rot mit Grund, im Überblick ein Satz, was zu tun ist. Die Instanz läuft weiter, nur dieser Eintrag wird nicht benutzt. Gelöscht wird nichts von selbst.
- **Rückmeldung:** Mit separater Status-Adresse meldet die Instanz den neuen Zustand dort, sobald das Gerät geschaltet hat. Ohne Status-Adresse wird – wie bei einem Aktor ohne Statusobjekt – nichts gesendet; auf die Hauptadresse zu senden würde andere Geräte an dieser Adresse mitschalten. Wer Zentraladressen nutzt, sollte deshalb eine Status-Adresse eintragen.

<a id="variable-erweitert"></a>

### Variable · Erweitert

- **Faktor und Versatz** (nur für Zahlen): Wert auf dem Bus = Wert der Variable × Faktor + Versatz, in der Gegenrichtung umgekehrt. Beispiel: Variable 0–255, Bus 0–100 % → Faktor 0,392.
- **Nachkommastellen der Variable** (nur bei Datentypen, die ganze Zahlen übertragen): *automatisch* (Standard), *runden* oder *abschneiden*. Automatisch schneidet bei Zählern ab (alle 12.x und 13.x) und rundet sonst – so wird aus 99,96 % wie erwartet 100 %, ein Zählerstand aber sinkt nie. Abschneiden heißt: aus 59506,97 kWh wird 59506, und erst beim Sprung auf 59507,00 geht 59507 auf den Bus. Verglichen und gesendet wird immer die ganze Zahl; jede Zahl geht nur einmal raus.
- **Bei Änderung senden:** EIN (Standard) oder AUS. AUS bedeutet: nur zyklisch. Ist auch das zyklische Senden aus, geht der Wert nur noch auf Leseanfrage auf den Bus.
- **Senden ab einer Änderung von:** Mindestabstand zum zuletzt gesendeten Wert – wahlweise als **fester Wert** in der Einheit auf dem Bus (z. B. 1 W) oder in **Prozent vom gesendeten Wert** (z. B. 5 %: bei zuletzt 20 °C ab 1 °C); 0 = jede Änderung. Bei Werten um null besser ein fester Wert (Prozent von 0 ist 0 – dann geht jede Änderung raus). Auslöser (1.017) und Szenen werden bei jeder Aktualisierung gesendet, auch mit demselben Wert.
- **Als 0 senden unter:** Liegt der Wert der Variable näher an 0 als diese Zahl, geht 0 auf den Bus – z. B. der Standby-Verbrauch einer Wallbox (bei 5 W: alles zwischen −5 und +5 W wird 0, auch kleine Minuswerte). Gilt für jedes Senden (bei Änderung, zyklisch, nach dem Start, Leseanfragen) und für den Wert, wie er in Symcon steht – vor Faktor und Versatz. Zuerst wird auf 0 gesetzt, dann mit „Senden ab einer Änderung von“ verglichen: Schwankt der Standby, geht nach der ersten 0 nichts mehr raus. Die Variable selbst bleibt unverändert. Nur bei Zahlen, nicht bei „nur KNX → Gerät“; 0 = aus.
- **Zyklisch senden:** Abstand in Sekunden, bis 3600; 0 = aus.
- Bei **„nur KNX → Gerät“** sendet die Variable nicht – „Bei Änderung senden“, „Senden ab einer Änderung von“, „Als 0 senden unter“, „Zyklisch senden“, „Leseanfragen beantworten“ und „Nachkommastellen der Variable“ sind dann ausgeblendet, ebenso die Status-Adresse.
- **Nach „Änderungen übernehmen“** gleicht die Instanz einmal von selbst ab, damit Bus und die Variable „Wert“ sofort stimmen – beim ersten Mal und immer dann, wenn sich Datentyp, Adresse, Variable oder Richtung geändert haben (nicht bei Änderungen am Verhalten): Geht der Wert des Geräts auf den Bus, wird er gesendet; wird nur vom Bus zum Gerät abgeglichen, wird er dort abgefragt. Auslöser und Szenen werden dabei nicht gesendet.
- **Nach dem Start von Symcon:** nichts tun, den Wert der Variable senden (wenn das Gerät den Wert hat: „in beide Richtungen“, „nur Gerät → KNX“) oder den Wert vom Bus abfragen (nur bei „nur KNX → Gerät“ – dann gehört der Wert einem anderen KNX-Gerät). Wie bei einem echten KNX-Aktor: Wer den Wert hat, beantwortet Leseanfragen und fragt nie selbst ab.
- **Leseanfragen** werden direkt am Gateway mit dem Wert der Variable beantwortet (abschaltbar) – mit separater Status-Adresse dort, sonst auf der einen Adresse. Bei „nur KNX → Gerät“ wird nicht geantwortet.
- Die Knöpfe **Wert jetzt senden** und **Wert vom Bus abfragen** tun dasselbe von Hand. Abfragen gibt es nur bei „nur KNX → Gerät“ – sonst hat das Gerät den Wert und beantwortet Leseanfragen. Eine ältere Einstellung „abfragen“ bei einer anderen Richtung gilt als „nichts tun“.

### Variablen

Unter der Instanz steht **Wert** – das, was zuletzt auf der Gruppenadresse gesendet oder empfangen wurde, mit der Einheit des Datentyps. Mit separater Status-Adresse kommt **Status** dazu. Bei Kommazahlen legt *Nachkommastellen der Anzeige* (0 bis 3) fest, wie genau sie dargestellt werden – auf den Bus geht immer der genaue Wert. Wann sich etwas getan hat, zeigt der Zeitstempel. Im Objektbaum steht bei der Instanz die Gruppenadresse.

**„Wert“ schalten wie am Gerät:** Bei Schalten (1 Bit) und 1-Byte-Werten (Dimmwert, Position …) lässt sich *Wert* bedienen – als Schalter bzw. Schieberegler. Das wirkt wie eine Handbetätigung am Gerät: Geschaltet wird die gekoppelte Variable, der Connector meldet danach wie gewohnt auf den Bus, und *Wert* zeigt den neuen Stand. Voraussetzung: Die gekoppelte Variable hat eine Aktion, und ihr Wert geht auf den Bus (nicht „nur KNX → Gerät“). Ist *Bei Änderung senden* aus, geht der Wert erst mit dem nächsten zyklischen Senden raus. Zähler, Leistung, Text, Auslöser usw. bleiben reine Anzeige, *Status* immer.

**Datentyp ändern** leert Gruppenadresse und Status-Adresse (bzw. die gewählten KNX-Instanzen), wenn der Wert dadurch anders auf dem Bus ankommt – in der Zeile unter dem geleerten Feld steht rot „Geleert – Datentyp geändert (war …)“, unter der Auswahl ein Hinweis. Bei gleicher Kodierung (z. B. 9.001 → 9.004) bleiben sie stehen.

Anbindung wie bei den Aktoren: *Direkt am KNX-Gateway* (Gruppenadressen, mit Auswahl und Vorschlägen aus dem [KNX-Adressbuch](#connect2knx-address-book)) oder *Über KNX-Instanzen* – dann wird die Variable mit der Variable einer vorhandenen KNX-Instanz gekoppelt.

## connect2KNX Device

**connect2KNX Variable** verbindet **eine** Variable mit einer Gruppenadresse. **connect2KNX Device** macht dasselbe für ein **ganzes Gerät**: Player, Wallbox, Zähler, Steckdose – alles, was in Symcon als Instanz mit Variablen steckt. So wird aus einem Gerät, für das es kein KNX-Gateway zu kaufen gibt, ein Teilnehmer am Bus.

### Einrichten

1. Ein neuer Device zeigt zuerst nur **Gerät (Instanz)** (und **Experte**). Instanz wählen – ihre Variablen stehen **gleich in der Liste**, je Zeile mit passendem Datentyp und Richtung, alle **ohne Haken**. *Experte* zeigt das ganze Formular leer.
2. Bei den Variablen, die genutzt werden sollen, beim **Zahnrad** die Gruppenadressen eintragen – **eine leere Adresse heißt: wird nicht benutzt**. Mit der ersten Adresse geht **„Aktiv“** von selbst an.
3. *Änderungen übernehmen*.

<a id="device-geraet"></a>

### Device · Gerät und Anbindung

Ein Device ist immer für ein Gerät, also eine Instanz in Symcon.

- Oben im Bereich *Gerät und Anbindung* steht neben der Auswahl des Geräts **Gerät öffnen** – der Knopf öffnet die Einstellungen der Mutter-Instanz. Ist das Gerät ein Dummy-Modul, gibt es ihn nicht: das hat keine Einstellungsseite, Links legt man im Objektbaum an, und das Device liest sie beim nächsten Öffnen ein. Einen Knopf zur einzelnen Variable gibt es nicht: Symcons Fenster einer Variable bietet über *Ort* den ganzen Objektbaum an. Wird eine Variable trotzdem verschoben (z. B. im Objektbaum), ist ihre Zeile gesperrt, bis sie wieder unter dem Gerät liegt.
- Neben *Name dieser Instanz* steht **Name vom Gerät übernehmen**: Ein Klick, und der Device heißt wie das gewählte Gerät (z. B. „Wohnzimmer“) – danach lässt sich der Name im Feld weiter ändern. Von selbst ändert er sich nie, auch nicht, wenn das Gerät später umbenannt wird.

**Gerät wechseln:** Solange keine Gruppenadresse eingetragen ist, einfach ein anderes Gerät wählen – die Liste baut sich neu auf. Mit Adressen ist das Feld gesperrt; für ein anderes Gerät einen neuen connect2KNX Device anlegen oder mit **„Alle Gruppenadressen löschen …“** die Adressen entfernen (im Adressbuch bleiben sie).

**Nur die Variablen der Eltern-Instanz:** Ein Device ist für die Variablen **einer** Instanz (das Gerät oben). Im Zahnrad steht die Variable fest – Variablen aus dem übrigen Objektbaum lassen sich nicht dazuholen. Zeilen aus früheren Builds mit einer Variable, die nicht zum Gerät gehört, werden **nicht benutzt**: ohne Gruppenadressen verschwinden sie, mit Gruppenadressen stehen sie gesperrt da („gehört nicht mehr zum Gerät“), bis sie mit „Zeile löschen …“ entfernt werden. Nichts geht auf den Bus, es gibt keine Group Address dafür.

#### Einzelne Werte aus verschiedenen Instanzen: Dummy-Instanz mit Links

Manche Geräte kommen nicht als eine Instanz mit vielen Variablen, sondern als viele Instanzen mit je einem Wert – z. B. eine Heizung über MQTT, je Fühler ein „MQTT Server Gerät“ mit einer Variable „Value“. Für einen oder zwei Werte reicht je eine [connect2KNX Variable](#connect2knx-variable). Sollen viele davon zusammen wie ein Gerät laufen:

1. In Symcon eine **Dummy-Instanz** anlegen, z. B. „Heizung“.
2. Darunter je Wert einen **Link** auf die Variable anlegen und ihn benennen, wie er heißen soll („Puffer oben“, „Puffer Mitte“ …). Links kosten keine Variablen.
3. Im connect2KNX Device die Dummy-Instanz als **Gerät** wählen – die Links stehen in der Liste wie Variablen (ohne Haken), neue Links kommen beim nächsten Öffnen dazu.

Gearbeitet wird mit der Variable, auf die der Link zeigt; Name und Reihenfolge kommen vom Link. In der Liste steht z. B. „Puffer Mitte (Link auf 51210)“, im Zahnrad „Variable: Puffer Mitte – Link auf Value (51210)“, die Group Address der Zeile heißt beim Anlegen wie der Link. Es zählen nur Links direkt unter dem Gerät. Was nicht passt, wird übergangen, und ein Satz oben in der Liste sagt es: Links auf eine Instanz, ein Skript oder eine Kategorie („zeigt nicht auf eine Variable“), Links ins Leere und ein zweiter Link auf dieselbe Variable.

**Link später umgebogen:** Zeigt ein Link auf eine andere Variable, bleibt die Zeile bei der bisherigen und ist **gesperrt** – die neue Variable kann einen ganz anderen Typ haben, und an einer benutzten Adresse ändert sich der Datentyp nie von selbst. Liste („Link zeigt woanders hin“) und Überblick sagen es; das Device merkt das Umbiegen sofort. Die gesperrte Zeile markieren und „Zeile löschen …“ – beim nächsten Öffnen steht die neue Variable des Links ohne Haken in der Liste. Wird ein Link gelöscht, gehört seine Variable nicht mehr zum Gerät: ohne Adressen verschwindet die Zeile, mit Adressen ist sie gesperrt.

#### Geräte, die ihre Variablen selbst beschreiben

Manche Module sagen von sich aus, was ihre Variablen sind – über die connect2KNX-Schnittstelle. Wählt man so ein Gerät, steht unter der Auswahl ein kleiner Block mit dem Symbol der Schnittstelle, dem Namen des Geräts und dem Satz **„connect2KNX-Schnittstelle erkannt und genutzt.“** Dasselbe Symbol steht klein ganz vorn in der ersten Zeile des Formulars – so sieht man es auch bei zugeklapptem Bereich.

- **Der Datentyp ist schon passend vorgeschlagen,** auch dort, wo sonst „Bitte wählen“ stünde – etwa bei einem Betriebszustand, der als Zahl gemeldet wird.
- **Im Zahnrad steht bei Zuständen und Auswahlen, was die Zahlen bedeuten:** „0 = Offline · 1 = Kein Fahrzeug · 3 = Lädt …“. Das braucht man, um im Bedienpanel den Zahlen wieder Texte zuzuordnen. Die Liste kommt bei jedem Öffnen frisch vom Gerät. Links steht immer die Zahl, die beim gewählten Datentyp auf den Bus geht.
- **Betriebsart einer Klimaanlage:** Zur Wahl stehen zwei Datentypen. **20.105** ist der KNX-Standard und bei jeder Klimaanlage gleich (0 Auto, 1 Heizen, 3 Kühlen, 9 Nur Lüfter, 14 Trocknen), das Device übersetzt in beide Richtungen. Mit **5.010** gehen die Zahlen des Geräts unverändert auf den Bus. Umstellen leert die Gruppenadressen der Zeile. Kommt mit 20.105 eine Betriebsart vom Bus, die das Gerät nicht hat (z. B. 6 = AUS), passiert nichts, das Debug vermerkt es. Ein- und Ausschalten hat eine eigene Variable.
- **Werte, die der Datentyp nicht kann:** Zählt ein Gerät mit −1, steht auf dem Bus eine freie Zahl, die das Modul nennt. Nennt es keine, wird der Wert nicht gesendet. Das Zahnrad sagt, welche Werte es betrifft.
- **Einheiten:** Kennt connect2KNX die Einheit nicht, wird nichts geraten. Dann steht im Zahnrad „Bitte wählen“, und der Helfer hilft bei der Auswahl.
- **Sonst bleibt alles wie gewohnt:** Gruppenadressen trägt man selbst ein, neue Zeilen sind ohne Haken, und der Vorschlag lässt sich im Zahnrad ändern. Zeilen, die schon eine Gruppenadresse haben, behalten ihren Datentyp.
- **Fenster, Rollläden und Markisen:**
  - **Öffnung** (Gerät zählt 0 % = zu): Im Zahnrad steht das Feld **Zählweise auf dem Bus**. Vorgabe ist *0 % = offen, 100 % = zu (wie Rollladen)*, passend zum Auf/Ab-Taster. Aus 30 % Öffnung werden auf dem Bus 70 %, umgerechnet wird in beide Richtungen, auch bei Status, Leseanfragen und „Hört auch auf“. Mit *0 % = zu, 100 % = offen (wie das Gerät)* geht der Wert unverändert auf den Bus. „Wert“ der Group Address darunter zeigt immer, was auf dem Bus ist.
  - **Fahrbefehl:** 1.008, 0 = AUF / öffnen, 1 = AB / schließen.
  - **Stopp:** 1.007, jedes Telegramm hält an, egal ob 0 oder 1. Vorgabe ist *KNX → Symcon*, damit ein Halt an diesem Antrieb keine anderen auf derselben Adresse anhält. Er wird nie abgefragt und nach einem Neustart nie gesendet, auch die Test-Knöpfe lassen ihn aus.
- **Bekommt ein Modul die Schnittstelle erst später,** übernehmen Zeilen ohne Gruppenadresse beim nächsten Öffnen den passenden Datentyp. Selbst gewählte Datentypen bleiben, gespeichert wird mit „Änderungen übernehmen“.
- **Ändert ein Gerät später seine Angaben** (etwa nach einem Update des Moduls), fällt das beim Öffnen des Formulars auf: Für jede Variable mit Gruppenadresse, zu der das Gerät inzwischen etwas anderes angibt und deren Datentyp dadurch nicht mehr passt, steht ein Hinweis im Überblick und im Zahnrad der Zeile – mit dem Datentyp, der jetzt passen würde. Geändert wird nichts von selbst; mit „OK“ im Zahnrad und „Änderungen übernehmen“ ist der Hinweis erledigt. Zeilen ohne Gruppenadresse übernehmen den neuen Vorschlag einfach.

Für Geräte ohne Schnittstelle ändert sich sonst nichts. Wer selbst Module schreibt: Die Schnittstelle ist in [SCHNITTSTELLE.md](SCHNITTSTELLE.md) beschrieben – eine Methode, die nur beschreibt, ohne Abhängigkeit zu connect2KNX.

<a id="device-schnell"></a>

### Device · Schnell einrichten

Hier stehen nur die Gruppenadressen, die man wirklich braucht. Eintragen, *Änderungen übernehmen*, fertig. Alles andere steht darunter in der Liste [Alle Variablen und Feintuning](#device-variablen).

Was hier steht, kommt auf zwei Wegen zustande:
- **Vom Gerät vorgeschlagen:** Hat das Modul die [connect2KNX-Schnittstelle](SCHNITTSTELLE.md), stehen gleich die passenden **Funktionen** da, siehe die Tabelle unten.
- **Selbst ausgewählt (ab Build 262):** Mit jedem Gerät, auch ohne Schnittstelle. Siehe [Auswahl und Standard](#device-auswahl).

Das schlägt connect2KNX von selbst vor:

| Gerät | Funktion | Datentyp |
|---|---|---|
| Markise, Rollladen, Fenster | AUF/AB (lang drücken) | 1.008 |
| | Stopp (kurz drücken) | 1.007 |
| | Position anfahren, Rückmeldung Position | 5.001 |
| | Lamellen stellen, Rückmeldung Lamellen | 5.001 |
| | Beschattung, Automatik | 1.001 |
| | Zur Anzeige: Fährt gerade, Geschlossen | 1.002 |
| | Zur Anzeige: Störung | 1.005 |
| Musik-Player | Lautstärke: wie Licht dimmen (lang drücken) | 3.007 |
| | Lautstärke: in % setzen | 5.001 |
| | Wiedergabe je Taste: Play, Pause, Stopp, nächster und voriger Titel | 1.001 |
| | Wiedergabe: alle Befehle auf einer Adresse | 5.010 |
| | Stumm | 1.001 |
| | Favorit, Quelle | 5.010 |
| | Zur Anzeige: Titel, Interpret | 16.001 |
| Wallbox | Laden erlaubt | 1.001 |
| | Soll-Ladeleistung, Soll-Ladestrom | 9.024 (kW), 14.056 (W), 14.019 (A) |
| | Lademodus, Phasenwahl | 5.010 |
| | Ladelimit | 5.001 |
| | Zur Anzeige: Fahrzeug verbunden, Lädt gerade, Kabel verriegelt | 1.002 |
| | Zur Anzeige: Aktuelle Ladeleistung | 9.024 (kW), 14.056 (W) |
| | Zur Anzeige: Energie Ladevorgang, Zählerstand | 13.013 (kWh) |
| | Zur Anzeige: Zustand, Aktive Phasen | 5.010 |
| | Zur Anzeige: Ladestand Fahrzeug | 5.001 |
| | Zur Anzeige: Störung | 1.005 |
| Klimaanlage | Ein/Aus, Eco, Turbo, Leise | 1.001 |
| | Betriebsart | 20.105 |
| | Solltemperatur | 9.001 |
| | Lüfterstufe, Lamellen, Sonderbetrieb | 5.010 |
| | Zur Anzeige: Raumtemperatur, Außentemperatur | 9.001 |
| | Zur Anzeige: Betriebszustand | 5.010 |
| | Zur Anzeige: Fenster offen | 1.002 |
| | Zur Anzeige: Störung | 1.005 |

- Was sich steuern lässt, hat bei Player, Wallbox und Klimaanlage immer auch eine Adresse für die Rückmeldung.
- **Lautstärke wie Licht dimmen:** Ein normaler Dimm-Taster reicht. Lang drücken macht lauter oder leiser, loslassen stoppt.
- **Wiedergabe:** entweder je Taste eine Adresse oder alle Befehle auf einer. Bei der einen Adresse entscheidet die Zahl, was passiert, z. B. für ein Display. Welche Zahl was bedeutet, steht im Zahnrad. Die einzelnen Tasten sind dieselben wie unter [Feste Werte per Taster](#device-feste-werte) und erscheinen hier, sobald das Modul nennt, welche Zahl „Play“ ist.
- Die Funktionen von Wallbox und Klimaanlage erscheinen hier, sobald ihr Modul die Rollen dafür nennt, ebenso Stumm, Favorit und Quelle beim Player und Lamellen, Beschattung, Automatik, „Fährt gerade“ und „Geschlossen“ beim Antrieb. Bis dahin lassen sich die Variablen selbst auswählen.
- Vorgeschlagen wird nur, was das Gerät hat und was sich gerade steuern lässt. Eine leere Adresse heißt: wird nicht benutzt.
- **Eine Adresse für beides:** Soll dieselbe Gruppenadresse schalten und melden, bleibt „Rückmeldung“ leer. Steht sie in beiden Feldern, geht jeder Wert vom Taster noch einmal auf den Bus. Ein blauer Hinweis am Feld sagt es.
- Es sind dieselben Adressen wie in der Liste darunter. Ändern lassen sie sich oben oder im Zahnrad. Gespeichert wird mit *Änderungen übernehmen*.
- Solange nichts eingetragen ist, ist der Bereich aufgeklappt, danach zugeklappt. Die Überschrift zählt mit, z. B. „2 von 4 Adressen eingetragen“.
- Hat ein Gerät eine Funktion doppelt, z. B. zwei Positionen, wird sie nicht vorgeschlagen. Beide lassen sich aber selbst auswählen.
- Tempo beim Dimmen, feste Werte je Taste oder „Hört auch auf“ stehen im Zahnrad der Zeile.

<a id="device-auswahl"></a>

**Auswahl und Standard (ab Build 262):** Der Bereich darunter zeigt alle Variablen des Geräts mit einem Haken. Wer eine anhakt, bekommt oben sofort ihre Adressfelder. Welche das sind, folgt aus der Variable:

| Variable | Felder |
|---|---|
| Ein/Aus, steuerbar | Schalten, Rückmeldung |
| Auswahl, steuerbar | Wählen, Rückmeldung |
| Prozent, steuerbar | wie Licht dimmen, in % setzen, Rückmeldung |
| andere Zahl, steuerbar | setzen, Rückmeldung |
| nur lesbar | Anzeige |

- **Nummern:** Jede Variable hat eine feste Nummer. Sie steht in der Auswahl, oben an der Überschrift und in der Liste [Alle Variablen und Feintuning](#device-variablen). Lücken heißen: Es gibt noch mehr, das nicht ausgewählt ist. Gilt eine Überschrift für mehrere Variablen, stehen dort alle, z. B. „4–6 · Zur Anzeige“.
- **Funktion** nennt die Überschrift und in wenigen Worten, was sie tut, z. B. „Per Taster fahren – hoch und runter mit dem Jalousie-Taster“. **Adressfelder** zeigt die Felder, mit denselben Worten wie oben. **Variable** nennt die Variable des Geräts mit ihrer ID.

- Schlägt das Gerät etwas vor, sind diese Haken schon gesetzt. Sie lassen sich auch wegnehmen.
- Bekommt eine Variable im Zahnrad eine Gruppenadresse, kommt ihr Haken von selbst.
- Ein Haken weniger löscht nichts: Eingetragene Adressen bleiben in der Liste und gelten weiter.
- Steht dort „erst im Zahnrad den Datentyp wählen“, kann connect2KNX ihn nicht sicher erkennen. Nach der Wahl erscheinen die Felder.

**Als Standard speichern:** Für mehrere gleiche Geräte, z. B. zehn Leuchten. Das erste Device einmal fertig einrichten und speichern. Jedes neue Device mit dem gleichen Gerät zeigt danach dieselben Felder, es fehlen nur noch die Gruppenadressen.
- Gespeichert werden die Auswahl, die Datentypen und die Einstellungen aus dem Zahnrad, z. B. das Dimmtempo. Gruppenadressen sind nie dabei, auch nicht die aus „Hört auch auf“.
- Ein Standard gilt für **dasselbe Modul und dieselbe Geräteart**. Markise und Rollladen haben je einen eigenen, auch wenn sie aus demselben Modul kommen.
- Was ein Gerät nicht hat, wird übersprungen, z. B. die Farbe bei einer weißen Leuchte.
- Ist ein Standard gespeichert, steht darunter, ob das Device ihm **entspricht** oder davon **abweicht**. Nur bei einer Abweichung gibt es Knöpfe:
  - **Standard durch dieses Device ersetzen:** So wie hier sollen ab jetzt alle neuen Devices aussehen. Vorhandene ändern sich dadurch nicht.
  - **Dieses Device an den Standard anpassen:** holt den Standard in dieses Device. Gespeichert ist das erst mit *Änderungen übernehmen*, so steht es auch darunter. Gruppenadressen werden dabei nie gelöscht, auch Datentyp und Richtung der Zeilen mit Adresse bleiben. Was eine Adresse hat, bleibt oben stehen, auch wenn es im Standard nicht mehr vorkommt.
- **Standard woanders geändert:** Vorhandene Devices ändern sich nie von selbst. Würde der neue Standard dort etwas ändern, steht es in der Überschrift von „Schnell einrichten“ und darin in Blau, mit Namen der Variablen. *Dieses Device an den Standard anpassen* holt ihn, *So lassen* blendet den Hinweis aus, bis der Standard noch einmal geändert wird.
- Abgelegt wird er im [connect2KNX Address Book](#adressbuch-standards). Ohne Address Book gibt es keinen Standard, die Auswahl im Device geht trotzdem.

<a id="device-variablen"></a>

### Device · Alle Variablen und Feintuning

Die Liste zeigt jede Variable des Geräts und im Zahnrad jede Einstellung dazu: Dimmtempo, feste Werte per Taster, „Hört auch auf“, wann gesendet wird. Sie ist zugeklappt, sobald unter [Schnell einrichten](#device-schnell) etwas steht.

**Spalten der Liste:**
- **Aktiv:** schaltet eine Variable ab, ohne ihre Adressen zu verlieren. Das geht nur hier, nicht im Zahnrad.
- **Schnell einr. #:** die Nummer der Variable unter „Schnell einrichten“. Jede hat eine, auch wenn sie dort nicht ausgewählt ist, siehe [Auswahl und Standard](#device-auswahl).
- **wofür:** was man am Bus mit der Variable macht, z. B. „Taster AUF/AB“ oder „Anzeige“. Nur bei Geräten mit connect2KNX-Schnittstelle.
- **steuerbar:** „ja“ = lässt sich vom Bus aus ändern, „–“ = nur lesbar.
- **jetzt:** der Wert beim Öffnen des Formulars. Bei Auswahl und Zustand steht die Zahl davor, z. B. „3 · Lädt“.
- **Gruppenadresse:** was eingetragen ist, mit Pfeil wie in der Spalte „Info“ (→ vom Bus zum Gerät, ← vom Gerät auf den Bus, ⇄ beides), z. B. „→ 15/3/104 · Status ← 15/3/204“ oder „⇄ 31/4/1 · Dimmen → 31/4/3 · Pause → 31/4/11“. Die Adresse ohne Namen ist die für den Wert. Passt nicht alles in die Spalte, steht es vollständig im Zahnrad. Bei Anbindung über KNX-Instanzen heißt die Spalte „KNX-Instanz“.
- **Leseanfragen:** Haken an = das Device beantwortet Leseanfragen zu dieser Zeile. Dieselbe Einstellung steht im Zahnrad. Bei „KNX → Symcon“ hat sie keine Wirkung, dort besitzt das KNX-Gerät den Wert. Nur direkt am Gateway.
- **Archiv:** siehe unten bei den archivierten Variablen. Nur direkt am Gateway.

Die Spalte **„Archiv“** (direkt am Gateway) zeigt, ob bei einer Group Address dieser Zeile die Variable „Wert“ archiviert wird: „Wert“, „Status“ oder „beide“; leer heißt kein Archiv. Sie ist nur eine Anzeige – ein- und ausgeschaltet wird die Archivierung wie immer in Symcon an der Variable, connect2KNX tut das nie selbst. Sie zeigt vorab, bei welchen Zeilen sich der Haken „Aktiv“ nicht einfach entfernen lässt (siehe unten).

**Reihenfolge der Liste:** nach der Nummer, also wie unter „Schnell einrichten“: zuerst die bekannten Funktionen, dann die übrigen Variablen wie beim Gerät – nach der Position, die das Gerät seinen Variablen gegeben hat (bei einem Gerät aus Links: die der Links), bei gleicher Position nach Namen. Hat das Gerät keine Positionen vergeben, alphabetisch.

**Group Addresses unter dem Device** (direkt am Gateway): Zu jeder Zeile mit Haken **„Aktiv“** legt das Device beim Übernehmen je Adresse aus Abschnitt 1 eine kleine Instanz **connect2KNX Group Address** unter sich an – mit der Variable „Wert“, die zeigt, was auf dieser Adresse auf dem Bus ist, und mit Richtung und Adresse in der Spalte „Info“ des Objektbaums (siehe [connect2KNX Group Address](#connect2knx-group-address)). Die Regel ist einfach: **„Aktiv“ an = die Zeile wird benutzt, und ihre Group Address ist da. „Aktiv“ aus = die Group Address ist weg** (wirksam mit „Änderungen übernehmen“); die Zeile bleibt mit ihren Einstellungen in der Liste, und beim erneuten Setzen wird die Group Address neu angelegt. (Bis Build 166 gab es dafür einen eigenen Haken „Anzeigen“. Wer ihn abgehakt hatte, bekommt die Group Addresses seiner aktiven Zeilen mit dem Update.)

**Reihenfolge im Objektbaum:** Beim Anlegen bekommt die Instanz die Position ihrer Gerätevariable (bei einem Gerät aus Links: die des Links) – die Group Addresses stehen dann wie die Variablen beim Gerät. Hat das Gerät keine Positionen vergeben, gilt die Reihenfolge der Liste. Danach gehört die Position dir; schon angelegte Instanzen werden nicht umsortiert (Haken „Aktiv“ raus, übernehmen, wieder rein legt sie neu an).

**Archivierte Variablen und eigene Objekte löscht connect2KNX nie von selbst.** Wird die Variable „Wert“ einer Group Address archiviert, lässt sich bei ihrer Zeile der Haken „Aktiv“ nicht entfernen und die Adresse im Zahnrad nicht löschen: Der Haken springt zurück bzw. die Adresse bleibt eingetragen, und ein Fenster nennt die Variable mit Nummer und sagt, wie es weitergeht – zuerst in Symcon die Archivierung abschalten (der Knopf im Fenster öffnet die Variable), danach geht es. Eine Adresse nur zu *ändern* ist erlaubt, dieselbe Group Address zieht mit. Dasselbe gilt, wenn unter einer Group Address eigene Objekte liegen (ein Ereignis, ein Skript): erst verschieben oder löschen. Bleibt doch einmal eine archivierte Group Address ohne Zeile zurück – etwa weil die Variable beim Gerät verschwunden ist oder die Zeile schon vor Build 167 nicht mehr aktiv war –, bleibt sie stehen; der Überblick meldet sie, gelöscht wird dann nur per Knopf mit Rückfrage. Die Archivierung selbst schaltet connect2KNX nie ein oder aus.

**Die Liste zeigt immer die ganze Instanz.** Hat ein Gerät 10 Variablen und es werden 4 genutzt, stehen alle 10 in der Liste, 4 davon mit Haken – sollen später 2 mehr genutzt werden, reichen 2 Haken. Es gibt keinen Papierkorb und kein „Neu einlesen“: Beim Öffnen des Formulars gleicht sich die Liste selbst ab.
- **Neue Variablen** (und neue Links, siehe oben) kommen **ohne Haken** dazu – am Bus ändert sich nichts.
- **Die Haken folgen den Adressen:** Bekommt eine Zeile im Zahnrad ihre erste Gruppenadresse, geht „Aktiv“ an; werden alle Adressen geleert, geht der Haken aus. Ohne Gruppenadresse (bzw. KNX-Instanz) lässt er sich nicht setzen, er springt zurück. Eine Zeile mit Adressen, bei der „Aktiv“ bewusst weggenommen wurde, bleibt pausiert, auch wenn eine weitere Adresse dazukommt. Ein Satz oben sagt, was dazugekommen ist; in der Zeile steht „neu“, bis einmal übernommen wurde.
- **Was nicht mehr zur Instanz gehört** (Variable gelöscht, Link weg), verschwindet **ohne Gruppenadressen** von selbst aus der Liste. **Mit Gruppenadressen** bleibt die Zeile gesperrt stehen – die ganze Zeile rot, „gesperrt – unter der Liste löschen“, der Überblick sagt dasselbe. So geht nie still eine benutzte Adresse verloren. Ist eine gesperrte Zeile markiert (und nur dann), steht unter der Liste nur noch **„Zeile löschen …“** – die anderen Knöpfe sind dann ausgeblendet; eine Rückfrage nennt die Gruppenadressen, die im Device verloren gehen (in der ETS und im Adressbuch bleibt alles). Das Zahnrad einer gesperrten Zeile zeigt nur noch, womit sie verknüpft war, die Adressen untereinander – die Adressen trägt man bei der richtigen Variable neu ein. Beispiel: Ein Gerätemodul legt eine verschobene Variable unter seiner Instanz neu an – die alte Zeile löschen, bei der neuen („neu“) die Adressen eintragen und „Aktiv“ setzen.
- Gespeichert wird der Abgleich wie alles andere erst mit *Änderungen übernehmen*.

**Variable neu angelegt:** Wählt man eine Variable im Modul des Geräts ab, ist das für das Device kein Fehler. Die Zeile zeigt „zurzeit nicht im Gerät“, die Gruppenadressen bleiben gemerkt und die Group Addresses mit ihrem Verlauf bleiben stehen. Kommt die Variable wieder, erkennt das Device sie am Ident (dem festen Namen, den das Modul ihr gibt), auch wenn sie eine neue ID hat. Nach etwa drei Sekunden läuft die Zeile von selbst weiter, ohne das Formular zu öffnen. Ist es gerade offen, zeigt es den neuen Stand von selbst.

- Das gilt für Variablen direkt unter dem Gerät, nicht für Links.
- Passt der Datentyp nicht mehr zur neuen Variable, bleibt die Zeile gesperrt und der Überblick sagt es. Ein eingetragener Datentyp wird nie von selbst geändert.
- Wird die Variable nicht mehr gebraucht: Zeile markieren und „Zeile löschen …“.

<a id="device-testen"></a>

### Device · Gerät: übernehmen, testen

Im Bereich **„Gerät: übernehmen, testen“** (direkt am Gateway) – es gilt der übernommene Stand. Gibt es für einen Knopf nichts zu tun, ist er ausgegraut, und der Satz darunter sagt warum:

- **„Werte senden“** schickt den aktuellen Wert jeder aktiven Zeile auf jede Adresse, auf die das Gerät sendet: Status-Adresse, Symcon → KNX und ⇄. „Als 0 senden unter“ gilt, die Mindeständerung nicht. Ein Fenster zeigt je Adresse den gesendeten Wert und „auf dem Bus“, sobald das Gateway das Telegramm zurückgemeldet hat (grün); fehlt die Rückmeldung nach 2 Sekunden: „vom Gateway nicht bestätigt“ (rot).
- **„Werte vom Bus lesen“** braucht eine Zeile, deren Wert ein KNX-Gerät hat: Richtung **„KNX → Symcon“** (Zahnrad, Abschnitt 1), eine Variable mit Aktion und als Wert-Adresse eine Gruppenadresse, auf der ein KNX-Gerät antwortet – z. B. die Status-Adresse eines KNX-Aktors oder ein KNX-Fühler. Achtung: Die Antwort setzt die Variable wirklich (eine Steckdose schaltet). Der Knopf stellt eine Leseanfrage auf jede Adresse, die nur vom Bus kommt (KNX → Symcon). Die Antwort setzt das Gerät. Das Fenster trägt die Antworten ein, sobald sie kommen („an – nach 0,2 s“), und wartet 3 Sekunden (Fortschrittsbalken). Keine Antwort: „keine Antwort – L-Flag in der ETS prüfen“; antworten mehrere: „mehrere Antworten – nur ein L-Flag je Gruppenadresse“.
- **Nicht getestet** werden – nach den KNX-Regeln – die Befehlsadresse neben einer Status-Adresse (das ist der Eingang des Geräts: mit dem Taster oder der schaltbaren Group Address testen; im Fenster grau mit diesem Hinweis) sowie Dimmen relativ (3.007) und feste Werte – das sind Befehle, sie würden echte Aktionen auslösen.

#### Von anderem connect2KNX Device übernehmen

Für ein zweites gleichartiges Gerät (zweiter Player, zweite Wallbox): **„Von anderem connect2KNX Device übernehmen“** übernimmt je Variable Richtung, Datentypen, Dimm- und Senden-Einstellungen. Zugeordnet wird über den Ident der Variablen; Gruppenadressen werden **nicht** übernommen.

### Das Zahnrad einer Zeile

Er zeigt alles, was zur Variable passt – in drei Abschnitten. **Ganz oben in jedem Abschnitt steht sein Datentyp**, direkt darunter der Satz, was eine Änderung bewirkt; danach die Adressen:

| Abschnitt | Was passiert | Am Taster | Gibt es bei |
|---|---|---|---|
| **1 · Wert** | KNX setzt die Variable auf einen Wert, und der aktuelle Wert geht auf den Bus (Display, Visualisierung). Optional mit eigener Status-Adresse; Richtung KNX ↔ Symcon, nur Symcon → KNX oder nur KNX → Symcon | Wert-Objekt (z. B. 5.001) | jeder Variable; nur lesbare Variablen senden nur |
| **2 · Dimmen per Taster** | Wie Licht dimmen: lang drücken = mehr bzw. weniger, loslassen = Stopp. „Schritt je Wiederholung“ und „Wiederholen alle“ bestimmen zusammen das Tempo, eine Zeile darunter rechnet es aus („Ergibt 5 % je Sekunde – von 5 auf 100 % in 19 s“); dazu Unter- und Obergrenze. Vorgabe: 1 alle 0,2 s – für Lautstärke gleichmäßig und gut zu treffen, für Helligkeit darf der Schritt größer sein (z. B. 2) | „Dimmen relativ“ (3.007) | Zahlen mit Aktion, z. B. Lautstärke |
| **3 · Feste Werte per Taster** | Je Wert eine Gruppenadresse, ein Tastendruck mit EIN setzt diesen Wert (z. B. Wiedergabe, Pause, Weiter) | „Schalten“ (1.001) | Auswahl-Variablen und EIN/AUS mit Aktion. Ein Wert mit Adresse bleibt sichtbar, auch wenn das Gerät ihn gerade nicht anbietet |

Abschnitte, die es bei der Variable nicht gibt, sind weggelassen, die Nummern bleiben gleich. Warum einer fehlt, steht in der Hilfe von Abschnitt 1. Am Ende jedes Abschnitts steht zugeklappt **Hilfe zu diesem Abschnitt**, der Knopf darin öffnet die passende Stelle hier.

**Jedes Adressfeld** hat dieselbe Reihe: Feld · **✕** (leert das Feld) · **Auswählen** · Name aus dem Adressbuch. *Auswählen* öffnet das Auswahlfenster für genau dieses Feld – nur passende Datentypen, schon mit dem Namen der Variable gesucht; *Übernehmen* schreibt die Adresse ins Feld im Dialog. Adressen dürfen mit Leerzeichen eingetippt werden („31 4 1“ wird sofort „31/4/1“).

**Falscher Datentyp:** Ist die Adresse in der ETS mit einem Datentyp angelegt, der nicht zum Feld passt (z. B. 3.007 in einem Feld für 13.001), steht in der Zeile unter dem Feld rot und fett „Falscher Datentyp: in der ETS … – dieses Feld braucht …“. Der Überblick meldet es, und die Adresse wird nicht benutzt – so würde es nicht funktionieren. Verglichen wird die Kodierung auf dem Bus: 5.001 (Prozent) gegen 5.010 (Zahl 0–255) gilt deshalb auch als falsch, obwohl beide 1 Byte sind.

**Datentyp ändern leert die Adressen** – wie in der ETS: Wird im Dialog ein Datentyp geändert und kommt der Wert dadurch anders auf dem Bus an, werden die Adressen des zugehörigen Abschnitts geleert – unter jedem geleerten Feld steht dann rot „Geleert – Datentyp geändert (war 31/4/1)“, unter dem Datentyp „Abschnitt 1 geleert – Datentyp geändert.“ Bei gleicher Kodierung (z. B. 9.001 → 9.004) bleiben sie stehen; dann nur in der ETS den Datentyp nachziehen, damit der Gruppenmonitor richtig anzeigt. *Abbrechen* im Dialog nimmt alles zurück.

#### Adresse aus dem Adressbuch

Gruppenadressen kommen nur über das **Zahnrad** dazu: neben jedem Adressfeld **„Auswählen“** – das Fenster zeigt nur Adressen mit passendem Datentyp, schon mit dem Namen der Variable gesucht. Eine Adresse, die nicht im Adressbuch steht, einfach ins Suchfeld tippen und „Übernehmen“. (Den Knopf „Gruppenadresse zuordnen …“ unter der Liste gibt es seit Build 119 nicht mehr – er konnte nichts, was das Zahnrad nicht auch kann.)

<a id="device-wert"></a>

### Device 1 · Wert

Den Datentyp in Abschnitt 1 wählt der Dialog selbst, wenn er aus der Variable eindeutig ist (Auswahl → 5.010, Prozent → 5.001, Watt → 14.056, kWh → 13.013, Text → 16.000 …). Zur Wahl steht dieselbe Liste wie in der connect2KNX Variable, Nummer vorne („5.001 – Prozent (0–100 %)“).

**Energie in kWh:** KNX kennt kWh nur als ganze Zahl (13.013) – aus 0,97 kWh wird auf dem Bus 0, ab 1,0 eine 1. Wer Nachkommastellen braucht, wählt statt 13.013 eine Kommazahl (14.x) und stellt die Einheit am Anzeigegerät ein.

- **Gruppenadresse Wert:** Auf dieser Adresse kommt der Wert vom Bus. Ohne Status-Adresse geht er auch auf ihr hinaus.
- **Gruppenadresse Status (optional):** Ist sie eingetragen, meldet das Gerät seinen Wert nur dort, wie ein KNX-Aktor.
- **Richtung:** *KNX ↔ Symcon* beides · *Symcon → KNX* das Gerät sendet nur, z. B. ein Messwert · *KNX → Symcon* das Gerät bekommt nur, der Wert gehört einem KNX-Gerät.

**Text-Variablen** (z. B. der Titel vom Player): Im Zahnrad steht in Abschnitt 1 unter *Richtung* der Block **Text länger als 14 Zeichen** – Kürzen, Seiten im Wechsel, Zusätze weglassen. Beschrieben bei der [connect2KNX Variable](#text-länger-als-14-zeichen).

**Variable ohne Einheit:** „Bitte wählen“ statt eines geratenen Datentyps, dazu ein Satz und der **Datentyp-Helfer** – genau wie in der [connect2KNX Variable](#connect2knx-variable). Bis ein Datentyp gewählt ist, sind die Adressfelder in Abschnitt 1 gesperrt, und eine Adresse ohne Datentyp meldet der Überblick („Datentyp noch nicht gewählt“) – sie wird nicht benutzt. Zeilen aus früheren Builds, die für eine Zahl ohne Einheit 14.000, 7.001 oder 13.001 bekommen hatten und noch keine Adresse haben, fragen ebenfalls; mit Adresse bleibt der Datentyp, wie er ist.

#### Hört auch auf

Wie in der ETS weitere Adressen am selben Objekt, z. B. **Zentral-Aus** für einen Fernseher: Im Zahnrad steht in Abschnitt 1 unter Wert-GA und Status-GA die Liste **Hört auch auf** – Gruppenadresse und Name im Adressbuch. Der Datentyp ist immer der aus Abschnitt 1; Die Liste zeigt nur an (Löschen über den Mülleimer in der Zeile). Darunter: **Aus Adressbuch hinzufügen …** zeigt nur passende Adressen; daneben das Feld **oder Gruppenadresse eintippen** mit **Hinzufügen** – die Adresse wird einheitlich geschrieben (31 2 46 → 31/2/46) und bekommt ihren Namen aus dem Adressbuch. Eine ungültige Adresse oder eine, die schon in der Liste oder oben als Wert-GA/Status-GA steht, wird nicht angehängt; dann steht ein kurzer Satz unter dem Feld. Über KNX-Instanzen statt des Felds die Auswahl einer KNX-Instanz. Kommt dort ein Telegramm (Schreiben), setzt es die Variable; gesendet wird darauf nie, Leseanfragen werden dort nicht beantwortet, Antworten zählen nicht. Dieselbe Zentral-Adresse darf an vielen Zeilen hängen. Nur bei Variablen mit Aktion; steht die Richtung auf „Symcon → KNX“, wird nicht gehört und der Block ist ausgeblendet (Einträge bleiben gespeichert). In der Liste steht „hört auch auf 2“, über KNX-Instanzen steht statt der Adresse eine KNX-Instanz.

<a id="device-dimmen"></a>

### Device 2 · Dimmen per Taster

Gibt es bei Zahlen, die sich schalten lassen, z. B. einer Lautstärke. Wie Licht dimmen: lang drücken ändert den Wert, loslassen stoppt.

- **3.007 – Dimmen relativ, gedrückt halten:** üblicher Dimm-Taster. Am Taster das Objekt „Dimmen relativ“ mit dieser Adresse verbinden.
- **1.007 – Schritt je Druck, 1.008 – Auf/Ab je Druck:** für Taster, die nur EIN/AUS oder AUF/AB senden. Je Druck ein Schritt.
- **Schritt und Wiederholung:** zusammen das Tempo, die Zeile unter den Feldern rechnet es aus. Dazu Unter- und Obergrenze.

<a id="device-feste-werte"></a>

### Device 3 · Feste Werte per Taster

Gibt es bei einer Auswahl (z. B. Wiedergabe, Pause) und bei EIN/AUS, wenn sich die Variable schalten lässt. Je Wert eine Gruppenadresse, der Datentyp gilt für alle.

- **1.001 – Schalten, nur EIN zählt:** üblicher Taster. Am Taster das Objekt „Schalten“ mit der Adresse verbinden.
- **1.017 – Auslöser, jedes Telegramm:** für Auslöser-Objekte.

<a id="device-senden"></a>

### Device · Erweitert: Senden

Hier steht, wann der Wert auf den Bus geht: „Bei Änderung senden“ mit „Senden ab einer Änderung von“ (fester Wert oder Prozent vom zuletzt gesendeten Wert, nur bei Zahlen – gegen ein volles Busprotokoll bei Messwerten, die ständig schwanken, z. B. eine Leistung im Standby; zyklisch, Neustart und Leseanfragen senden immer), „Als 0 senden unter“ (nur bei Zahlen: Werte näher an 0 als die Zahl gehen als 0 auf den Bus, z. B. Standby-Verbrauch – bei 5 W alles zwischen −5 und +5 W; gilt für jedes Senden, das Gerät behält seinen Wert; 0 = aus), „Zyklisch senden“, „Nach einem Neustart von Symcon“ und „Leseanfragen beantworten“ – je nach **Richtung** wie bei einem echten KNX-Gerät: Hat das Gerät den Wert (KNX ↔ Symcon, Symcon → KNX), gibt es „nichts tun / aktuellen Wert auf den Bus senden“ und „Leseanfragen beantworten“; bei KNX → Symcon (der Wert gehört einem anderen KNX-Gerät, z. B. Uhrzeit, Temperatur) gibt es nur „nichts tun / Wert vom Bus abfragen, Gerät darauf setzen“ – die Antwort setzt das Gerät, Senden und Leseanfragen sind ausgeblendet. Ältere Zeilen mit „abfragen“ bei einer anderen Richtung gelten als „nichts tun“.

**Nach „Änderungen übernehmen“** vergleicht das Device jede Zeile mit dem, was zuletzt auf ihrer Adresse auf dem Bus war (Variable „Wert“ der Group Address). Auf den Bus geht nur, was sich unterscheidet:
- **Gerät steht anders, oder „Wert“ steht noch auf „Nie“:** Der Wert des Geräts wird einmal gesendet. Das gilt auch nach einer neuen Gruppenadresse oder einem anderen Datentyp.
- **Gleich:** kein Telegramm. Rundungen des Datentyps und Änderungen unter „Senden ab einer Änderung von“ zählen als gleich.
- **KNX → Symcon:** Der Wert gehört einem KNX-Gerät, er wird bei einem Unterschied abgefragt statt gesendet.
- **Auslöser, Szenen (1.017, 17.001, 18.001) und Stopp** werden nie von selbst gesendet.

Derselbe Vergleich läuft nach einem Modul-Update. Nach einem Neustart von Symcon gilt dagegen die Einstellung „Nach einem Neustart von Symcon“.

### Über KNX-Instanzen

Statt Gruppenadressen wird je Abschnitt die KNX-Instanz gewählt. Fürs Dimmen mit 3.007 die KNX-Instanz „Dimmen relativ“ (Richtung und Schrittweite).

### Funktionen für Skripte

Keine – connect2KNX Device arbeitet nur über seine Liste.

## connect2KNX Group Address

Wird **nur vom connect2KNX Device angelegt** (für jede aktive Zeile in dessen Liste) – je Gruppenadresse aus Abschnitt 1 eine, unter dem Device. Unter „Instanz hinzufügen“ steht sie zwar mit in der Liste, von Hand angelegt hat sie aber keine Funktion und sagt das („Noch nicht fertig eingerichtet“). (Bis Build 108 hieß sie „connect2KNX Device Address“ – vorhandene Instanzen laufen unverändert weiter.)

- **Name** beim Anlegen: wie die Variable am Gerät, ohne Pfeil und ohne Adresse – z. B. „XBOX Series X - Status“; die Status-Adresse heißt „XBOX Series X - Status (Status-GA)“. Die Adresse steht in der Spalte „Info“ und bleibt dort aktuell. (Bis Build 135 stand die Adresse mit im Namen, bis Build 110 hieß es „(Rückmeldung)“ – bestehende Namen bleiben, umbenennen von Hand.) Danach gehören Name und Position dir; umbenennen ist kein Problem.
- **Info** im Objektbaum: Pfeil und Adresse, immer aktuell – ändert sich die Adresse im Device, zieht die Info mit, der Name nicht. Die Adresse steht fürs Gerät:
  - **→ 15/3/104** vom Bus zum Gerät (Befehle, bzw. bei KNX → Symcon der Wert vom Bus).
  - **← 15/3/204** vom Gerät auf den Bus (Status bzw. bei Symcon → KNX der gesendete Wert).
  - **⇄** eine Adresse für beide Richtungen (ohne Status-Adresse).
- **Variable „Wert“**: was zuletzt auf dieser Adresse auf dem Bus war – mit „Als 0 senden unter“ also auch die 0, die wirklich rausging.
- **Schalten:** Bei → und ⇄ (EIN/AUS und Prozent bzw. Zahl 0–255) ist „Wert“ bedienbar – wie ein Taster: ein echtes Telegramm auf die Adresse, das Gerät schaltet, der Status geht wie immer raus. Status und Messwerte sind nur Anzeige.
- **Formular:** keine eigenen Einstellungen – ein Satz, zu welchem Device und welcher Zeile sie gehört, die Erklärung der Pfeile und ein Knopf, der das Device öffnet.

## Szenen

Zwei Geräte arbeiten zusammen:

- **connect2KNX Scene** (KNX-Szene) – eine Instanz pro Szene. Sie enthält nur den Ablauf: Schritte, die nacheinander ausgeführt werden. Mit KNX hat sie selbst nichts zu tun; man kann sie auch aus Skripten, der Visualisierung oder per Sprachsteuerung auslösen.
- **connect2KNX Scene Actuator** (Szenen-Aktor) – eine Instanz pro Szenen-Adresse. In seiner Liste wird jeder Szenennummer eine KNX-Szene zugeordnet, so wie eine Fernbedienung ein Makro auswählt.

Damit lässt sich eine Szene, die ein KNX-Taster aufruft, mit beliebigen Geräten in Symcon ausführen – und umgekehrt eine Szene aus Symcon heraus auf dem Bus auslösen.

### connect2KNX Scene

Unter dem Namen steht, zu welchem Szenen-Aktor die Szene gehört. Am Ende jedes Abschnitts steht zugeklappt **Hilfe zu diesem Abschnitt**, mit Knopf zur passenden Stelle hier. Die Überschriften zeigen den Stand, z. B. „1 · Ablauf – 5 Schritte, etwa 4 s“ (zieht beim Bearbeiten sofort mit) und „Erweitert: Verhalten – erneutes Auslösen: ignorieren“.

| Bereich | Inhalt |
|---|---|
| <a id="szene-ablauf"></a>1 · Ablauf | *Standard-Pause* (gilt nach jedem Schritt, der keine eigene *Pause danach* hat; ab Werk 0,5 s), die Liste der Schritte und **Schritt hinzufügen** |
| <a id="szene-speichern-taster"></a>2 · Speichern per Taster (optional, zugeklappt) | Schalter **Speichern per Taster benutzen** (ab Werk aus), siehe [Szene speichern](#szene-speichern). Die Überschrift nennt, wann zuletzt gespeichert wurde. |
| <a id="szene-verhalten"></a>Erweitert: Verhalten (zugeklappt) | *Erneutes Auslösen während des Ablaufs*: **Ignorieren** (der Ablauf läuft zu Ende), **Von vorn beginnen** oder **Abbrechen** (nochmal auslösen hält an – auch mit derselben Szenennummer vom Taster). **„Ausführen“ ausschalten** hält eine laufende Szene immer an. Angehalten wird nach dem aktuellen Schritt; schon Ausgeführtes bleibt, *Status* zeigt „Abgebrochen nach Schritt n von m“. Darunter steht, in welchem Szenen-Aktor und unter welcher Nummer die Szene verwendet wird. |

**Schritt hinzufügen** öffnet einen Assistenten. Er fragt, was passieren soll und an welcher Stelle der Schritt eingefügt wird:

- **Variable ändern** – Boolean: umschalten, einschalten, ausschalten. Zahl: Wert setzen oder um eine Schrittweite erhöhen/verringern, mit Unter- und Obergrenze. Text: Text setzen. Hat die Variable eine Aktion (z. B. ein Licht), schaltet das Gerät wirklich.
- **Skript starten** – das Skript bekommt in `$_IPS` den Namen der Szene (`SCENE`) und ihre ID (`INSTANCE`).
- **Andere KNX-Szene starten** – Szenen, die diese Szene selbst wieder starten würden, stehen nicht zur Auswahl.
- **KNX-Wert auf eine Gruppenadresse senden** – zuerst die Adresse: oben das Suchfeld fürs Adressbuch (oder die Adresse direkt, z. B. `1/1/33`) und die Auswahl *Anzeigen* (alle Datentypen oder eine Art, z. B. „Schalten, Auf/Ab … (DPT 1)“); darunter erscheinen die Treffer sofort als Tabelle wie im Fenster „Gruppenadresse wählen“ der anderen Geräte – Adresse, Typ, Verwendet, Name, Gruppe, Beschreibung. Zeile anklicken, darunter steht „Gewählt: …“; ein einzelner Treffer gilt ohne Klick. Kennt das Adressbuch den Datentyp der Adresse, steht er fest („Datentyp aus dem Adressbuch: …“) und lässt sich nicht ändern; das Feld „Datentyp“ erscheint nur, wenn die gewählte Adresse im Adressbuch fehlt oder dort keinen sendbaren Datentyp hat (Nummer vorne, z. B. „5.001 – Prozent (0–100 %)“); auf der nächsten Seite der Wert – passend zum Datentyp: AUS/EIN bzw. AUF/AB, Prozent, Zahl, Szenennummer oder Text. Danach folgt die Seite **„Status-Adresse (optional)“**: Sie ist nur nötig, wenn die Szene mit dem aktuellen Zustand ihrer Geräte gespeichert werden soll, sonst Feld leer lassen und „Weiter“. Bei Szenennummern und Auslösern entfällt sie. Gesendet wird über den Szenen-Aktor, zu dem die Szene gehört; er muss *Direkt am KNX-Gateway* angebunden sein. Gehört die Szene zu keinem Aktor, meldet der Überblick das, und der Schritt wird beim Ablauf mit einer Warnung übersprungen. Sendbar sind 1.x, 5.x, 7.x, 8.x, 9.x, 12.x, 13.x, 14.x, 16.x und 17.x. Eine ungültige Adresse (Hauptgruppe über 31, Mittelgruppe über 7, Untergruppe über 255) wird gleich als solche gemeldet. Steht eine eingetippte Adresse nicht im Adressbuch (in der Liste: „nicht im Adressbuch“), ist kein Datentyp vorbelegt („– Datentyp wählen –“), und darunter lässt sie sich gleich **ins Adressbuch übernehmen**: Name eintragen (Pflicht, ohne Vorbelegung, rot markiert solange leer), bei einer neuen Haupt- oder Mittelgruppe auch deren Namen. Die Zeile darunter zeigt, wo die Adresse landet, z. B. „Hauptgruppe 31: „Test-Bereich“ · Mittelgruppe 31/4 ist neu“. Angelegt wird der Eintrag mit „Weiter“.

Die Überschrift jeder Seite zeigt, wo man steht („2 von 4 · Variable“ – Variable hat 4 Seiten, KNX-Wert 5 (ohne Status-Adresse 4), Skript und Szene 3); das Fenster bleibt dabei gleich breit. Die letzte Seite **„✓ Schritt hinzugefügt“** sagt ganz oben, dass die Szene erst mit *Änderungen übernehmen* gespeichert ist, und zeigt darunter alle Schritte als Tabelle mit Pause – der neue Schritt grün hinterlegt. **Weiter** fügt noch einen Schritt hinzu – er beginnt leer –, **Fertig** schließt das Fenster. Auf den Seiten davor heißt der Knopf **Abbrechen**: Bis dahin ist noch nichts angelegt. „Zurück“ ist dort ausgegraut: Der Schritt ist schon angelegt; ändern lässt er sich in der Liste mit dem Stift.

**Die Liste** zeigt je Schritt *Art* (KNX, Variable, Skript, KNX-Szene), *Ziel*, *Gruppenadresse* (mit Status-Adresse, wenn eingetragen), *Wert*, *Pause danach* und *Speichern* (siehe unten beim Speichern der Szene). Nach dem Speichern per Taster steht unter *Wert* gleich der gespeicherte.

In der Liste lässt sich die Reihenfolge per Drag-and-drop ändern, ein Schritt mit dem Zahnrad bearbeiten (auch seine *Pause danach*) und mit dem Papierkorb entfernen. **Pause danach:** Der Assistent fragt auf der letzten Eingabeseite danach. Bleibt das Feld leer, gilt die *Standard-Pause* der Szene – die Liste zeigt dann „0,5 s (Standard)“, und der Schritt zieht mit, wenn die Standard-Pause geändert wird. Eine eingetragene Zahl gilt nur für diesen Schritt. Wie alle Einstellungen gilt das erst mit *Änderungen übernehmen*. Nach dem Verschieben erst übernehmen, dann weitere Schritte hinzufügen.

Die Schritte laufen im Hintergrund ab, Symcon wartet nicht darauf. Schlägt ein Schritt fehl (z. B. Ziel gelöscht), steht eine Warnung im Meldungsfenster, und der nächste Schritt läuft trotzdem. Eine Szene ohne Schritte ist ein reiner Auslöser: Sie läuft nicht ab, lässt aber verknüpfte Szenen-Aktoren ihre Nummer senden.

**Schleifenschutz:** Eine Szene startet sich nie selbst – weder über einen Schritt „andere KNX-Szene starten“ (auch nicht über Umwege wie A → B → A) noch über einen Schritt, der ihre eigene Variable *Ausführen* schaltet. Ein solcher Start wird mit einer Warnung im Meldungsfenster abgebrochen; der Überblick im Formular weist schon vorher darauf hin.

Variablen:

| Variable | Bedeutung |
|---|---|
| Ausführen | Schalter – einschalten startet die Szene. Er bleibt an, solange die Szene läuft, und geht danach von selbst aus. So eignet er sich auch als Schalter für eine Sprachsteuerung. |
| Status | laufender Schritt, wann die Szene zuletzt lief oder „Per Bus gespeichert am … um …“ |

Im **Debug** der Szene steht der ganze Ablauf: *Start* mit der Herkunft („in Symcon“, „vom Bus – Szene 1 auf 31/7/250“, „von der Szene „Abend““), jeder *Schritt*, und am Schluss *Ende* – „alle Schritte ausgeführt (6 von 6), Dauer 9,3 s“ bzw. „5 von 6 Schritten ausgeführt, fehlgeschlagen: Schritt 3“ – oder *Stop* bei einem Abbruch. „Ausgeführt“ heißt: Die Szene hat ihren Teil getan; ob das Gerät reagiert hat, weiß sie nicht.

Funktionen für Skripte: `C2KSZ_Run(int $SzenenID): bool` – startet die Szene wie die Variable *Ausführen* (false, wenn sie schon läuft und *Ignorieren* oder *Abbrechen* eingestellt ist). `C2KSZ_Stop(int $SzenenID): bool` – hält einen laufenden Ablauf an (false, wenn nichts lief).

#### Szene speichern

Wie bei einem echten KNX-Aktor: Licht einstellen, Szenen-Taster lange drücken, fertig. Beim nächsten kurzen Druck stellt die Szene genau diesen Zustand wieder ein.

**Voraussetzungen:** Der Schalter *Speichern per Taster benutzen* ist in der Szene an, die Szenen-Adresse hat DPT 18.001, der Taster ist in der ETS als Szenen-Taster mit Speicherfunktion eingestellt, und der Szenen-Aktor ist *Direkt am KNX-Gateway* angebunden.

| Schritt | Was beim Speichern passiert |
|---|---|
| Variable auf einen Wert setzen, ein- oder ausschalten, Text setzen | übernimmt den aktuellen Wert der Variable |
| KNX-Wert senden | übernimmt den aktuellen Wert der Gruppenadresse, siehe unten |
| umschalten, erhöhen, verringern, Skript, andere Szene, Auslöser, Szenennummer | bleibt |

- **Kommt ein Ziel mehrmals vor,** ändert sich nur der letzte Schritt, denn der bestimmt, wie es am Ende steht. Pausen und Reihenfolge bleiben immer. Die Spalte *Speichern* zeigt es je Schritt: „ja“ oder „–“ mit dem Grund.
- **KNX-Werte:** Zuerst sieht die Szene in Symcon nach (connect2KNX Group Address und KNX-Instanzen von Symcon). Kennt dort niemand den Wert, geht eine Leseanfrage auf den Bus. Kommt in zwei Sekunden keine Antwort, bleibt der alte Wert.
- **Status-Adresse eines KNX-Schritts (optional):** Auf der Schalt-Adresse antworten viele Aktoren nicht, auf der Status-Adresse schon. Eingetragen wird sie im Assistenten oder mit dem Zahnrad, von Hand oder mit „Auswählen“ aus dem Adressbuch. Nur zum Speichern, gesendet wird dorthin nie. Steht in der Spalte *Speichern* „Status-Adresse fehlt“, kennt Symcon den Wert auch sonst nicht. Dann bleibt beim Speichern meist der alte Wert.
- **Während die Szene läuft,** wird nicht gespeichert.
- **Knopf *Aktuellen Zustand speichern*** im Formular: geht auch ohne Taster und mit ausgeschaltetem Schalter. Ein Fenster zeigt Alt, Neu und die Herkunft jedes Werts, Änderungen sind grün. Gespeichert wird genau das, was dort steht, und erst mit *Speichern*.
- **Von Hand ändern** geht danach wie immer mit dem Zahnrad. Es gibt je Schritt nur einen Wert, der zuletzt gesetzte gilt.

### connect2KNX Scene Actuator

Die Überschriften zeigen den Stand, z. B. „1 · Szenen-Adresse – 1/5/0 · Wohnzimmer Szenen“ und „2 · Szenen – 4 zugeordnet (1, 2, 5, 12)“; Abschnitt 1 ist beim Öffnen zugeklappt, sobald die Szenen-Adresse eingetragen ist (sie steht in der Überschrift); Abschnitt 2 mit der Liste ist immer offen.

| Bereich | Inhalt |
|---|---|
| <a id="szenenaktor-adresse"></a>1 · Szenen-Adresse | *Szenen-Adresse* (DPT 17.001 Szenennummer oder 18.001 Szenensteuerung) und der Schalter **In Symcon ausgelöste Szenen auf den Bus senden** (Standard an) |
| <a id="szenenaktor-szenen"></a>2 · Szenen | Liste *Szenennummer* (1–64, Lücken erlaubt) → *KNX-Szene* (z. B. „Heim (56896)“), daneben die Anzahl ihrer Schritte und was bei *erneutem Auslösen* passiert (Ignorieren, Von vorn beginnen, Abbrechen) – beides nur zur Anzeige, frisch aus der Szene; geändert wird es in der Szene selbst. Darunter **KNX-Szene öffnen** (für die markierte Zeile), **Neue KNX-Szene**, **Vorhandene KNX-Szene hinzufügen**, **Im Objektbaum nach Nummer ordnen** und **Tabelle aktualisieren** (holt Schritte und Verhalten frisch aus den Szenen, ohne das Formular zu schließen; Symcon zeigt danach den Balken „ungespeicherte Änderungen“, weil sich Werte in der Liste geändert haben – übernehmen oder verwerfen, beides ist in Ordnung). |

So verhält er sich:

- **Szenennummer vom Bus:** Die zugeordnete KNX-Szene läuft ab. Gesendet wird dabei nichts – auch nicht von anderen Szenen-Aktoren und nicht für Szenen, die sie als Schritt startet. Was vom Bus kommt, geht nie zurück auf den Bus.
- **KNX-Szene in Symcon ausgelöst** (Variable *Ausführen*, `C2KSZ_Run`, Visualisierung, Sprachsteuerung, Schritt einer anderen Szene): Jeder Szenen-Aktor, der sie in seiner Liste hat, sendet ihre Nummer. Steht sie in einem Aktor unter mehreren Nummern, geht die kleinste raus. Das eigene Telegramm, das vom Gateway zurückkommt, startet die Szene nicht noch einmal.
- **Szene speichern** (DPT 18.001 mit gesetztem obersten Bit, langer Druck am Taster) geht an die zugeordnete KNX-Szene, siehe [Szene speichern](#szene-speichern). Über KNX-Instanzen geht das noch nicht: Dort sieht der Aktor nur die Nummer, ein langer Druck kann die Szene deshalb starten. Leseanfragen auf die Szenen-Adresse werden nicht beantwortet – Szenen haben keinen Zustand.
- Nummern, die in der Liste nicht belegt sind, werden ignoriert.

**Eine Szene gehört zu genau einem Szenen-Aktor.** Auch beim echten KNX hat eine Zentral-Szene ihre eigene Nummer auf ihrer eigenen Adresse – dafür legt man einen eigenen Szenen-Aktor mit eigenen Szenen an, statt eine Raum-Szene doppelt zu verknüpfen. Die Auswahl bietet deshalb nur Szenen an, die keinem anderen Aktor gehören; steht eine Szene trotzdem in zwei Aktoren, meldet die Prüfung das.

**Der übliche Weg ist „Neue KNX-Szene“** – dann liegt jede Szene sauber unter ihrem Aktor. Eine KNX-Szene lässt sich zwar auch über *Instanz hinzufügen* anlegen (Symcon kann das nicht verhindern); sie zeigt dann in ihrem Formular, dass sie noch zu keinem Aktor gehört, und lässt sich dort mit *Vorhandene KNX-Szene hinzufügen* zuordnen.

**Neue KNX-Szene:** Der Knopf fragt nach Namen und Szenennummer (vorgeschlagen ist die nächste freie) und legt die KNX-Szene **unter dem Szenen-Aktor** im Objektbaum an – nur auf diesen Klick hin, an der Position ihrer Nummer (Szene 3 auf Position 3). Das Fenster bleibt danach offen und bietet **Szene öffnen** an – damit geht es direkt in der neuen Szene mit *Schritt hinzufügen* weiter; auch der Knopf unter der Liste zeigt dann auf die neue Szene.

**Vorhandene KNX-Szene hinzufügen:** Fenster mit den freien KNX-Szenen und der nächsten freien Nummer. Ersetzt das „Hinzufügen“ der Liste, bei dem nicht klar war, was hinzukommt.

**KNX-Szene öffnen:** Eine Zeile der Liste markieren – der Knopf unter der Liste heißt dann z. B. *Szene „Heim“ öffnen* und öffnet ihr Formular. Die Zeile steht sofort in der Liste und wird mit *Änderungen übernehmen* gespeichert; die Szene selbst bleibt auch bei *Verwerfen* bestehen und kann später ausgewählt oder gelöscht werden. Verschieben kann man die Szene jederzeit, die Zuordnung bleibt.

**Im Objektbaum nach Nummer ordnen:** Setzt die Szenen, die unter diesem Aktor liegen, auf die Position ihrer Nummer (nach der gespeicherten Liste) und *Letzte Szene* ganz nach oben. Die Positionen im Objektbaum gehören dir – der Aktor gibt sie nur beim Anlegen vor und ordnet sonst nur auf diesen Knopf hin um. Szenen an anderer Stelle im Objektbaum bleiben, wo sie sind.

Unter *Überblick* steht die Szenen-Adresse; geöffnet werden die Szenen über die Tabelle. Zum Ausprobieren: **Ausführen und auf den Bus senden** (wie die Variable *Ausführen* der Szene – sie läuft, und ihre Nummer geht auf den Bus) und **Nur in Symcon ausführen** (wie vom Taster – die Szene läuft, gesendet wird nichts).

**Aus Adressbuch wählen** neben dem Namen (wie bei connect2KNX Variable): holt Name und Szenen-Adresse in einem Schritt – beides gilt mit *Änderungen übernehmen*.

Variable *Letzte Szene* (ganz oben unter dem Aktor): die Nummer, die zuletzt vom Bus kam oder gesendet wurde.

Anbindung wie bei den anderen Geräten: *Direkt am KNX-Gateway* (Gruppenadresse, mit Auswahl und Vorschlag aus dem Adressbuch – Adressen mit 17.x und 18.x zählen gleichermaßen als Szenen-Adresse) oder *Über KNX-Instanzen* (die KNX-Instanz der Szenen-Adresse; in ihrer Variable steht die Szenennummer 1–64).

**Beispiel – Szene per Sprachbefehl auf den Bus:** KNX-Szene „Lichtszene Kochen“ ohne Schritte anlegen, im Szenen-Aktor der Szenen-Adresse unter der gewünschten Nummer eintragen und die Variable *Ausführen* für die Sprachsteuerung freigeben. Ein Sprachbefehl sendet dann die Nummer auf den Bus – ohne Hilfsvariable, Ereignis und Skript. Achtung beim Umstieg: Auf dem Bus wird die Szene 1 als 0 übertragen. Wer bisher Rohwerte (0–63) in eine KNX-Instanz geschrieben hat, trägt hier die Szenennummer eins höher ein.

## connect2KNX Address Book

Eine eigene Instanz **connect2KNX Address Book** (KNX-Adressbuch) hält die Gruppenadressen aus der ETS mit Namen und Datentyp bereit. Eine Instanz reicht – alle Aktoren der Bibliothek finden sie von selbst. Sie steht im Objektbaum unter *Konfigurator Instanzen*. Legt man versehentlich eine zweite an, meldet diese einen Fehler; die Aktoren verwenden immer nur die erste und zeigen unter *Überblick*, welche das ist.

<a id="adressbuch-import"></a>

**Einlesen:**
1. In der ETS: Rechtsklick auf *Gruppenadressen* → *Gruppenadressen exportieren* → Format **XML**. Das ist dieselbe Datei, die auch der KNX-Konfigurator von Symcon nimmt.
2. Instanz *KNX-Adressbuch* anlegen, unter *2 · Aus der ETS importieren* die Datei auswählen und **Importieren** klicken.
3. Unter Feld und Knöpfen steht der Stand: „Im Adressbuch: 3327 Gruppenadressen, davon 2344 mit Datentyp · importiert am … aus einem XML-Export (299,98 kB)“. Die Liste lässt sich durchsuchen (Adresse wie `10/4/8` oder `10 4 8`, Name, Gruppe) und auf Adressen mit Datentyp einschränken.

Ist schon etwas importiert, ist der Bereich *2 · Aus der ETS importieren* beim Öffnen **zugeklappt** – seine Überschrift zeigt den Stand („… – 3327 Adressen, importiert am 06.12.2026“) und, falls der letzte Import Probleme gebracht hat, „⚠ 2 Änderungen prüfen“. Aufgeklappt heißen Feld und Knopf dann **„Neuen XML-Export auswählen“** und **„Neu importieren“**. Das Feld selbst zeigt nach dem Öffnen „0 B“ – die Datei wird nicht gespeichert, nur die Liste; ihre Größe steht deshalb in der Zeile darunter.

Projektdateien (.knxproj) werden nicht importiert – sie sind oft zig MB groß und überfordern Symcon beim Hochladen. Der XML-Export enthält alles Nötige.

Ein neuer Import ersetzt die Adressen aus der ETS; **in Symcon angelegte bleiben erhalten** (siehe unten). Gespeichert wird nur die Liste, nicht die Datei.

**Neuer Import – was hat sich geändert?** Ab dem zweiten Import vergleicht das Adressbuch mit dem Stand davor. Unter dem Import steht z. B. „5 Namen geändert · 2 Datentypen geändert · 3 nicht mehr in der ETS, davon 1 noch verwendet · 4 neu“, darunter im Rahmen *Änderungen durch diesen Import* die Liste **Adresse | Änderung | Vorher | Jetzt | Verwendet**. **Rot** sind die Zeilen, um die man sich kümmern muss: eine Adresse fehlt in der ETS, wird aber noch in einem Gerät verwendet, oder ihr neuer Datentyp kommt anders auf dem Bus an als das Gerät erwartet. Rote Zeilen stehen oben. Zeile markieren, **Wo verwendet? …** zeigt die Geräte dazu. „Verwendet“ und Rot richten sich immer nach dem aktuellen Stand der Geräte – wer ein Gerät anpasst, sieht es beim nächsten Öffnen. Der Bericht bleibt bis zum nächsten Import stehen. Namen und Datentypen zeigen die Geräte ohnehin sofort neu, dafür muss nichts getan werden.

**Instanznamen angleichen …** erscheint, wenn Instanzen noch genau so heißen wie ihre Gruppenadresse vor dem Import (z. B. weil der Name über „Aus Adressbuch wählen“ kam). Das Fenster listet sie mit **aktuellem und neuem Namen**; nichts ist vorab angehakt. Haken setzen (oder **Alle anhaken**), **Ausgewählte umbenennen** – Symcon fragt noch einmal nach. Instanzen mit eigenem Namen stehen gar nicht erst in der Liste; Instanznamen gehören dem Nutzer und ändern sich nur so.

**Adressen in Symcon anlegen:** Unter der Liste **Neue Gruppenadresse erstellen …** öffnet ein Fenster mit Gruppenadresse, Name, Datentyp, Haupt- und Mittelgruppe und Beschreibung. **Pflicht** ist der Name, dazu die Namen von Haupt- und Mittelgruppe, wenn die Gruppe neu ist (die ETS braucht sie später beim Export) – ein leeres Pflichtfeld ist rot markiert, ohne wird nicht gespeichert. Ist die Adresse schon in einem Gerät eingetragen, steht der **Datentyp fest** (der des Felds, mit Hinweis „Festgelegt: …“), und der Name ist mit ID, Gerät und Feld vorbelegt, z. B. „[12345] Deckenlautsprecher Steuerung Play“. Verwenden Geräte die Adresse mit verschiedenen Datentypen, steht dort eine rote Warnung. Neben dem Adressfeld steht sofort, ob die Adresse frei ist, schon im Adressbuch steht oder in einem Gerät verwendet wird. **Nächste freie** schlägt zur eingetippten Haupt- und Mittelgruppe (z. B. `31/4`) die kleinste freie Unteradresse vor – frei heißt: weder im Adressbuch noch in einem Gerät eingetragen. Die Namen von Haupt- und Mittelgruppe werden aus vorhandenen Einträgen derselben Gruppe ergänzt. Solche Einträge sind als **Quelle „Symcon“** markiert:
- Nur sie lassen sich über die Knöpfe unter der Liste **bearbeiten** (auch die Adresse selbst) und **löschen**; Einträge aus der ETS bearbeitet man mit dem Schalter **ETS-Adressen bearbeiten** (siehe unten).
- **Löschen** fragt in einem eigenen Fenster nach. Wird die Adresse noch verwendet, steht dort rot „⚠ Wird an n Stellen verwendet:“ mit den Stellen darunter – gelöscht wird nur der Eintrag im Adressbuch, die Geräte benutzen die Adresse weiter und zeigen danach „nicht im Adressbuch“. Der Knopf heißt dann „Trotzdem löschen“.
- Ein neuer Import aus der ETS lässt sie stehen. Kommt dieselbe Adresse aus der ETS, gilt ab dann der ETS-Eintrag.

**ETS-Adressen bearbeiten:** Der Schalter **ETS-Adressen bearbeiten** unter der Liste (Standard aus, beim nächsten Öffnen wieder aus) gibt jeder Zeile ein **Zahnrad**. Beim Einschalten erklärt ein Fenster, was das bedeutet. Im Zahnrad-Fenster:
- **Name** und **Beschreibung** lassen sich bei jeder Adresse ändern, die Adresse selbst nicht.
- Der **Datentyp** lässt sich nie ändern, solange eine Instanz die Adresse benutzt – die Instanz verlangt genau diesen Typ. Das Fenster sagt, welche Instanzen es sind; zum Korrigieren erst die Adresse in der Instanz leeren (✕).
- Bei einer **unbenutzten Adresse mit Datentyp aus der ETS** steht vor dem Datentyp der Schalter **Datentyp abweichend von der ETS ändern**; erst damit wird das Feld frei, und ein Fenster weist darauf hin, den Datentyp auch in der ETS zu ändern. Der Schalter wird nicht gespeichert. Ohne ETS-Datentyp ist das Feld gleich frei.
- **Auf den ETS-Stand zurücksetzen** (nur bei unbenutzten, schon geänderten Adressen) trägt den Stand aus der ETS wieder ein; gespeichert wird mit OK.

**Datentyp aus den Instanzen:** Benutzt eine Instanz eine Adresse, die im Adressbuch keinen Datentyp hat (oder nur den Haupttyp, z. B. „5“), trägt das Adressbuch beim Übernehmen der Instanz deren Datentyp ein. Ein vorhandener Datentyp wird nie überschrieben, und er bleibt, auch wenn die Instanz später gelöscht wird. Im Zahnrad-Fenster steht, woher er kommt („Typ 1.001 aus »Wandlampe« übernommen, 18.12.2026 …“).

**Abweichend von der ETS:** Jede Änderung – von Hand oder aus einer Instanz – steht in der Liste mit der Quelle **ETS, geändert**, im Zahnrad-Fenster neutral als „Abweichend vom ETS-Import vom …: Datentyp (dort 1.011)“ und oben im Formular als Bericht „12 Adressen in Symcon geändert – abweichend vom ETS-Import vom …“ mit dem Knopf **Geänderte anzeigen** (setzt *Anzeigen* auf „in Symcon geändert, abweichend von ETS“). Beim **nächsten Import** verschwindet die Markierung bei allen Adressen, die die ETS inzwischen genauso hat; die übrigen behalten den Stand aus Symcon und stehen im Bericht des Imports als „abweichend von der ETS (Symcon bleibt)“ mit ETS- und Symcon-Stand. Übernimm die Änderungen also auch in der ETS, damit beide wieder übereinstimmen.

**Eine Gruppenadresse – ein Datentyp** (Standard in allen Modulen, ab Build 160). So prüft es auch die ETS: Ein Objekt mit anderem Datentyp lässt sich dort mit einer Gruppenadresse nicht verknüpfen. Trägst du eine Adresse ein, die schon woanders verwendet wird – in einer anderen Zeile desselben connect2KNX Device, in einer anderen Instanz dieser Bibliothek oder in einer KNX-Instanz von Symcon (auch als weitere Rückmeldeadresse) –, gilt:

- **Anderer Datentyp:** Fehler. Unter dem Feld steht rot „Anderer Datentyp: 31/1/1 ist schon bei „Album“ als 16.000 – … eingetragen. Eine Gruppenadresse – ein Datentyp.“ Im connect2KNX Device wird die Adresse mit „OK“ im Zahnrad **nicht übernommen**; ein Fenster zeigt beide Variablen mit ihrem Datentyp und sagt, welche die Adresse behält. Wer zuerst da war, behält sie.
- **Gleicher Datentyp:** erlaubt, wie in der ETS. Unter dem Feld steht blau „ⓘ 31/1/1 wird bereits verwendet:“, darunter je Stelle eine Zeile („in diesem Device bei „Album““, „in „…“ (Instanz-Nummer)“) und die Empfehlung, je Funktion eine eigene Gruppenadresse zu nehmen. Nichts wird gesperrt. Bei mehr als zwei Stellen zeigt **Wo verwendet? …** im Adressbuch die ganze Liste.
- **„Gleich“ heißt:** gleicher Haupttyp, bei den 1-Byte-Werten zusätzlich gleiche Skalierung – 5.001 (Prozent) und 5.010 (Zahl 0–255) gelten als verschieden, ebenso 20.102 und 20.105. Bei KNX-Instanzen von Symcon ist nur der Haupttyp bekannt.
- **Im Betrieb:** Steht in einem connect2KNX Device dieselbe Adresse doch mit verschiedenen Datentypen (ältere Einstellungen), wird sie bei keiner der Zeilen benutzt, und der Überblick meldet es. Außerdem wertet kein Modul ein Telegramm aus, dessen Länge nicht zum Datentyp passt.
- Skripte werden nicht durchsucht; ohne Adressbuch-Instanz sieht ein Modul nur seine eigenen Zeilen.

**Ins Adressbuch übernehmen:** Überall, wo eine Adresse „nicht im Adressbuch“ ist, lässt sie sich übernehmen:
- im Adressbuch unter *Anzeigen* → **verwendet, aber nicht im Adressbuch** (listet alle Adressen aus den Geräten, die noch fehlen) – Zeile markieren, **Ins Adressbuch übernehmen …**; das Fenster ist mit Gerät und Feld vorbelegt;
- alle auf einmal: Fehlen Adressen, steht unter der Liste im Rahmen *Fehlende Adressen* der Knopf **Alle verwendeten übernehmen … (Anzahl)**. Das Fenster zeigt je Adresse eine Zeile mit Haken, Name (nach deiner Namensvorgabe, im Zahnrad der Zeile änderbar), Datentyp aus der Verwendung, Haupt- und Mittelgruppe und wo sie verwendet wird. **Angehakte übernehmen** legt sie als „in Symcon angelegt“ an – ohne deinen Klick kommt nichts ins Adressbuch. Gelbe Zeilen liegen in einer Gruppe, die das Adressbuch noch nicht kennt: den Gruppennamen im Zahnrad einer Zeile eintragen – das Zahnrad zeigt oben die Gruppenadresse und fragt nach „Name der Hauptgruppe 31“ bzw. „Name der Mittelgruppe 31/4“; danach steht der Name bei allen Zeilen dieser Gruppe. Rote Zeilen werden mit verschiedenen Datentypen verwendet und nicht übernommen. Adressen aus Zeilen eines Device ohne Haken „Aktiv“ stehen mit Variable und Datentyp da, bei „Verwendet in“ mit dem Zusatz „nicht aktiv“;
- im Fenster *Wo verwendet?* über den Knopf **Ins Adressbuch übernehmen …**;
- **direkt am Adressfeld** (ab Build 267): Steht neben einer eingetippten Adresse „nicht im Adressbuch“, gibt es dort den Knopf **Ins Adressbuch …**, in allen Geräten und in jedem Zahnrad. Das Fenster ist schon ausgefüllt: Der Name folgt der [Vorgabe im Adressbuch](#adressbuch-namen), der Datentyp kommt vom Feld und steht fest, die Beschreibung ist optional. *Speichern* legt den Eintrag sofort im Adressbuch an. Die Adresse im Gerät gilt wie immer erst mit *Änderungen übernehmen*. Hat die Haupt- oder Mittelgruppe noch keinen Namen, steht es dort. Vor dem Export für die ETS lässt er sich im Adressbuch ergänzen, sonst heißt sie „Hauptgruppe 31“ bzw. „Mittelgruppe 31/5“;
- im Auswahlfenster: **Auswählen** beginnt mit der Adresse aus dem Feld, wenn sie im Adressbuch fehlt. Eine andere lässt sich ins Suchfeld tippen. **Ins Adressbuch …** öffnet dasselbe Fenster.

<a id="adressbuch-liste"></a>

**Liste:** Die Spalte **Quelle** zeigt ETS, ETS, geändert oder Symcon, **Verwendet** wie oft die Adresse in den Geräten der Bibliothek eingetragen ist. Unter **Anzeigen**: alle Adressen, nur verwendete, nur in Symcon angelegte, die verwendeten, die noch nicht im Adressbuch stehen, oder die in Symcon geänderten. **Sortieren nach** (Adresse, Name, Gruppe, Datentyp, Quelle, Verwendet) ordnet **alle** Treffer, gezeigt werden dann die ersten 300. Die Pfeile in den Spaltenköpfen sortieren nur die angezeigten Zeilen. Die Knöpfe unter der Liste – **Neue Gruppenadresse erstellen …**, **Wo verwendet? …**, **Bearbeiten …** bzw. **Ins Adressbuch übernehmen …** und mit etwas Abstand **Löschen** – gelten für die markierte Zeile und sind ohne Markierung grau. Nach Speichern oder Löschen bleibt die gewählte Ansicht stehen.

Bei **connect2KNX Variable** geht es noch kürzer: Der Knopf *Aus Adressbuch wählen* neben dem Namen holt Name, Gruppenadresse und Datentyp in einem Schritt (siehe [connect2KNX Variable](#connect2knx-variable)). Für alle anderen Geräte – und wenn die Instanz anders heißen soll als in der ETS – gilt der folgende Weg.

**So nutzt man das Adressbuch am besten – die Reihenfolge macht den Unterschied:**
1. **Instanz gleich beim Anlegen richtig benennen** – so, wie die Lampe, der Zähler oder der Messwert in der ETS heißt. Wer das vergessen hat oder den Namen ändern will, trägt ihn oben im Formular im Feld **Name dieser Instanz** ein: Die Vorschläge suchen gleich nach dem neuen Namen, umbenannt wird die Instanz mit *Änderungen übernehmen*.
2. **Anbindung *Direkt am KNX-Gateway*** – das ist bei neuen Instanzen schon eingestellt.
3. **connect2KNX Variable: Datentyp und Einheit wählen.** Übernehmen muss man dafür nicht – Vorschlag, *Auswählen* und die Beschriftung der Adressfelder richten sich sofort nach dem gewählten Datentyp.
4. **Vorschlag neben dem ersten Adressfeld übernehmen** (oder über *Auswählen* gehen, wenn mehrere passen).
5. Die **übrigen Felder** bekommen ihre Vorschläge jetzt aus dem Namen der ersten Adresse – Status, Dimmen, Helligkeit und so weiter. Jeweils *Übernehmen*.
6. Erst zum Schluss **Änderungen übernehmen**.

Wer die Instanz nicht benennt, bekommt für das erste Feld keinen Vorschlag: Solange sie noch „connect2KNX …“ heißt, gibt es im Adressbuch nichts, das dazu passt. Dann den Namen oben im Formular eintragen oder die erste Adresse über *Auswählen* suchen – ab da funktionieren die Vorschläge für die übrigen Felder wie oben.

**Adresse auswählen statt eintippen:** In den Aktoren (Anbindung *Direkt am KNX-Gateway*) steht neben jedem Adressfeld der Knopf **Auswählen**. Er öffnet die Liste des Adressbuchs – schon eingeschränkt auf Adressen, deren Datentyp zum Feld passt (bei *Dimmen relativ* z. B. nur 3.x), dazu die Adressen ohne Datentyp. Mit dem Suchfeld (Adresse wie `10 4 8`, Name, Gruppe) und dem Haken *Nur Adressen mit Datentyp anzeigen* eingrenzen, Zeile anklicken, **Übernehmen** – die Adresse steht im Feld. Danach wie gewohnt *Änderungen übernehmen*. Sobald eine Zeile angeklickt ist, steht unter der Liste die Frage „Diese Adresse übernehmen?“ und darunter fett, was eingetragen wird – „15/3/111 – Name · 13.013 – Wirkenergie (kWh)“ mit dem vollen Namen, der in der Tabelle oft abgeschnitten ist. Die Spalte **Verwendet** zeigt, wie oft eine Adresse schon benutzt wird („–“, „1×“, „2×“): in anderen Instanzen nach dem gespeicherten Stand, in der eigenen nach dem, was gerade im Formular steht – auch wenn es noch nicht übernommen ist (im connect2KNX Device alle Zeilen der Liste). So sieht man, welche Adresse einer Reihe noch frei ist. Eine vollständig getippte Adresse, die nicht im Adressbuch steht, bleibt wählbar; steht sie dort mit einem Datentyp, der nicht zum Feld passt, wird sie nicht angeboten – darüber steht dann z. B. „15/3/10 hat in der ETS den Datentyp 9.001, dieses Feld braucht 14.x – nicht wählbar.“ In der Liste *Weitere Eingänge* wird die Adresse weiterhin eingetippt.

**Name neben dem Feld:** Rechts neben jedem gefüllten Adressfeld steht der Name (und die Beschreibung) aus dem Adressbuch – gleich nach dem Eintippen, Übernehmen oder Auswählen. Passt der Datentyp in der ETS nicht zum Feld (anderer Haupttyp), steht in der Zeile darunter rot und fett **„Falscher Datentyp“** – die Adresse wird dann nicht benutzt; kennt das Adressbuch die Adresse nicht, steht dort *nicht im Adressbuch*. Ohne Adressbuch bleibt die Stelle leer.

**Wo wird eine Adresse verwendet?** **Wo verwendet? …** geht immer: mit der markierten Zeile, sonst mit der Adresse aus dem Suchfeld (auch eine, die nicht im Adressbuch steht – z. B. `31/1/6` suchen, 0 Treffer, Knopf drücken), sonst mit leerem Feld zum Eintippen. Es öffnet sich ein breites Fenster: oben die Adresse (eintippbar, aus `1 1 8` wird `1/1/8`) mit Name, Datentyp und Quelle, darunter die Tabelle **ID | Instanz | Feld | Datentyp** mit jeder Stelle, an der die Adresse eingetragen ist (bei KNX-Szenen der Schritt). Verwenden Geräte sie mit verschiedenen Datentypen, steht eine rote Warnung darüber und ⚠ in der Zeile. Zeile markieren, dann **Instanz öffnen** (grau, solange keine Zeile markiert ist; bei nur einer Stelle gleich aktiv, z. B. „„Fort“ öffnen“). Darüber steht der **Pfad** der Instanz im Objektbaum; aufgeklappt zeigt der Bereich ihre **Objekt-ID** zum Kopieren, für die Suche „ID“ oben im Objektbaum. Fehlt die Adresse im Adressbuch, **Ins Adressbuch übernehmen …**. Durchsucht werden die gespeicherten Einstellungen aller Geräte dieser Bibliothek – gepflegt werden muss dafür nichts. Mit dem Haken *Auch KNX-Instanzen von Symcon durchsuchen* kommen die normalen KNX-Instanzen dazu – mit ihrer Gruppenadresse und ihren weiteren Rückmeldeadressen (Knopf *Mehr?* der KNX-Instanz); in der Spalte *Feld* steht dann z. B. „KNX-Instanz von Symcon (KNX DPT 9)“ oder „KNX DPT 9 – weitere Rückmeldeadresse“. Skripte werden nicht durchsucht. Der Haken bleibt gesetzt, solange das Formular offen ist.

**Welche Adressen werden mehrfach verwendet?** **Mehrfach verwendet? …** geht einmal durch alle Instanzen dieser Bibliothek und die KNX-Instanzen von Symcon und zeigt zwei Listen. Oben, rot: Gruppenadressen, die mit **verschiedenen Datentypen** verwendet werden – das ist ein Fehler (eine Gruppenadresse – ein Datentyp, wie in der ETS). Unten: Gruppenadressen, die mehrfach mit **gleichem Datentyp** verwendet werden – das ist erlaubt und nur zur Übersicht. Je Fundstelle eine Zeile mit Datentyp, Instanz und Zweck; Zeile markieren, dann öffnet der Knopf die Instanz. Die Prüfung läuft nur auf Klick und ändert nichts. Grenzen: Die KNX-Instanzen von Symcon melden nur den Haupttyp („KNX DPT 5“) – 5.001 und 5.010 lassen sich dort nicht unterscheiden; Stellen ohne bekannten Datentyp stehen mit „–“ in der Liste und lösen keinen Fehler aus; Skripte werden nicht durchsucht.

<a id="adressbuch-instanzen"></a>

**Instanzen finden (ab Build 267):** Der Bereich *4 · Instanzen finden* listet alle Instanzen von connect2KNX auf, mit Art, Ort im Objektbaum, Gruppenadressen und ID. Der Schalter **Auch KNX-Instanzen von Symcon** nimmt die übrigen dazu, z. B. „KNX DPT 1“.
- **Suchen** geht über Name, Ort, Gruppenadresse und ID, auch mit mehreren Wörtern. Eine ganze Gruppenadresse findet genau diese. **Art** grenzt auf ein Modul ein.
- Group Addresses stehen unter ihrem Device oder ihrer Appliance und sind nicht einzeln aufgeführt. Die Suche nach der Gruppenadresse führt dorthin.
- Zeile anklicken: Darunter erscheinen der Knopf zum Öffnen, der ganze Pfad und die Objekt-ID zum Kopieren. Mit der Lupe „ID“ im Objektbaum kommt man damit an die Stelle. Direkt hinspringen kann ein Modul in Symcon nicht.

<a id="adressbuch-namen"></a>

**Wie neue Adressen heißen:** Im Bereich **1 · Namen für neue Gruppenadressen** legst du einmal fest, wie connect2KNX Namen vorschlägt, wenn eine Adresse neu ins Adressbuch kommt – aus dem Zahnrad eines Device heraus oder über „Ins Adressbuch übernehmen …“. Ein fester Text vorn („Vorangestellt“, optional) und bis zu vier Bausteine in der Reihenfolge deiner Wahl: Gerät, Variable, Funktion, Richtung, Instanz-ID. Ab Werk: Gerät · Variable · Funktion, z. B. „Wohnzimmer Player Lautstärke dimmen“. Die Richtung steht als Kürzel (R · W · RW) oder als Wort (lesen · schreiben · beides) da, nie als Pfeil: R = das Gerät meldet auf die Adresse (Status), W = auf die Adresse wird geschrieben (Befehl ans Gerät), RW = beides auf einer Adresse. Beispiele unter den Feldern rechnen mit. Der Name bleibt ein Vorschlag und lässt sich beim Anlegen ändern; vorhandene Namen werden nicht angefasst.

<a id="adressbuch-standards"></a>

**Standards für „Schnell einrichten“ (ab Build 262):** Im Bereich *5 · Standards für „Schnell einrichten“* liegen die Vorlagen, die im connect2KNX Device mit *Als Standard speichern* entstehen, siehe [Auswahl und Standard](#device-auswahl). Die Liste nennt Modul, Geräteart, die ausgewählten Variablen und wann gespeichert wurde, mit Uhrzeit. *Standard löschen* entfernt die markierte Zeile, an vorhandenen Devices ändert das nichts.

<a id="adressbuch-export"></a>

**In Symcon angelegte Adressen in die ETS bringen:** Der Bereich **6 · Für die ETS exportieren** schreibt alle Gruppenadressen mit Quelle „Symcon“ als XML-Datei im Format der ETS – mit Name, Datentyp, Beschreibung und ihrer Haupt- und Mittelgruppe. Ist die Beschreibung leer, steht darin, wo die Adresse verwendet wird („connect2KNX: Licht Flur – Schalten“). Wer das nicht möchte, nimmt den Schalter **Leere Beschreibungen ausfüllen** heraus – dann bleiben leere Beschreibungen in der ETS leer. Im Fenster einer Adresse steht unter dem Feld *Beschreibung*, was beim Export darin stehen wird. Der Dateiname ist frei, vorbelegt mit dem Datum von heute. Mit dem Haken **Auch in Symcon geänderte ETS-Adressen** kommen die Adressen dazu, deren Name, Beschreibung oder Datentyp in Symcon geändert wurde. **Vorschau …** zeigt vorher in einer Tabelle, was in die Datei kommt – Adresse, Name, Datentyp, Gruppe, Beschreibung – und in der Spalte „Ändert in der ETS“, was beim Import passiert: „neu“ oder was überschrieben wird (diese Zeilen sind rot). **Export erstellen** legt die Datei als Medienobjekt unter dem Adressbuch ab und ersetzt sie bei jedem weiteren Export; **Datei herunterladen** speichert sie unter dem gewählten Namen auf dem eigenen Rechner. In der ETS: Ansicht „Gruppenadressen“, Rechtsklick, „Gruppenadressen importieren“. Die ETS gleicht dabei nicht ab – die Datei gewinnt: Was in ihr steht, wird angelegt oder ersetzt. Die Namen der Haupt- und Mittelgruppen schreibt connect2KNX deshalb so, wie sie aus der ETS importiert wurden. Beim ersten Mal bitte an einer Kopie des Projekts ausprobieren. Adressen, die nur aus der ETS stammen und unverändert sind, werden nicht exportiert.

**Vorschläge:** Rechts neben einem leeren Adressfeld erscheint, wenn das Adressbuch etwas Passendes kennt, ein Vorschlag mit Adresse, Name und Beschreibung und dem Knopf **Übernehmen**. Von selbst wird nichts eingetragen.

**Name übernehmen:** Wo neben der Gruppenadresse auch ein Name steht, gibt es den Knopf **Name der Gruppenadresse übernehmen**. Er setzt den Namen aus dem Adressbuch ein, danach lässt er sich ändern. Zu sehen ist er nur, wenn die eingetragene Adresse dort einen Namen hat. Es gibt ihn in connect2KNX Presence (Melder, Leuchten, Rollläden, Einträge), in der Weather Station (Fühler, eigene Messwerte, Schwellwerte) und beim Namen der Instanz in den drei Aktoren, connect2KNX Variable und Scene Actuator. Bei einer Leuchte zählt *Schalten*, sonst der Dimmwert, sonst der Status. Ist statt der Adresse eine Variable gewählt, heißt er **Name der Variable übernehmen**.
- Steht schon eine Adresse im Formular, zählt deren Name: Vorgeschlagen wird die Adresse mit den meisten gemeinsamen Wörtern (aus *X30 Wohnb. Ph. 2 schalten* wird für *Dimmen relativ* *X30 Wohnb. Ph. 2 Dim-Relativ*). Wie die Gruppenadressen aufgebaut sind, spielt dabei keine Rolle.
- Steht noch nichts drin, wird nach dem **Namen der Instanz** gesucht – in Name und Beschreibung der Adressen. Es lohnt sich also, den Aktor so zu nennen wie die Lampe in der ETS.
- Es zählt immer der Datentyp des Felds; Status-Felder bekommen nur Adressen mit „Status“, „Rückmeldung“ o. Ä. im Namen. Bei mehreren gleich guten Treffern steht dort nur die Anzahl – dann über **Auswählen** gehen; das Fenster öffnet schon passend vorgefiltert.
- Haben mehrere Felder denselben Datentyp (im RGB(W)- und TW-Aktor z. B. Helligkeit, Sättigung und die Kanäle – alles Prozentwerte), entscheidet ein **Stichwort im Namen** der Gruppenadresse: *… Farbe Rot setzen* passt zum Kanal Rot, *… Sättigung* zur Sättigung, *… Kaltweiß* zum Kanal Kaltweiß usw. Heißt eine Adresse anders, gibt es für diese Felder keinen Vorschlag – dann **Auswählen**.
- Für *Treppenlicht* gibt es einen Vorschlag, wenn eine passende Adresse „Treppenlicht“ im Namen trägt.

**Weitere Eingänge:** Unter der Liste fügt **Aus Adressbuch hinzufügen** eine Adresse als neue Zeile an (Funktion danach in der Zeile einstellen).

**Namen im Überblick:** Unter *Überblick* steht außerdem der Name zur Adresse, z. B. `Schalten: 10/1/8 – Lampe 8 schalten (1.001)`. Ist die Adresse in der ETS mit einem Datentyp angelegt, der nicht zum Feld passt, meldet der Überblick einen Hinweis, und die Adresse wird nicht benutzt. Die Aktoren speichern weiterhin die Adresse selbst und laufen auch ohne Adressbuch.

## Fehlersuche

- Ganz unten in jedem Instanz-Formular steht die **installierte Version** (z. B. „connect2KNX 1.5 (Build 65) vom 16.12.2026“). So sieht man sofort, ob ein Update angekommen ist.
- **Überblick** im Formular (unten): Ist alles in Ordnung, ist er zugeklappt und heißt „Überblick – alles in Ordnung“. Passt etwas nicht, ist er offen, heißt „Überblick – ⚠ n Hinweise“ und zeigt die Hinweise rot ganz oben; fehlt noch etwas, heißt er „… – noch nicht fertig eingerichtet“. Darunter die kurzen Zeilen zum Stand (Adressen, Datentypen, Adressbuch).
- **Debug-Fenster** der Instanz: Bei der Direktanbindung steht jedes empfangene und gesendete Telegramm mit Gruppenadresse und Rohdaten darin (`Empfangen 1/1/22` / `Senden 1/4/22`).
  - `Bestätigt 1/4/22 … ist auf dem Bus`: Das Gateway hat den gesendeten Status bestätigt.
  - `Status … kam von einem anderen Gerät`: Ein anderes Gerät (z. B. ein Panel) schreibt auf eine Status-Adresse – das bringt Taster und Aktor auseinander.
  - `Lampe … wurde außerhalb geändert`: Die Lampe hat einen anderen Wert gemeldet, der Aktor übernimmt ihn und sendet den Status.
- **Taster schaltet „verkehrt herum“** (Licht ist an, Taster sendet EIN): Der Taster wechselt immer zum Gegenteil des Werts, den er zuletzt gesehen hat. Sein Schaltobjekt muss deshalb auch die Adresse *Status EIN/AUS* hören (in der ETS als zweite Adresse verknüpfen). Im Debug steht dann, welcher der drei Fälle oben zuletzt vorkam.

## Lizenz und Markenhinweis

[CC BY-NC-SA 4.0](LICENSE) – Peter Chrisben

**Lizenz:** connect2KNX ist privat frei nutzbar (CC BY-NC-SA 4.0) – im eigenen Zuhause nutzen, anpassen und weitergeben, mit Namensnennung und unter derselben Lizenz. **Testen und Ausprobieren** ist für alle frei, auch für Integratoren in eigenen Test- und Vorführanlagen. Wer connect2KNX **gewerblich einsetzen** möchte, etwa bei Kunden oder in Firmengebäuden, meldet sich bitte per Privatnachricht im Symcon-Forum bei Peter Chrisben – dafür gibt es eine eigene Lizenz.

KNX, Hue und weitere genannte Namen sind Marken ihres jeweiligen Inhabers. connect2KNX ist ein privates Projekt und steht in keiner Verbindung zu den Herstellern – auch nicht zu Produkten mit ähnlichem Namen.
