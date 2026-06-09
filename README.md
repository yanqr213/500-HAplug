# SunEnergyXT 500 HA Plug Test

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![License][license-shield]](LICENSE)

## Language / Sprache / 语言

- [Deutsch](README.md) (default)
- [中文](README.zh.md)
- [English](README.en.md)

## Einführung

SunEnergyXT 500 HA Plug Test ist eine benutzerdefinierte Integration für Home Assistant, mit der Sie SunEnergyXT 500-Serien-Wechselrichter überwachen und steuern können.

## Funktionen

- Überwachung des Echtzeitstatus und der Daten des Wechselrichters
- Steuerung verschiedener Modi und Einstellungen des Wechselrichters
- Anpassung der Parameter des Wechselrichters
- Unterstützung der automatischen Geräteerkennung über Zeroconf

## Installation

### Installation über HACS (empfohlen)

1. Öffnen Sie HACS in Home Assistant
2. Klicken Sie auf die drei Punkte in der oberen rechten Ecke und wählen Sie "Custom repositories"
3. Geben Sie die Repository-Adresse ein: https://github.com/yanqr213/500-HAplug
4. Wählen Sie "Integration" als Kategorie
5. Klicken Sie auf "Add"
6. Suchen Sie nach "SunEnergyXT 500 HA Plug Test"
7. Klicken Sie auf "Herunterladen"
8. Starten Sie Home Assistant neu

### Manuelle Installation

