# Änderungsprotokoll

*[🇬🇧 English version](CHANGELOG.en.md)*

## 2.8.3 – 2026-12-03

**Behoben**
- **Karte, Editor:** Er wirft keinen Fehler mehr, wenn sich bei geöffnetem Editor Zustände ändern, und übernimmt neue Werte und die Sprache sofort.
- **Karte:** Ohne gültigen Status (z. B. bei `show_outage: false` und ausgefallenem Wechselrichter) erscheint kein Status-Chip mehr mit dem rohen Text „unavailable“.
- **Karte, schmale Breiten:** Beschriftungen und Werte überlappen nicht mehr. Auf Handybreite ist der Ring kleiner, in schmalen Spalten stehen Ring und Kennzahlen untereinander. Im Abschnitts-Layout lässt sich die Karte nicht schmaler als einen halben Abschnitt ziehen.
- **Konfigurieren:** Trägst du dort erstmals eine maximale Ausgangsleistung oder eine String-Leistung ein, werden die Sensoren *Utilization* bzw. *Specific yield* jetzt wie bei der Ersteinrichtung ergänzt. Abgewählte Sensoren kommen bei bereits vorhandenen Werten nicht wieder.
- **Verbindung ändern:** Das Host-Beispiel steht wie bei der Einrichtung unter dem Feld statt in der Beschriftung.
- **README:** Die Aussage zu englischen Namen bezieht sich jetzt auf die Entity-IDs; die angezeigten Sensornamen sind übersetzt.

## 2.8.2 – 2026-11-30

**Behoben**
- **Standby:** Zeigt der Wechselrichter bei Gesamt- oder Tagesenergie den Platzhalter „x x x“, sind diese beiden Sensoren jetzt „unbekannt“ statt 0. So fällt der Gesamtertrag nicht auf 0 zurück und das Energie-Dashboard zeigt keinen falschen Ausschlag. Leistung und Spannungen bleiben im Standby bei 0.
- **Einrichtung:** Ein unerwarteter Fehler meldet jetzt „Unerwarteter Fehler“ statt „Verbindung fehlgeschlagen“, mit Details im Home-Assistant-Log.

## 2.8.1 – 2026-11-23

**Behoben**
- **Karte:** Beschriftungen, Einheiten und Nebentexte leiten ihr Grau aus der Hauptschrift ab. So bleibt der Unterschied zu den Werten auch in Themes erhalten, deren Sekundärfarbe fast so dunkel ist wie der Text. Der Status-Chip ist bei hellen Statusfarben besser lesbar, die Spannungs- und Stromzeilen bei den Strings sind kleiner und dezenter.
- **Karte:** Sie findet die Sensoren jetzt über das Gerät des Sensors „Aktuelle Leistung“ und nicht mehr nur über das Präfix. Haben die Sensoren andere Entity-IDs (z. B. `sensor.technik_kostal_piko_efficiency` mit Bereichsname davor), erscheinen Wirkungsgrad, Durchschnitt, Auslastung, spezifischer Ertrag und die String-Leistungen wieder.

## 2.8.0 – 2026-11-22

**Neu**
- **Ausfallmeldung:** Antwortet der Wechselrichter 30 Minuten lang nicht, schaltet der neue Binary Sensor „Problem“ ein und unter Reparaturen erscheint ein Hinweis, der nach der Rückkehr des Wechselrichters von selbst verschwindet. Mit dem Binary Sensor lässt sich eine Benachrichtigung auf das Handy einrichten.
- **Karte, neues Design:** Klarere Typografie (Großbuchstaben-Labels, kleine graue Einheiten), weniger Trennlinien, ein Farbverlauf hinter Ring und Kennzahlen, Kacheln mit Icons, ein dünnerer Ring (nachts gestrichelt), ein höherer Verlauf mit Hilfslinien und Peak-Pille sowie ein Status-Chip mit Punkt.
- **Karte, Ausfall-Zustand:** Antwortet der Wechselrichter nicht, zeigt die Karte „Keine Verbindung seit …“, einen gestrichelten Ring in Warnfarbe und im Verlauf eine farbige Markierung. Die Anzeige lässt sich mit `show_outage: false` (oder im Editor) abschalten.

**Behoben**
- **Karte:** Fehlen im Leistungsverlauf Werte (z. B. bei einem Ausfall oder über Nacht), verbindet die Linie die Lücke nicht mehr schräg, sondern bleibt bei 0 und springt erst dort hoch, wo wieder Daten vorliegen.

## 2.7.0 – 2026-11-17

**Neu**
- **Karte:** Nachts zeigt sie statt Nullwerten eine Zusammenfassung (Peak heute, zuletzt aktiv). Der Verlauf ist höher, hat eine Flächenfüllung und eine Peak-Markierung, die Zeitachse nennt Wochentag und „Jetzt“. Der Ring hat einen Farbverlauf mit Sonnen- bzw. Mond-Symbol, und jeder String hat eine eigene Farbabstufung. Unten stehen Gesamtertrag, vermiedenes CO₂ (`co2_factor`) und, mit `price`, die Ersparnis von heute.

