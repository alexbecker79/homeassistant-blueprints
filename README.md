# Home Assistant Blueprints

Blueprints für Home Assistant.

## Hausakku nachts aus dem Netz laden (einfach)

Lädt den Hausspeicher in einem einstellbaren Zeitfenster (Standard 00:01 bis 05:00) aus dem Netz auf einen festen Ziel-Ladezustand, mit festem Ladestrom. Bei Erreichen des Ziels oder am Ende des Fensters schaltet der Wechselrichter zurück in den Normalbetrieb, und der normale Ladestrom wird wiederhergestellt. Getestet mit GoodWe (Betriebsmodus `eco_charge` / `general`).

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Falexbecker79%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhausakku_nachtladung.yaml)

Import-Link für „Blueprint importieren“ in Home Assistant:

```
https://github.com/alexbecker79/homeassistant-blueprints/blob/main/blueprints/automation/hausakku_nachtladung.yaml
```

### Voraussetzungen

- Betriebsmodus des Wechselrichters als `select`-Entität
- Einstellbare Batterieladestrom-Begrenzung als `number`-Entität (in Ampere)
- Ladezustand des Akkus als Sensor
- Vier Helfer:

| Typ | Beispielname | Min | Max | Schritt | Einheit |
| --- | --- | --- | --- | --- | --- |
| Schalter | Netzladung einfach | | | | |
| Zahlenwert | Netzladung Ziel SoC | 10 | 100 | 5 | % |
| Zahlenwert | Netzladung Ladestrom | 1 | 25 | 1 | A |
| Zahlenwert | Batterieladestrom normal | 1 | 25 | 1 | A |

Max beim Ladestrom = maximaler Ladestrom des Akkus.

**Wichtig:** Nur eine Automation darf den Wechselrichter steuern. Eine bestehende Automation mit derselben Aufgabe vorher deaktivieren.

### Dashboard

Eine passende Dashboard-Ansicht „Akku laden“ liegt in [`dashboards/akku_laden.yaml`](dashboards/akku_laden.yaml): Statuszeile („heute Nacht wird bis X % geladen“), Schalter und Regler, Akku-Anzeige und Verlauf. Einfügen: Dashboard → Stift → „+“ neben den Ansichts-Reitern → drei Punkte → „In YAML bearbeiten“ → Inhalt einfügen → Speichern. Bei anderen Anlagen die Entitäten anpassen.

## Hausakku manuell aus dem Netz laden

Startet und beendet die Netzladung des Hausspeichers rein per Schalter, ohne Zeitfenster und ohne Ziel-Ladezustand. Der Ladestrom wird in Prozent eingestellt (1–100 %), 100 % entspricht dem maximalen Ladestrom (Standard 25 A, also 4 % ≈ 1 A). Wird der Prozentwert während der Ladung geändert, wird der Wechselrichter sofort nachgeführt. Beim Ausschalten geht der Wechselrichter zurück in den Normalbetrieb und der normale Ladestrom wird wiederhergestellt. Nach einem Neustart von Home Assistant wird eine laufende Ladung wieder hergestellt.

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Falexbecker79%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fhausakku_netzladung_manuell.yaml)

Import-Link für „Blueprint importieren“ in Home Assistant:

```
https://github.com/alexbecker79/homeassistant-blueprints/blob/main/blueprints/automation/hausakku_netzladung_manuell.yaml
```

### Voraussetzungen

- Betriebsmodus des Wechselrichters als `select`-Entität
- Einstellbare Batterieladestrom-Begrenzung als `number`-Entität (in Ampere)
- Helfer:

| Typ | Beispielname | Entität | Min | Max | Schritt | Einheit | Anzeige |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Schalter | Akku Sofortladung | input_boolean.akku_sofortladung | | | | | |
| Zahlenwert | Akku Sofortladung Strom | input_number.akku_sofortladung_strom | 1 | 100 | 1 | % | Schieberegler |
| Zahlenwert | Batterieladestrom normal | input_number.batterieladestrom_normal | 1 | 25 | 1 | A | |

