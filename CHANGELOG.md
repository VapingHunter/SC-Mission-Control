## v1.2.2

- Bei aktiviertem **Anti-AFK** wählt Mission Control vor jeder Aktion eine zufällige Wartezeit von **1 bis 13 Minuten**. Das gilt auch für die erste Aktion. Die gewählte Reihenfolge bleibt erhalten.

## v1.2.1
- **Tablet-Cockpit** mit Live-Telemetrie, Spielsteuerung und kompakter Finanzübersicht.
- **Auto-Ansicht** wechselt zwischen Fußweg/EVA und Pilotensitz. Beide Ansichten lassen sich getrennt anpassen.
- **Steuertasten** auswählen, skalieren und mit dem Finger verschieben.
- **Geräte** per Einmalcode koppeln und Rechte einzeln vergeben. Die Geräteliste bleibt lokal gespeichert.
- **Optionales Anti-AFK** mit bis zu zehn wählbaren Telemetrie-Aktionen im Minutenwechsel. Je nach Spielmodus können Aktionen abgelehnt werden. Ein Schutz vor Verbindungsabbrüchen ist nicht garantiert.

## v1.1.0

- Live-Telemetrie für Spieler, Schiff und Flugwerte mit anpassbarer Ansicht.
- Optionale Spielerkennung mit automatischer Verbindung und Finanzaufzeichnung.
- Gemessene Kontostandsänderungen mit Zuordnung bei eindeutigen Vorgängen.
- Die bisherige Game.log-Auswertung bleibt ohne Telemetrie verfügbar.

[Einrichtung der Automatik](README.md#telemetrie-und-automatik-einrichten-optional)

## v1.0.1

- **Missionsbeträge:** Belohnungen und Gebühren werden automatisch übernommen, sobald mindestens drei unterschiedliche Nutzer-IDs denselben Betrag im selben Spielbuild bestätigt haben und keine abweichende Beobachtung vorliegt. Nach einem Spielupdate beginnt die Bestätigung für den neuen Build von vorn.
- **Belohnungs-Pop-up:** Ein einzelner unbestätigter Betrag erscheint als Vorschlag. Bei bereits bestätigten Beträgen entfällt das Pop-up. Die Abfragen lassen sich abschalten. Automatisch übernommene Beträge zählen nicht als Nutzerbestätigung.
- **Spielerüberweisungen:** Gesendete und empfangene aUEC werden mit Empfänger bzw. Absender als Ausgaben oder Einnahmen erfasst. Wiederholte Anzeigemeldungen zählen nur einmal. Ältere Logs werden nicht automatisch nachgebucht.
- **Kontostandabgleich:** Liegt der eingegebene Kontostand unter der Schätzung, wird der Fehlbetrag als „Sonstiges | Kontostandabgleich“ erfasst.
- **Manuelle Ausgaben:** Die allgemeine Kategorie „Treibstoff“ entfällt in der Auswahlliste. Quantum- und Hydrogen-Treibstoff bleiben getrennt auswählbar. Historische Buchungen bleiben erhalten.
- **Lokale Daten:** Die Version nutzt den bisherigen AppData-Datenordner und sichert eine vorhandene SQLite-Datenbank vor nötigen Schemaergänzungen.

Windows 64 Bit. Die EXE ist nicht digital signiert.

---

SC MISSION CONTROL
PATCH NOTES – VERSION 1.0.0 (ERSTER OFFIZIELLER RELEASE)
09. Dezember 2026
Made by VapingHunter
============================================================

NEU – DAUERHAFTE FINANZHISTORIE
- Missionen, Geldbewegungen, Items, Warenhandel, Einnahmen,
  Ausgaben und Stundenstatistiken bleiben nach Neustarts erhalten.
- Neue Spielsitzungen ergänzen die bisherige Historie.
- Vorhandene, nachvollziehbare Buchungen aus älteren Versionen
  werden automatisch aus dem lokalen SQLite-Archiv übernommen.
- Historische Einträge stehen zunächst schreibgeschützt zur Ansicht bereit.
- Verbesserte Erkennung fortgeführter Missionen über Sitzungsgrenzen.

NEU – FILTER UND SUCHE
- Zeitfilter: aktuelle Sitzung, heute, gestern, letzte 7 Tage,
  letzte 30 Tage, dieser Monat, eigener Zeitraum und Gesamt.
- Kategorien: Missionen, Items, Warenhandel, Reparatur, Munition,
  Treibstoff, Versicherung und sonstige Ausgaben.
- Freitextsuche nach Gegenständen, Missionen und anderen Einträgen.
- Sortierung über anklickbare Tabellenüberschriften.
- Anzeige der gefilterten Einnahmen, Ausgaben und des Nettosaldos.
- Datumsanzeige inklusive Jahreszahl.
- Filter lassen sich jederzeit zurücksetzen.

NEU – PERSÖNLICHE STATISTIK
- Tages-, Wochen-, Monats- und Gesamtübersicht.
- Einnahmen, Ausgaben und Nettosaldo.
- Erfasste Sitzungszeit und durchschnittlicher Nettoverdienst pro Stunde,
  sofern ausreichend historische Zeitdaten vorhanden sind.
- Versorgungskosten nach Kategorie.
- Übersicht geschätzter Missionserträge.
- Handelssaldo je Ware (kein garantierter realisierter Handelsgewinn).

CLOUD UND OFFLINE-MODUS
- Automatische API-Abfrage beim Programmstart.
- Regelmäßige Synchronisation alle 5 Minuten während einer Spielsitzung
  und alle 15 Minuten bei geöffnetem Tool ohne aktive Spielsitzung.
- Lokal zwischengespeicherte Missionsdaten stehen auch offline bereit.
- Wartende Missionswerte werden bei erneuter Verbindung synchronisiert.
- Persönliche Finanzhistorie bleibt ausschließlich lokal gespeichert.
- Regelmäßige Abfragen reduzieren das Risiko einer automatischen
  Supabase-Pausierung; bei geschlossenem Tool erfolgen keine Abfragen.
  Eine dauerhafte Verfügbarkeit ist im kostenlosen Tarif nicht garantiert.

WEITERHIN ENTHALTEN
- Schnelleingabe: Reparatur, Munition, Quantum- und Hydrogen-Treibstoff.
- Enter speichert und wechselt zur nächsten Kategorie; leere Eingaben
  werden übersprungen.
- Missionserkennung, Belohnungs-Popup und manuelle Missionsgebühren.
- Gemeinsame Missionsdatenbank und lokaler Spieldatenkatalog.
- Itemkäufe, Warenhandel, manuelle Ausgaben und CSV-Export.
- Kompakte, zentrierte Oberfläche mit abgerundeten Bedienelementen.

UPDATE UND KOMPATIBILITÄT
- Eigenständige Windows-64-Bit-EXE; keine Python-Installation erforderlich.
- Bestehende EXE kann ersetzt werden; vorhandene lokale Daten bleiben erhalten.
- Ältere, unvollständig aufgezeichnete Vorgänge lassen sich nicht vollständig
  rekonstruieren. Fehlende Beträge werden nicht erfunden.
- Neustart, Archivimport, Filter, Versorgungseingabe, Offline-Cache und
  EXE-Selbsttest wurden mit Testdaten erfolgreich geprüft.
- Die EXE ist nicht digital signiert; Windows SmartScreen kann warnen.

============================================================
SC Mission Control – kostenloses Community-Tool
Made by VapingHunter