**Behoben**
- **Karte:** Der leere Tooltip-Rahmen unter „Leistungsverlauf“ wird nicht mehr angezeigt.

## 2.6.1 – 2026-11-13

**Behoben**
- **Karte:** Sie wird nur noch neu gezeichnet, wenn sich ihre eigenen Entitäten ändern (kein Einfrieren des Tooltips mehr). Auf Touchgeräten lässt sich das Dashboard wieder über den Verlauf hinweg scrollen. Die Farbe wird escaped, und geleerte Felder im Editor setzen die Standardwerte, statt die Karte zu beschädigen.
- **Zugangsdaten:** Beim Ändern der Verbindung und bei der erneuten Anmeldung wird das Passwort verdeckt eingegeben und beim Ändern nicht mehr vorausgefüllt. Eine Host-Eingabe ohne `http://` wird akzeptiert.
- **Sensoren:** Abgewählte Sensoren bleiben nicht mehr als verwaiste Entitäten zurück. Fällt die BA-Seite dauerhaft aus, werden die Verbrauchssensoren nach der üblichen Zeit unbekannt, statt den letzten Wert zu behalten.

## 2.6.0 – 2026-11-06

**Neu**
- **Visueller Editor** für die Lovelace-Karte: Entity-Auswahl, Hauptanzeige, Farbe, Blöcke, Details, Verlaufsdauer und Ring-Maximum.
- **Mouseover im Leistungsverlauf:** Cursorlinie, Punkt und Tooltip mit Zeit und Leistung (auch per Fingertipp).

## 2.5.0 – 2026-11-06

**Neu**
- **Eigene Lovelace-Karte** `custom:kostal-piko-card`: Ring, Kennzahlen, Verlauf, Strings und Phasen, mit Optionen für Hauptanzeige, Farbe, Blöcke und Details. Die Integration lädt sie selbst. Strings ohne installierte Leistung werden ausgeblendet.
- Die String-Leistungssensoren tragen das Attribut `installed_power`, *Current power* und *Utilization* das Attribut `max_output_power` (nur mit Anlagendaten).

**Geändert**
- Die Integration hängt jetzt von `frontend` und `http` ab (für die Karte).

## 2.4.0 – 2026-11-06

**Neu**
- **Schritt „Anlagendaten“** in Einrichtung und unter **Konfigurieren** (optional): installierte Leistung je String in Wp und maximale (gedrosselte) Ausgangsleistung in W. Ein leerer String gilt als ungenutzt.
- **Sensor „Utilization“** (`sensor.kostal_piko_utilization`): AC-Leistung in Prozent der maximalen Ausgangsleistung.
- **Sensor „Specific yield“** (`sensor.kostal_piko_specific_yield`): Tagesertrag in kWh je installiertem kWp.

**Geändert**
- **Wirkungsgrad ist ohne DC-Leistung 0 %** statt „unbekannt“ (Nacht, Standby).

## 2.3.0 – 2026-11-04

**Neu**
- **Sensor „Average power 15 min“** (`sensor.kostal_piko_average_power_15_min`, optional): Mittelwert der AC-Leistung über die letzten 15 Minuten, ersetzt einen Statistik-Helfer auf `current_power`.

**Geändert**
- **Einrichtung in zwei Schritten:** zuerst die Verbindung, dann die Sensorauswahl. Vorausgewählt ist, was der Wechselrichter liefert (nur vorhandene Strings und Phasen; BA-Sensoren nur mit gemeldeten Werten). Die Sensoren sind in Gruppen geordnet und zeigen lesbare Namen (auch unter **Konfigurieren**), das Passwortfeld ist verdeckt und die Felder haben Hilfetexte. Bestehende Einträge bleiben unverändert.
- **Sensornamen übersetzt** (Deutsch und Englisch, z. B. „Aktuelle Leistung“). Nur der angezeigte Name ändert sich, Entity-IDs und `unique_id` bleiben gleich, auch bei neuen Installationen mit deutscher Oberfläche. Selbst vergebene Namen bleiben erhalten.

## 2.2.0 – 2026-11-04

**Neu**
- **Eigener Client** (`client.py`) statt der Bibliothek `kostalpiko`: asynchron über die HTTP-Verbindung von Home Assistant, ohne private Methoden und ohne Versionsbegrenzung. Das Auslesen der Seiten beruht auf `kostalpiko` (MIT, siehe [NOTICE](NOTICE)). Getestet mit Beispielseiten von fünf Layouts und den Seiten eines echten PIKO 10.1.
- **Falsches Passwort wird erkannt** (HTTP 401): Beim Einrichten erscheint „Benutzername oder Passwort ist falsch“, im Betrieb startet Home Assistant eine **erneute Anmeldung** (Reauth) statt endlos Fehler zu loggen.
- **Skript `scripts/check_inverter.py`** liest einen Wechselrichter mit dem Client aus und gibt alle Werte aus (Passwort wird abgefragt).

