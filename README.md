# SC Mission Control

**Windows 64 Bit · v1.2.2 · Kostenlos · Made by VapingHunter**

Wie viel bleibt nach einer Mission übrig? SC Mission Control zeigt dir Einnahmen, Ausgaben und deinen Verdienst pro Stunde. Auf einem Tablet kannst du während des Flugs Schiffswerte ablesen und häufig genutzte Funktionen bedienen.

## [SC Mission Control v1.2.2 für Windows herunterladen](https://github.com/VapingHunter/SC-Mission-Control/releases/download/v1.2.2/SC-Mission-Control-v1.2.2.exe)

[Release und Dateiinformationen](https://github.com/VapingHunter/SC-Mission-Control/releases/tag/v1.2.2)

Schließe bei einem Update die bisherige Version und starte die neue EXE. Deine Daten und Einstellungen bleiben im bisherigen AppData-Ordner. Eine Python-Installation ist nicht erforderlich. Die EXE ist nicht digital signiert.

## Was du im Blick behältst

| Bereich | Funktionen |
| --- | --- |
| Missionen | Verlauf, Belohnungen, Gebühren und Gruppenanteile |
| Finanzen | Kontobewegungen, Handel, laufende Kosten, Stundenübersicht und CSV-Export |
| Live-Telemetrie | Vitalwerte, Schilde, Treibstoff und Flugdaten |
| Tablet | Anpassbare Anzeigen, verschiebbare Steuertasten und kompakte Finanzübersicht |

## Schnellstart

Für den Finanztracker reicht die **Game.log**. Prüfe den Dateipfad, gib deinen Kontostand und die Gruppengröße ein und drücke **START**. Da das Spiel nicht jede Buchung protokolliert, lohnt sich ein regelmäßiger Kontostandsabgleich.

### Live-Telemetrie einrichten

1. Öffne in Star Citizen **Optionen → Comms, FOIP, VR & Head Tracking**. Stelle **Zugriff auf lokale Dienste** auf **Nur lokal** und **Spiel-Telemetrie** auf **Ja**. Zum reinen Ablesen können **Spiel-Telemetrie-Aktionen** ausgeschaltet bleiben.
2. Lade das [zur Spielversion passende RSI-SDK](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/download/) herunter. Öffne **Live Telemetry → Verbindung / SDK**, lies und akzeptiere die Bedingungen und importiere die ZIP-Datei.
3. Füge die Telemetrie-Passphrase aus dem Spiel am PC ein. Wähle **Verbinden** oder aktiviere die automatische Spielerkennung, damit der Finanztracker startet, sobald die Kontodaten vorliegen.

### Tablet verbinden

1. Verbinde PC und Tablet mit demselben vertrauenswürdigen Heimnetz. **Die Verbindung nutzt unverschlüsseltes HTTP.** Richte keine Portweiterleitung ein.
2. Öffne am PC **TABLET**, wähle die Heimnetzadresse, gib einen Gerätenamen ein und vergib die gewünschten Rechte. Für die Steuerung müssen auch im Spiel die Telemetrie-Aktionen aktiviert sein.
3. Wähle **Code erstellen**. Tippe die angezeigte Adresse im Tablet-Browser ein oder scanne den QR-Code. Gib den sechsstelligen Einmalcode innerhalb von fünf Minuten ein.
4. Speichere die Seite als Lesezeichen. Unter **Auto** kannst du die Ansichten für den Pilotensitz und für unterwegs zu Fuß getrennt anpassen.

## Daten und Hinweise

Dein Finanzverlauf bleibt lokal. Die aktuelle Finanzübersicht wird nur für Geräte mit entsprechender Freigabe bereitgestellt. Allgemeine Missionswerte werden über Supabase ausgetauscht.

SC Mission Control ist ein unabhängiges Fanprojekt. Beachte die [RSI-Vorgaben für die Telemetrie-API](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/telemetry/).
