# SC Mission Control

**Dein persönlicher Finanz- und Missionstracker für Star Citizen.**

Made by VapingHunter | Version 1.1.0 | Windows 64 Bit | Kostenlos

<p align="center">
  <a href="https://github.com/VapingHunter/SC-Mission-Control/releases/latest">
    <img alt="AKTUELLE VERSION HERUNTERLADEN" src="https://img.shields.io/badge/%E2%86%93%20AKTUELLE%20VERSION-HERUNTERLADEN-2ea44f?style=for-the-badge&logo=github&logoColor=white">
  </a>
</p>

**[Aktuelle Version herunterladen](https://github.com/VapingHunter/SC-Mission-Control/releases/latest)** – Windows 64 Bit

## Neu in v1.1.0
- Live-Telemetrie für Spieler, Schiff und Flugwerte mit anpassbarer Ansicht.
- Optionale Spielerkennung mit automatischer Verbindung und Finanzaufzeichnung.
- Gemessene Kontostandsänderungen mit Zuordnung bei eindeutigen Vorgängen.
- Die bisherige Game.log-Auswertung bleibt ohne Telemetrie verfügbar.

## Telemetrie und Automatik einrichten (optional)

1. **Star Citizen** öffnen. Unter **Optionen → Comms, FOIP, VR & Head Tracking** den Zugriff auf lokale Dienste auf **Nur lokal** und **Spiel-Telemetrie** auf **Ja** stellen. Telemetrie-Aktionen können ausgeschaltet bleiben.
2. In **Live Telemetry → Verbindung / SDK** die SDK-Bedingungen lesen und akzeptieren. Falls noch nicht importiert, das [passende RSI-SDK](https://developers.robertsspaceindustries.com/sc/sdk/5.0.0/download/) herunterladen und über **SDK ZIP / Ordner importieren** auswählen.
3. Die **Passphrase für Spiel-Telemetrie** aus den Spieloptionen einfügen und **Spiel erkennen, Telemetrie verbinden und Finanzen starten** aktivieren. Windows speichert die Passphrase lokal verschlüsselt.

**Danach** Mission Control auf demselben PC geöffnet lassen. Sobald Spielername und Kontostand vorliegen, startet der Finanztracker automatisch. Beim Spielende stoppt die automatische Sitzung. Ein manueller Stopp gilt bis zum nächsten Spielstart.

Ohne Automatik auf **Verbinden** klicken und nach „LIVE verbunden“ im Finanzreiter **START** drücken.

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
Persönliche Finanzdaten werden lokal in SQLite gespeichert. Gemeinsame Missionswerte werden mit Supabase synchronisiert. Das Tool verwendet einen lokalen Cloud-Cache und kann bei einem Verbindungsausfall weiterarbeiten. Die Synchronisation erfolgt beim Programmstart, während aktiver Sitzungen regelmäßig alle fünf Minuten und ansonsten alle 15 Minuten. Bei geschlossenem Tool erfolgen keine Abfragen.

## Hinweise
Nicht alle Spieltransaktionen sind in der Game.log enthalten. Nicht eindeutig belegbare Zahlungen müssen gegebenenfalls manuell erfasst werden. Geschätzte Missionsbelohnungen sind von bestätigten Buchungen zu unterscheiden. Alte, unvollständige Archivdaten können nicht vollständig rekonstruiert werden.

Die EXE ist nicht digital signiert; Windows SmartScreen kann eine Warnung anzeigen. Das Tool ist ein unabhängiges Fanprojekt und kein offizielles Produkt von Cloud Imperium Games.

## Aktuelle Version
Version 1.0.1 ergänzt bestätigte Missionsbeträge, Spielerüberweisungen und den automatischen Fehlbetrag beim Kontostandabgleich.

## Autor
VapingHunter

[Versionshinweise](CHANGELOG.md)
