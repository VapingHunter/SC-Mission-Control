# SC Mission Control

**Dein persönlicher Finanz- und Missionstracker für Star Citizen.**

Made by VapingHunter | Version 1.0.1 | Windows 64 Bit | Kostenlos

<p align="center">
  <a href="https://github.com/VapingHunter/SC-Mission-Control/releases/latest">
    <img alt="AKTUELLE VERSION HERUNTERLADEN" src="https://img.shields.io/badge/%E2%86%93%20AKTUELLE%20VERSION-HERUNTERLADEN-2ea44f?style=for-the-badge&logo=github&logoColor=white">
  </a>
</p>

**[Aktuelle Version herunterladen](https://github.com/VapingHunter/SC-Mission-Control/releases/latest)** – Windows 64 Bit

## Funktionen
- Automatische Auswertung der Game.log während einer Spielsitzung.
- Missionserkennung, Belohnungs-Popup, Missionsgebühren und Gruppenanteile.
- Erfassung protokollierter Itemkäufe, Verkäufe sowie Warenhandel.
- Manuelle Kosten für Reparatur, Munition, Quantum- und Hydrogen-Treibstoff sowie Versicherung.
- Dauerhafte lokale Finanzhistorie über mehrere Sitzungen hinweg.
- Suche, Kategorie- und Zeitfilter, sortierbare Tabellen und CSV-Export.
- Tages-, Wochen-, Monats- und Stundenstatistiken.
- Gemeinsame Missionsbelohnungsdatenbank über Supabase.

## Schnellstart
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
Version 1.0.0 – erster offizieller stabiler Release. Die vorherige Entwicklungsfassung 6.3.0 bleibt als historischer Stand erhalten.

## Autor
VapingHunter

[Versionshinweise](CHANGELOG.md)
