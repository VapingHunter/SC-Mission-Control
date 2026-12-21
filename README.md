# SC Mission Control

**Dein persönlicher Finanz- und Missionstracker für Star Citizen.**

Made by VapingHunter | Version 1.2.2 | Windows 64 Bit | Kostenlos

<p align="center">
  <a href="https://github.com/VapingHunter/SC-Mission-Control/releases/latest">
    <img alt="AKTUELLE VERSION HERUNTERLADEN" src="https://img.shields.io/badge/%E2%86%93%20AKTUELLE%20VERSION-HERUNTERLADEN-2ea44f?style=for-the-badge&logo=github&logoColor=white">
  </a>
</p>

**[Aktuelle Version herunterladen](https://github.com/VapingHunter/SC-Mission-Control/releases/latest)** – Windows 64 Bit

## Neu in v1.2.2

Bei aktiviertem **Anti-AFK** wählt Mission Control vor jeder Aktion eine zufällige Wartezeit von **1 bis 13 Minuten**. Das gilt auch für die erste Aktion. Die gewählte Reihenfolge bleibt erhalten.

## Tablet und Telemetrie
- **Tablet-Cockpit** mit Live-Telemetrie, Spielsteuerung und kompakter Finanzübersicht.
- **Auto-Ansicht** wechselt zwischen Fußweg/EVA und Pilotensitz. Beide Ansichten lassen sich getrennt anpassen.
- **Steuertasten** auswählen, skalieren und mit dem Finger verschieben.
- **Geräte** per Einmalcode koppeln und Rechte einzeln vergeben. Die Geräteliste bleibt lokal gespeichert.
- **Optionales Anti-AFK** mit bis zu zehn wählbaren Telemetrie-Aktionen. Je nach Spielmodus können Aktionen abgelehnt werden. Ein Schutz vor Verbindungsabbrüchen ist nicht garantiert.

## Telemetrie einrichten
1. In Star Citizen unter **Optionen → Comms, FOIP, VR & Head Tracking** den Zugriff auf lokale Dienste auf **Nur lokal** und **Spiel-Telemetrie** auf **Ja** stellen. Für Steuerung oder Anti-AFK auch **Spiel-Telemetrie-Aktionen** aktivieren. Debug-Infos sind optional.
2. In Mission Control **Live Telemetry → Verbindung / SDK** öffnen. Das zur Spielversion passende [RSI-SDK](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/download/) herunterladen, Bedingungen lesen und akzeptieren und die SDK-ZIP importieren.
3. Die Telemetrie-Passphrase aus dem Spiel am PC einfügen. **Verbinden** wählen oder **Spiel erkennen, Telemetrie verbinden und Finanzen starten** aktivieren. Bei manueller Verbindung im Finanzreiter **START** drücken. Die Game.log-Auswertung funktioniert weiterhin ohne Telemetrie.

## Tablet verbinden
1. PC und Tablet im selben vertrauenswürdigen Heimnetz verwenden. **HTTP ist unverschlüsselt.** Keine Portweiterleitung einrichten.
2. Am PC **TABLET** öffnen, Heimnetzadresse, Gerätenamen und Rechte wählen. Steuerung und Finanzen müssen einzeln freigegeben werden. **Code erstellen** anklicken.
3. Adresse am Tablet im Browser eingeben oder QR-Code scannen. Den sechsstelligen Code innerhalb von fünf Minuten eingeben. Die Seite als Lesezeichen speichern.

Bei einem Update die bisherige EXE schließen und die neue starten. Bestehende AppData-Daten bleiben erhalten.

## Funktionen
- Automatische Auswertung der Game.log während einer Spielsitzung.
- Missionserkennung, Belohnungs-Popup, Missionsgebühren und Gruppenanteile.
- Erfassung protokollierter Itemkäufe, Verkäufe sowie Warenhandel.
- Manuelle Kosten für Reparatur, Munition, Quantum- und Hydrogen-Treibstoff sowie Versicherung.
- Dauerhafte lokale Finanzhistorie über mehrere Sitzungen hinweg.
- Suche, Kategorie- und Zeitfilter, sortierbare Tabellen und CSV-Export.
- Tages-, Wochen-, Monats- und Stundenstatistiken.
- Gemeinsame Missionsbelohnungsdatenbank über Supabase.

## Schnellstart ohne Telemetrie
1. Die aktuelle Windows-EXE herunterladen und starten.
2. Bei Bedarf den Pfad zur Game.log auswählen (standardmäßig im LIVE-Installationsordner).
3. Den aktuellen aUEC-Kontostand und die Gruppengröße eingeben.
4. Auf START klicken und Star Citizen spielen.
5. Bestätigte Missionsbeträge werden automatisch übernommen. Bei offenen Beträgen kannst du das Popup verwenden. Negative Beträge stehen für Gebühren.
6. Über Versorgung die Reparatur-, Munitions- und Treibstoffkosten nacheinander eingeben. Enter bestätigt oder überspringt ein leeres Feld.

Python und eine eigene Supabase-Einrichtung sind nicht erforderlich. Beim Kontoabgleich werden negative Abweichungen zur Schätzung als sonstige Ausgabe erfasst.

## Datenschutz und Cloud
Persönliche Finanzdaten werden lokal in SQLite gespeichert. Freigegebene Tablets erhalten die Finanzübersicht der aktuellen Sitzung. Gemeinsame Missionswerte werden mit Supabase synchronisiert. Das Tool verwendet einen lokalen Cloud-Cache und kann bei einem Verbindungsausfall weiterarbeiten. Die Synchronisation erfolgt beim Programmstart, während aktiver Sitzungen regelmäßig alle fünf Minuten und ansonsten alle 15 Minuten. Bei geschlossenem Tool erfolgen keine Abfragen.

## Hinweise
Nicht alle Spieltransaktionen sind in der Game.log enthalten. Nicht eindeutig belegbare Zahlungen müssen gegebenenfalls manuell erfasst werden. Geschätzte Missionsbelohnungen sind von bestätigten Buchungen zu unterscheiden. Alte, unvollständige Archivdaten können nicht vollständig rekonstruiert werden.

Die EXE ist nicht digital signiert. Windows SmartScreen kann eine Warnung anzeigen. Das Tool ist ein unabhängiges Fanprojekt und kein offizielles Produkt von Cloud Imperium Games.

## Autor
VapingHunter

[Versionshinweise](CHANGELOG.md)