**Neu (Fortsetzung)**
- **Abfrageintervall einstellbar** (10 bis 600 Sekunden, Standard 30) über **Konfigurieren**. Die Zeit bis „nicht verfügbar“ bleibt bei etwa 90 Sekunden, unabhängig vom Intervall.

**Geändert**
- **Nicht unterstützte Wechselrichter** werden beim Einrichten klar gemeldet („Dieser Wechselrichter wird nicht unterstützt“, mit Hinweis auf ein Issue) statt „Verbindung fehlgeschlagen“. Dazu liest die Einrichtung auch die Messwert-Seite. Die Log-Meldung eines fehlgeschlagenen Updates behauptet nicht mehr, der Wechselrichter sei nicht erreichbar.
- **Wirkungsgrad geglättet:** Er wird über die letzten 5 Minuten gemittelt (Summe AC ÷ Summe DC) statt aus einem einzelnen Abruf berechnet, der bei wechselnder Einstrahlung um mehrere Prozent schwankte.
- Abhängigkeit `lxml` statt `kostalpiko`. Mindestversion Home Assistant **2025.8.0** (Options-Flow lädt die Integration selbst neu).
- Eine unbekannte Seitenstruktur (andere Anzahl von Werten) wird als Fehler gemeldet statt still „unbekannt“ zu liefern.
- Die BA-Sensoren zeigen die vom Wechselrichter gelieferten Werte (z. B. 0 W) statt eines Textes „No BA sensor installed“.

## 2.1.0 – 2026-11-04

**Neu**
- **Berechnete Sensoren:** *String 1/2/3 power* (Spannung × Strom je String), *DC power* (Summe) und *Efficiency* (AC ÷ DC in %). Sie ersetzen entsprechende Template-Sensoren. Ohne DC-Eingang (Standby) ist der Wirkungsgrad „unbekannt“ statt 0 %.
- **Neu konfigurieren:** Host und Zugangsdaten lassen sich ändern, ohne die Integration zu löschen (Ablehnung bei anderer Seriennummer). Entitäten und Verlauf bleiben erhalten.
- **Diagnose-Download** (Host, Benutzername, Passwort und Seriennummer geschwärzt) und `PARALLEL_UPDATES`.
- **Options-Flow:** Die überwachten Sensoren lassen sich nachträglich über **Konfigurieren** ändern, ohne die Integration zu löschen. Entity-IDs bleiben erhalten.
- **Übersetzungen:** Deutsch und Englisch für Einrichtung, Optionen und Fehlermeldungen.
- **Tests:** Automatisierte Tests gegen Home Assistant 2026.10.4 (Config-Flow, Options-Flow, Einrichtung, Entladen/Neuladen, Erhalt bestehender Entitäten, Berechnungen).

**Geändert**
- **Ausfall wird erkannt:** Nach drei fehlgeschlagenen Abrufen in Folge (~1,5 Minuten) werden die Sensoren „nicht verfügbar“ statt veraltete Werte weiterzuzeigen; Ausfall und Wiederherstellung werden je einmal geloggt. Die Bibliothek `kostalpiko` verschluckt Netzwerkfehler, deshalb werden die Seiten des Wechselrichters jetzt direkt abgefragt (`kostalpiko` auf `>=0.6,<0.7` begrenzt). Ohne diese Änderung zeigten Sensoren bei einem Ausfall weiter den letzten Wert.
- **Gemeinsamer `DataUpdateCoordinator`** (30 s) statt eines gedrosselten Abrufs je Sensor. Die Sensoren nutzen die native Sensor-API (`native_value`, `native_unit_of_measurement`) mit echter `device_class` und `state_class` statt Attributen. Entity-ID, Name, `unique_id` und Gerät bleiben unverändert.
- **Einrichtung beim Start:** Ist der Wechselrichter nicht erreichbar, versucht Home Assistant es automatisch erneut. Bisher blieb die Integration bis zu einem manuellen Neuladen ohne Sensoren.
- **Seriennummer als Kennung** des Eintrags: derselbe Wechselrichter kann nicht doppelt angelegt werden. Bestehende Einträge erhalten sie beim nächsten Start.
- **Metadaten:** `iot_class: local_polling`, `integration_type: device`, korrekte Dokumentations- und Issue-Links; Mindestversion Home Assistant 2024.12.0.

**Korrigiert**
- **Verbindungsprüfung im Config-Flow** erkannte weder einen nicht erreichbaren Wechselrichter noch falsche Zugangsdaten und legte den Eintrag trotzdem an.
- **Hängende Updates:** Ein einzelner Netzwerkfehler konnte alle weiteren Updates bis zum Neustart blockieren.
- **Reload/Entladen:** Die Sensor-Plattform wurde nicht entladen; ein Neuladen konnte doppelte Entitäten erzeugen.
- **BA-Sensoren** lieferten den Text „No BA sensor installed“ als Zustand von Leistungssensoren; jetzt „unbekannt“.
- Fehler in der Host-Prüfung bei Einträgen ohne Host in den Daten.

**Entfernt**
- Die YAML-Einrichtung über einen `kostal:`-Block in der `configuration.yaml`. Bestehende Einträge laufen weiter.
