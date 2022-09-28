## Status
Vorgeschlagen

## Kontext

Damit der Client effizient Daten vom Server beziehen kann, wird eine solide und flexible Schnittstelle benötigt.

## Entscheidungstreiber

* Kommunikation
* Standardisierung
* Skalierung
* Interoperabilität

## Optionen

* REST
* GraphQL

## Entscheidung

* Entschieden wurde sich für GraphQL in der Kommunikation im Frontend zwischen Strapi und ReactJS, um Abfragen an Strapi zu vereinfachen.
* REST wird für die zukünftige Kommunikation im Backend verwendet.

### Positive Auswirkungen

* Ausstehend

### Negative Auswirkungen

* Ausstehend

## Vorteile und Nachteile der Optionen

### REST

* Gut, weil REST ein in der Praxis erprobter, bekannter und weit verbreiteter Standard ist.
* Gut, weil REST klassische HTTP-Kommunikation nutzt und sich gut im Web einfügt.
* Gut, weil der Bekanntheitsgrad von REST dafür sorgt, dass bereits intuitiv darauf hinentwickelt wird.
* Schlecht, weil die umfangreichen Anforderungen von REST die Flexibilität und Effizienz von API-Abfragen einschränken.
* Schlecht, weil die Umsetzung umfangreicher Anforderungen auch umfangreichen Aufwand bedeutet.

### GraphQL

* Gut, weil Abfragen effizienter werden.
* Gut, weil die Schnittstelle eine klare Struktur mit starker Typisierung erhält.
* Gut, weil die Schnittstelle flexibel erweiterbar ist.
* Gut, weil die Notwendigkeit der Anpassung von Schnittstellen bei Änderungen verringert wird.
* Gut, weil GraphQL mit REST koexistieren kann.
* Schlecht, weil GraphQL Einarbeitung ein -gewöhnung benötigt.
* Schlecht, weil GraphQL noch nicht so etabliert/weit verbreitet ist wie REST.

## Links

* [Fielding, Roy Thomas. Architectural Styles and the Design of Network-based Software Architectures. Doctoral dissertation, University of California, Irvine, 2000.](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
* [https://graphql.org/](https://graphql.org/)