## Status
Vorgeschlagen

## Kontext

Da sich für eine Microservice Architektur entschieden wurde, ist eine Kommunikationsstruktur zwischen den einzelnen Services nötig.

## Entscheidungstreiber

* Standardisierung
* Skalierbarkeit
* Datenagnostik
* Kommunikation
* Interoperabilität

## Erwägte Optionen

* (Req./Resp.) REST
* (Zentral/Event) EDA

## Entscheidungsergebnis

Ausstehend

### Positive Auswirkungen

* Ausstehend

### Negative Auswirkungen

* Ausstehend

## Vorteile und Nachteile der Optionen

### (Req./Resp.) REST

* Gut, weil etabliert
* Gut, weil datenagnostisch
* Gut, weil einfach wartbar
* Gut, weil REST klassische HTTP-Kommunikation nutzt und sich gut im Web einfügt.
* Gut, weil klare Aufteilung zwischen Server und Client
* Schlecht, weil Skalierung schwieriger
* Schlecht, weil Performanceprobleme durch unlimitierte Datengröße
* Schlecht, weil REST einen Mehraufwand an Kommunikation bei Microservice-internem Austausch bedeuten.

### (Zentral/Event) EDA

* Gut, weil zentralisiert
* Gut, weil hochskalierbar
* Gut, weil eine Auswahl von etablierten Lösungen bereits zur Verfügung steht (AMQB, Kafka, ...).
* Gut, weil es die modulare Entwicklung fördert.
* Schlecht, weil externe Dienste gewählte Protokolle/Technologien nicht zwingend unterstützen.
* Schlecht, weil eine stärkere Abhängigkeit von Anbietenden der Technologien besteht.

## Links

* [Fielding, Roy Thomas. Architectural Styles and the Design of Network-based Software Architectures. Doctoral dissertation, University of California, Irvine, 2000.](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)