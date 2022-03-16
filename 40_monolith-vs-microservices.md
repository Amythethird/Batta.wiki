# 40 Monolith vs. Microservices

* Status: Angenommen
* Entscheidende: Jan Koll, Aljosha Cedric Merz, Melvin Weiershäuser, Daniel Heuser, Denise-Adriana Büning

## Kontext und Problemstellung

Die Anwendung soll flexibel für zukünftige Anforderungen anpassbar sein.
Es wird zuerst die Funktionalität des Systems als B2C Anwendung umgesetzt und später folgt die Implementierung von B2B Funktionen.
Was ist die beste Grundarchitektur für eine solche Anwendung?

## Entscheidungstreiber

* Erweiterbarkeit
* Skalierbarkeit

## Erwägte Optionen

* Monolith
* Microservices

## Entscheidungsergebnis

Gewählte Option: "Microservices", denn diese sind am leichtesten komponentenweise erweiterbar und dadurch lassen sich unabhängige Funktionen implementieren, um gegebenenfalls für die B2B Funktionen andere Frontend-/ Backend-Bibliotheken zu nutzen.

### Positive Auswirkungen

* Ermöglicht leichter spätere Erweiterung mit neuen Komponenten
* Es lassen sich unterschiedliche Fremdsysteme mit anderem Tech-Stack integrieren

### Negative Auswirkungen

* Entscheidung über die Kommunikationsart zwischen Diensten ist notwendig

## Vorteile und Nachteile der Optionen

### Monolith

Monolithische Grundarchitektur, bei der alles in einer Applikation liegt.

* Gut, weil es ein in sich geschlossenes System ist.
* Gut, weil nur ein Applikationspaket deployed werden muss.
* Gut, weil kein zusätzlicher Kommunikationsaufwand zwischen den Anwendungen entsteht.
* Gut, weil einfach zu überwachen.
* Gut, weil einfache Integrationstest möglich sind.
* Schlecht, weil nicht einfach erweiterbar.
* Schlecht, weil nur gesamtheitlich skalierbar.
* Schlecht, weil Anpassung an neue Anforderungen ist schwierig.
* Schlecht, weil Änderungen am System das Herunterfahren des Systems erfordern.
* Schlecht, weil nicht schnell Änderungen von jedem am System durchgeführt werden können.
* Schlecht, weil Deploymentzeiten schwierig einzuschätzen sind.
* Schlecht, weil Performanceprobleme mit erheblichen Aufwand ermittelt werden müssen.

### Microservices

Komponentenorientierte Struktur mit API Verwalter.

* Gut, weil die Anwendung skalierbarer wird.
* Gut, weil die Anwendung wartbarer wird.
* Gut, weil die Anwendung ausfallsicherer wird.
* Gut, weil die Anwendung einfacher erweiterbar wird.
* Gut, weil einzelne Komponenten einfach zu testen sind.
* Gut, weil das gesamte Team kennt den gesamten Service.
* Gut, weil unterschiedliche Technologien miteinander agieren/kommunizieren können.
* Schlecht, weil zusätzlicher Entwicklungsaufwand nötig ist.
* Schlecht, weil die Services miteinander kommunizieren können.
* Schlecht, weil die Anwendung schwierig zu überwachen ist.
* Schlecht, weil komplette Anwendungstests schwierig sind.
* Schlecht, weil Versionierung besondere Aufmerksamkeit erfordert aufgrund der Schnittstellen.
* Schlecht, weil alle Dienste müssen überwacht werden und immer "aktiv" sein.