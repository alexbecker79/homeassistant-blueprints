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
