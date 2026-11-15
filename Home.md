**Laden ohne Mauer.**

Freie Ersatzfirmware für die Ladesteuerung **EV-CC-AC1-M3-CBC-RCM-ETH** (STM32F207VET6),
wie sie u. a. in der wallbe Eco 2.0 verbaut ist. Zielgruppe: versierte Anwender.
Vermutlich ebenfalls passend, aber **ungetestet:** wallbe Eco 2.0s, Compleo eco und
E3/DC easy connect (gleiche Ladesteuerung; Bootloader und Bestückung nicht geprüft).

**Status:** Firmware vollständig nach Spezifikation implementiert und auf dem PC getestet
(Unit-Tests, Ende-zu-Ende-Simulation, Browser, evcc). An der Steuerung einer wallbe Eco 2.0
**ohne Last** geprüft: Ein-/Ausgänge, Verriegelung, Netz unter Last, MQTT, Update über die
Weboberfläche und Rückweg zur Originalfirmware, mit Prüfstecker auch CP-PWM, Schütz und
Fehlerstrom-Abschaltung. An einer zweiten wallbe Eco 2.0 lädt Wallfree ein Fahrzeug
(einphasig, 16 A) mit evcc im Dauerbetrieb. **Dreiphasiges Laden und andere Fahrzeuge sind
nicht geprüft.**
Eine Ladesteuerung schaltet Netzspannung und überwacht Fehlerströme. Fehler in der Firmware
können Menschen gefährden. Software-Tests belegen keine elektrische Sicherheit.

## Funktionen

**Laden**

- Ladeablauf nach IEC 61851-1: Control Pilot mit PWM, Kabelerkennung (Proximity), Ladeschütz,
  Steckerverriegelung mit Rückmeldung (dauernd wie bei Phoenix oder gepulst wie bei wallbe,
  einstellbar).
- Alle Betriebsarten, die DIP-Schalter und Drehschalter der Steuerung erlauben, dazu die
  Funktionen der fünf Eingänge und vier Ausgänge wie in der Originalfirmware.
- Fehlerstromüberwachung mit Selbsttest des Sensors, Schützüberwachung (Spannung hinter dem
  Schütz), Prüfung von CP, Kabelkodierung und Versorgung; bei Fehlern sicherer Zustand (Schütz
  aus, Ladesignal weg). Überstromabschaltung ist vorbereitet, aber ohne Messquelle der
  Ladelogik nicht verfügbar (der Energiezähler dient nur der Anzeige).
- Eigener Schutzthread im 1-ms-Takt, Watchdog, geordnetes Ladeende vor jedem Neustart, Prüfsumme
  des eigenen Abbilds (ein beschädigtes Abbild lädt nicht).

**Anbindung**

- [evcc](https://evcc.io) über die Vorlage `tinkerforge-warp-ws`: Wallfree spricht die WARP-API
  (HTTP und WebSocket) mit Benutzer und Passwort (Digest).
- MQTT mit Zuständen, Ereignissen und optionaler Stromvorgabe; Home-Assistant-Erkennung
  (Gerät mit Sensoren und Ladestrom-Feld legt sich selbst an); Broker per Name oder Adresse.
- Energiezähler über RS-485/Modbus RTU zur Anzeige und für evcc: ABB B23, Eastron SDM630,
  Eastron SDM72D-M (beide Versionen). Nicht für Schutzfunktionen.
- Uhrzeit per Zeitserver (SNTP).

**Weboberfläche** (im Flash, ohne Cloud)

- Übersicht mit Zustand, Ladestrom und Vorgabe-Tasten, letzten Ereignissen.
- Status: Verlauf über 48 h, Zustand von Netzwerk, Uhrzeit, MQTT und Zähler, Fehler mit
  Rücksetzbedingung, Ereignisprotokoll (übersteht Neustarts, mit Fehlversuchen bei der Anmeldung).
- Einstellungen für Netzwerk, MQTT, Zähler und Anmeldedaten.
- Expertenansicht (je Browser einschaltbar): Parameter der Ladelogik mit Bereich,
  Werkseinstellung und Erklärung, Ladestromgrenzen, Zählerwerte, innere Zustände der
  Ladelogik, CP-Oszilloskop.
- Firmware-Update über den Bootloader der Steuerung, mit Vorprüfung der Datei und Prüfung
  des Ergebnisses.
- Bedienungsanleitung: [docs/anleitung/weboberflaeche.md](Bedienungsanleitung);
  Vergleich mit der Originaloberfläche: [docs/vergleich-weboberflaeche.md](Weboberfläche-vorher-und-nachher).

**Wartung**

- Rückweg zur Originalfirmware über denselben Bootloader; die Originaleinstellungen bleiben
  dabei erhalten (auf einer Steuerung geprüft). Ein Import dieser Einstellungen in Wallfree ist
  eingebaut (auf einer Steuerung geprüft).
- Konsole in der Weboberfläche für Diagnose (Expertenansicht, mit Anmeldung).
- Notweg zum Bootloader über den Reset-Taster, falls die Weboberfläche nicht mehr erreichbar ist.
- Kompletter Simulator auf dem PC: die ganze Firmware mit nachgebildeter Hardware, Fahrzeug,
  Zähler und Bootloader, Weboberfläche und evcc wie an der echten Steuerung.

**Nicht enthalten:** OCPP, RFID (als Erweiterung vorgemerkt), Modbus TCP, Mobilfunk, Lastmanagement mehrerer Boxen (kann
evcc), HTTPS.

Fertige Abbilder: [Releases](https://github.com/coolchip/wallfree/releases). Anleitungen für
Anwender gibt es auch im [Wiki](https://github.com/coolchip/wallfree/wiki); es wird mit
`scripts/wiki-export.py` aus `docs/` erzeugt, Quelle bleibt `docs/`.

Was Wallfree anders macht als die Originalfirmware und worauf man beim Umrüsten achten muss:
[Unterschiede zur Originalfirmware](Unterschiede-zur-Originalfirmware). Aufspielen und
Rückweg Schritt für Schritt: [Umrüsten auf Wallfree und zurück](Umrüsten).

## Lizenz

Apache-2.0, siehe [LICENSE](https://github.com/coolchip/wallfree/blob/main/LICENSE). Ausnahme: Fremdcode unter [web/vendor/](https://github.com/coolchip/wallfree/tree/main/web/vendor) (htm: Apache-2.0, Preact: MIT, siehe dortige README). Lizenzen der Software im Firmware-Abbild: [Technik und Lizenzen](Technik-und-Lizenzen); die Steuerung zeigt sie unter System.

## Seiten

- [Startseite](https://github.com/coolchip/wallfree/blob/main/Home)
- [Umrüsten auf Wallfree und zurück](https://github.com/coolchip/wallfree/blob/main/Umrüsten)
- [Hardware der Steuerung](https://github.com/coolchip/wallfree/blob/main/Hardware)
- [Bedienungsanleitung](https://github.com/coolchip/wallfree/blob/main/Bedienungsanleitung)
- [Unterschiede zur Originalfirmware](https://github.com/coolchip/wallfree/blob/main/Unterschiede-zur-Originalfirmware)
- [Weboberfläche vorher und nachher](https://github.com/coolchip/wallfree/blob/main/Weboberfläche-vorher-und-nachher)

Für Entwickler: Bauen, Testen und Aufbau des Quelltexts stehen im [README des Repositorys](https://github.com/coolchip/wallfree#bauen).