1. Laden Sie das neueste [Release-Paket](https://github.com/yanqr213/500-HAplug/releases) herunter
2. Entpacken Sie es in das Verzeichnis `config/custom_components/`
3. Stellen Sie sicher, dass die Verzeichnisstruktur `config/custom_components/sunenergyxt_test/` ist
4. Starten Sie Home Assistant neu

#### Beispiel der endgültigen Verzeichnisstruktur

```
custom_components
    ├── sunenergyxt_test
        ├── __init__.py
        ├── button.py
        ├── config_flow.py
        ├── const.py
        ├── coordinator.py
        ├── manifest.json
        ├── number.py
        ├── sensor.py
        ├── switch.py
        ├── text.py
        └── translations
            ├── de.json
            ├── en.json
            └── zh-Hans.json
```

## Konfiguration

1. Gehen Sie in Home Assistant zu "Konfiguration" > "Geräte & Dienste"
2. Klicken Sie auf "+ Integration hinzufügen"
3. Suchen Sie nach "SunEnergyXT 500 HA Plug Test"
4. Folgen Sie den Anweisungen, um den Konfigurationsprozess abzuschließen
   - Geben Sie die IP-Adresse des Wechselrichters ein
   - Geben Sie die Seriennummer des Wechselrichters ein

## Entitätsbeschreibung

### Sensor

| Entitäts-ID | Name | Einheit | Beschreibung |
|------------|------|---------|-------------|
| WS | WLAN-SSID | - | Wi-Fi-Netzwerkname |
| WR | WLAN-Signalstrke | dB | Wi-Fi-Signalstrke |
| ST | Systemstatus | - | Systemstatus |
| IW | Gesamteingangsleistung des Systems | W | Gesamte Eingangsleistung |
| OP | Gesamtausgangsleistung des Systems | W | Gesamte Ausgangsleistung |
| PV | PV-Gesamteingangsleistung | W | PV-Gesamteingangsleistung |
| PV1 | PV 1 Eingangsleistung | W | PV-String 1 Leistung |
| PV2 | PV 2 Eingangsleistung | W | PV-String 2 Leistung |
| PV3 | PV 3 Eingangsleistung | W | PV-String 3 Leistung |
| PV4 | PV 4 Eingangsleistung | W | PV-String 4 Leistung |
| II1 | PV 1 Eingangsstrom | A | PV-String 1 Eingangsstrom |
| II2 | PV 2 Eingangsstrom | A | PV-String 2 Eingangsstrom |
| II3 | PV 3 Eingangsstrom | A | PV-String 3 Eingangsstrom |
| II4 | PV 4 Eingangsstrom | A | PV-String 4 Eingangsstrom |
| VP1 | PV 1 Eingangsspannung | V | PV-String 1 Eingangsspannung |
| VP2 | PV 2 Eingangsspannung | V | PV-String 2 Eingangsspannung |
| VP3 | PV 3 Eingangsspannung | V | PV-String 3 Eingangsspannung |
| VP4 | PV 4 Eingangsspannung | V | PV-String 4 Eingangsspannung |
| GP | Systemleistung am Netzanschluss | W | Netzanschlussleistung |
| LP | Systemleistung am Lastanschluss | W | Lastanschlussleistung |
| GD1 | Heutige Netzladung | kwh | Heutige Netzladung |
| GD2 | Heutige Netzeinspeisung | kwh | Heutige Netzeinspeisung |
| LD | Heutige Off-Grid-Ausgabe | kwh | Heutige Off-Grid-Ausgabe |
| SC | System-Speicherlevel | % | System-Batteriestand |
| SC0 | Kopfspeicher | % | Hauptgert-Batteriestand |
| SC1 | Erweiterungsspeicher 1 | % | Erweiterungsgert 1 Batteriestand |
| SC2 | Erweiterungsspeicher 2 | % | Erweiterungsgert 2 Batteriestand |
| SC3 | Erweiterungsspeicher 3 | % | Erweiterungsgert 3 Batteriestand |
| SC4 | Erweiterungsspeicher 4 | % | Erweiterungsgert 4 Batteriestand |
| SC5 | Erweiterungsspeicher 5 | % | Erweiterungsgert 5 Batteriestand |
| ON | Anzahl der Online-Batteriepacks | - | Anzahl der Online-Batteriepacks |
| ES | Firmware-Version (Wi-Fi) | - | Firmware-Version (Wi-Fi-Einheit) |
| BS0 | Firmware-Version (BMS 0) | - | Firmware-Version (BMS 0) |
| BS1 | Firmware-Version (BMS 1) | - | Firmware-Version (BMS 1) |
| BS2 | Firmware-Version (BMS 2) | - | Firmware-Version (BMS 2) |
| BS3 | Firmware-Version (BMS 3) | - | Firmware-Version (BMS 3) |
| BS4 | Firmware-Version (BMS 4) | - | Firmware-Version (BMS 4) |
| BS5 | Firmware-Version (BMS 5) | - | Firmware-Version (BMS 5) |
| AS | Firmware-Version (AC-Einheit) | - | Firmware-Version (AC-Einheit) |
| DS | Firmware-Version (DC-Einheit) | - | Firmware-Version (DC-Einheit) |
| SN | SN des Systemhosts | - | Systemhost-Seriennummer |
| MS | Zhlerstatus | - | Zhlerstatus |

### Number

| Entitäts-ID | Name | Einheit | Bereich | Schritt | Beschreibung |
|------------|------|---------|--------|--------|-------------|
| GS | Sollwert Leistung Netzanschluss | W | -2400 bis 2400 | 10 | Sollwert Leistung Netzanschluss |
| IS | Sollwert max. Wechselrichterleistung | W | 1 bis 2400 | 10 | Sollwert max. Wechselrichterleistung |
| SI | System Entladegrenze | % | 1 bis 30 | 1 | System minimale Entladung SOC |
| SA | System Ladegrenze | % | 70 bis 100 | 1 | System maximale Ladung SOC |
| SO | Systemlastanschluss-Entladegrenze | % | 1 bis 30 | 1 | Systemlastanschluss-Entladegrenze SOC |
| PT | Einstellung der automatischen Abschaltzeit | min | 30 bis 1440 | 1 | System automatische Abschaltzeit |
| MG | Maximale netzgekoppelte Ausgangsleistung | W | 1 bis 2400 | 1 | Maximale netzgekoppelte Ausgangsleistung |

### Button

| Entitäts-ID | Name | Beschreibung |
|------------|------|-------------|
| RT | Systemneustart | System neu starten |

### Switch

| Entitäts-ID | Name | Beschreibung |
|------------|------|-------------|
| LM | Lokaler Modus | Lokaler Modus-Schalter |
| MM | Lokaler Nulleinspeisemodus | Lokaler Nulleinspeisemodus-Schalter |
| PM | Parallelbetrieb | Parallelbetriebs-Schalter |
| LFB | Schalter für Lastpriorität | Schalter für Lastpriorität |
| LPS | Schalter für den Inselausgang | Schalter für den Inselausgang |

### Text

| Entitäts-ID | Name | Beschreibung |
|------------|------|-------------|
| MD | Lokales Zhlerdatenformat | Lokales Zhlerdatenformat |
| TZ | Systemzeitzone | Systemzeitzone |

## Fehlerbehebung

### Gerät nicht gefunden

- Stellen Sie sicher, dass der Wechselrichter eingeschaltet und mit dem Netzwerk verbunden ist
- Stellen Sie sicher, dass Home Assistant und der Wechselrichter im selben Netzwerksegment sind
- Versuchen Sie, die IP-Adresse des Wechselrichters manuell einzugeben

### Datenaktualisierungsprobleme

- Überprüfen Sie, ob die Netzwerkverbindung stabil ist
- Überprüfen Sie, ob der Wechselrichter normal arbeitet
- Versuchen Sie, den Wechselrichter und Home Assistant neu zu starten

## Beitrag

Beiträge sind willkommen! Bitte senden Sie Issues oder Pull Requests auf [GitHub](https://github.com/yanqr213/500-HAplug).

## Lizenz

Dieses Projekt ist unter der MIT-Lizenz lizenziert - Details finden Sie in der [LICENSE](LICENSE)-Datei.

[releases-shield]: https://img.shields.io/github/release/yanqr213/500-HAplug.svg
[releases]: https://github.com/yanqr213/500-HAplug/releases
[commits-shield]: https://img.shields.io/github/commit-activity/y/yanqr213/500-HAplug.svg
[commits]: https://github.com/yanqr213/500-HAplug/commits/main
[license-shield]: https://img.shields.io/github/license/yanqr213/500-HAplug.svg