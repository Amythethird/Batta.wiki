# Microservice interne Kommunikation

* Status: angenommen

## Kontext und Problemstellung

Da sich für eine Microservice Architektur entschieden wurde, ist eine Kommunikationsstruktur zwischen den einzelnen Services nötig.

## Entscheidungstreiber <!-- optional -->

* Standardisierung
* Skalierbarkeit
* Datenagnostik

## Erwägte Optionen

* (Zentral/Event) EDA
* (Req./Resp.) REST

## Entscheidungsergebnis

Gewählte Option:

### Positive Auswirkungen <!-- optional -->

* Alle Daten sind zentral verfügbar

## Vorteile und Nachteile der Optionen

### (Zentral/Event) EDA

* Gut, weil zentralisiert
* Gut, weil hochskalierbar
* Gut, weil etabliert

### (Req./Resp.) REST

* Gut, weil etabliert
* Gut, weil datenagnostisch
* Gut, weil einfach wartbar
* Gut, weil klare Aufteilung zwischen Server und Client
* Schlecht, weil Skalierung schwieriger
* Schlecht, weil Performanceprobleme durch unlimitierte Datengröße
