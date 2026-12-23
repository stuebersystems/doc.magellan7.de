# Was ist neu?

Dieses Kapitel gibt ihnen einen Überblick über aktuelle veröffentlichte und noch unveröffentlichte Änderungen in Magellan. Änderungen im Modul MyMagellan Center werden hier veröffentlicht, Änderungen im Modul MyMagellan veröffentlichen wir im MyMagellan Handbuch unter [https://doc.mymagellan.stueber.de/changelog/](https://doc.mymagellan.stueber.de/changelog/).

Den Änderungsverlauf aus den vergangenen Jahren finden Sie hier: [2025](https://doc.magellan.stueber.de/changelog/changelog2025/), [2024](https://doc.magellan.stueber.de/changelog/changelog2024/), [2023](https://doc.magellan.stueber.de/changelog/changelog2023/), [2022](https://doc.magellan.stueber.de/changelog/changelog2022/), [2021](https://doc.magellan.stueber.de/changelog/changelog2021/), [2020](https://doc.magellan.stueber.de/changelog/changelog2020/), [2019](https://doc.magellan.stueber.de/changelog/changelog2019/)

## Wichtige Hinweise

!!! danger "Support für Magellan 11 beendet"

    Bitte beachten Sie, dass die Unterstützung für Magellan 11 am 31.12.2025 ausgelaufen ist, bitte setzen Sie stattdessen Magellan 12 ein!

## LEGENDE

Abkürzung | Bedeutung
----------|----------
FIX       | Korrektur bestehender Funktionalität
NEW       | Neue Funktionalität
CHANGE    | Änderung des Ablaufs, Verarbeitung oder Bedienung

## Version 12


### Version 12.0.18 1203 (noch nicht veröffentlicht)

#### Magellan Schulverwaltung

* CHANGE: `Extras > Schlüsselverzeichnisse > Bewertungsprofile` Beim Bewertungesintrag ist das Feld `Bezeichnung` auf 300 Zeichen erweitert worden.

#### Schnittstellen

* CHANGE: `SAC` Anpassung der Statistikschnittstelle für SAXSVS

#### Skripte

* CHANGE: `Schüler einschulen.dws` Ergänzung bei der Zusammenführung von Bewerbern zu bestehenden Schülern, die ehemalige Schüler der Schule sind.

### Version 12.0.17 1202 (14. Dezember 2026)

#### Magellan Schulverwaltung

* NEW: `Ansicht Schüler > Zeugnisse > Enbrea Leistungen` Enbrea Leistungen können jetzt auch gelöscht werden.

#### Schnittstellen

* CHANGE: `SAC` Anpassung der Statistikschnittstelle für SAXSVS

#### Skripte

* NEW: `SAC-BGY-2025.dws` Neues Oberstufenskript gemäß  Schulordnung Berufliche Gymnasien vom 31. Juli 2024 i.d.F. vom 9. April 2025


### Version 12.0.16 1201 (02. Dezember 2026)

#### Schnittstellen

* CHANGE: `SAC` Anpassung der Statistikschnittstelle für SAXSVS

### Version 12.0.15 1201 (24. August 2026)

#### Schnittstellen

* NEW: `NIE` Freigabe der Statistikschnittstelle für 2026 [Anleitung](https://doc.ls.stueber.de/niedersachsen/einstieg/)

### Version 12.0.14 1201 (13. August 2026)

#### Magellan Schulverwaltung

* FIX: Statistik Sachsen: Korrektur der Lizenzabfrage

### Version 12.0.12 1201 (15. Juli 2026)

#### Magellan Schulverwaltung

* FIX: Fehler beim Import aus Untis und dem Import aus einer Schuldatentransferdatei behoben.

#### Schnittstellen

* NEW: `NRW` Freigabe der Statistikschnittstelle für 2026 [Anleitung](https://doc.ls.stueber.de/nordrhein-westfalen/einstieg/)
* NEW: `SAC` Freigabe der Statistikschnittstelle für 2026 [Anleitung](https://doc.ls.stueber.de/sachsen/einstieg/)


### Version 12.0.11 1201 (23. Juni 2026)

#### Magellan Schulverwaltung

* NEW: Dateien in den Dokumentefenstern können nach den Spalten sortiert werden.
* FIX: Statistik Berlin: Korrektur der Lizenzabfrage
* FIX: Skripte `DE-DIAP-2018.dws` + `DE-DIAP-2024.dws`: Korrektur der Berechnung der Fachhochschulreife
* FIX: Skript `NRW-APO-BK-2018.dws`: Korrektur der Berechnung der optimalen Punktzahl
* FIX: Skript `Zuweisen von Endnoten.dws`: Korrektur der Zuweisung

#### Berichte

* CHANGE: DAS-GY-AZ mit FHR (Anlage 9b).rpt


### Version 12.0.10 1201 (25. März 2026)

#### Magellan Administrator

* FIX: Benutzerverwaltung: Probleme beim gleichzeitigen Einsammeln von MyMagellan-Dateien von mehreren Benutzern behoben  

### Version 12.0.9 1201 (25. Februar 2026)

#### Magellan Administrator

* FIX: Benutzerverwaltung: Probleme bei der Nutzung unterschiedlicher Mandanten behoben.

### Version 12.0.8 1201 (19. Januar 2026)

#### Magellan Schulverwaltung

* FIX: Neuer Bewerbungsstatus `Registrierung`

#### Skripte

* NEW: `DE-DIAP-2024.dws` Neues Oberstufenskript für Auslandsschulen gemäß Beschluss der Kultusministerkonferenz vom 11.06.2015 i. d. F. vom 08.02.2024

#### Berichte

* FIX: Aktualisiertes Abgangszeugnis für Gemeinschaftsschulen SAR-GEMS-AZ (Klasse 5-10)(ab 2026).rpt
* FIX: Aktualisiertes Halbjahreszeugnis für Gemeinschaftsschulen SAR-GEMS-HJZ-JZ (Klasse 5-10)(ab 2026).rpt
* FIX: MVP-GY (Studienbuch - Qualifikation).rpt
* FIX: MVP-GY (Studienbuch - Deckblatt).rpt

### Version 12.0.7 1201 (09. Januar 2026)

#### Magellan Schulverwaltung

* NEW: Neuer Bewerbungsstatus `Registrierung`
* NEW: Ansicht "Schüler" - Auf der Registerkarte `Auswahl` werden zusätzlich die Felder `Reisepassnummer` und `Visumnummer` angezeigt. Sie sind standardmäßig ausgeblendet.

#### Berichte

* CHANGE: Schülerliste (Klasse, Geburtsdaten, Adresse, Telefon, sortiert nach Klasse).rpt
* NEW: Klassenliste mit Förderbedarf.rpt
* NEW: Klassenliste mit medizinischen Daten.rpt
* NEW: Aktualisiertes Abgangszeugnis für Gemeinschaftsschulen SAR-GEMS-AZ (Klasse 5-10)(ab 2026).rpt
* NEW: Aktualisiertes Halbjahreszeugnis für Gemeinschaftsschulen SAR-GEMS-HJZ-JZ (Klasse 5-10)(ab 2026).rpt