Den Helfer „Batterieladestrom normal“ gibt es schon, wenn die Nachtladung eingerichtet ist; er wird mitbenutzt.

### Dashboard

Ansicht „Akku manuell“ in [`dashboards/akku_manuell_laden.yaml`](dashboards/akku_manuell_laden.yaml): Statuszeile mit Umrechnung in Ampere, großer Ein/Aus-Knopf, Schieberegler, Akku-Anzeige, Wechselrichter-Status und Verlauf. Einfügen wie oben beschrieben.

### Zusammenspiel mit der Nachtladung (Vorrang)

Die manuelle Ladung und die Nachtladung steuern denselben Betriebsmodus und dieselbe Ladestrom-Begrenzung. Ohne Anpassung gilt:

- Die Nachtladung beendet eine manuelle Ladung, sobald der Akku über ihrem Ziel liegt (der Auslöser „Ziel erreicht“ greift bei jeder Ladung im Lademodus) und spätestens um 05:00. Der manuelle Schalter geht dann nach 30 Sekunden von selbst aus, das Dashboard bleibt also ehrlich.
- Um 00:01 überschreibt die Nachtladung den manuell eingestellten Ladestrom.
- Wird der manuelle Schalter während einer laufenden Nachtladung ausgeschaltet, endet auch die Nachtladung.

Beim Blueprint „Hausakku nachts aus dem Netz laden (einfach)“ reicht es, im optionalen Eingang „Vorrang-Schalter“ den Schalter `input_boolean.akku_sofortladung` auszuwählen. Bei einer eigenen Nachtlade-Automation sowohl im Start-Zweig als auch im Stopp-Zweig (Auslöser `stopp` / `ziel_erreicht`) diese Bedingung ergänzen:

```yaml
- condition: state
  entity_id: input_boolean.akku_sofortladung
  state: "off"
```

Dann gilt: Solange „Akku Sofortladung“ an ist, hält sich die Nachtladung komplett heraus. Ausgeschaltet wird nur über den Schalter.

**Achtung:** Die manuelle Ladung hat kein Ziel und keine Zeitgrenze. Im Lademodus entlädt sich der Akku nicht ins Haus. Nach dem Laden also wieder ausschalten.

## evcc-Ladeplan abhängig vom Ladezustand (MQTT)

Prüft zu einer festen Uhrzeit (Standard 22:00), ob das Auto an der Wallbox angesteckt ist und wie voll es ist. Liegt der Ladezustand unter der Schwelle (Standard 50 %), setzt die Automation in evcc einen Ladeplan (Standard 70 % bis 06:00). Sonst wird ein vorhandener Plan gelöscht. Home Assistant spricht dafür per MQTT direkt mit evcc, eine HACS-Integration ist nicht nötig.

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Falexbecker79%2Fhomeassistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fevcc_ladeplan_soc.yaml)

Import-Link für „Blueprint importieren“ in Home Assistant:

```
https://github.com/alexbecker79/homeassistant-blueprints/blob/main/blueprints/automation/evcc_ladeplan_soc.yaml
```

### Voraussetzungen

- evcc ist mit demselben MQTT-Broker verbunden wie Home Assistant (Abschnitt `mqtt:` in der evcc-Konfiguration, Präfix Standard `evcc`).
- MQTT-Sensoren aus [`packages/evcc_mqtt_sensoren.yaml`](packages/evcc_mqtt_sensoren.yaml) in `configuration.yaml` einfügen und Home Assistant neu starten. Sie liefern Ladezustand, „angesteckt“, Fahrzeugname, Lademodus und „Ladeplan aktiv“ von Ladepunkt 1.
- Ein Schalter-Helfer, z. B. „ID5 Nachtplan“ (`input_boolean.id5_nachtplan`).
- Der Fahrzeugname aus evcc, wie er unter `evcc/loadpoints/1/vehicleName` steht (z. B. `id5` oder `db:1`), z. B. im MQTT Explorer nachsehen.
- Lademodus in evcc auf PV bzw. Smart: Ladepläne greifen nur dort.
