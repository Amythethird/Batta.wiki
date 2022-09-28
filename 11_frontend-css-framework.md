## Status

Accepted

## Kontext

Für die drei Haupttechnologien des Web (HTML, JavaScript und CSS) wird abgewägt, ob der Einsatz eines CSS Frameworks die Qualität und Effizienz der Entwicklung verbessern kann. 

Dieses Dokument beschreibt die mögliche Auswahl eines CSS-Frameworks.

## Optionen

Zur Auswahl stehen zahlreiche Rahmenwerke, Paradigmen und Methoden. Die betrachteten Optionen zählen zu den momentan verbreitesten. 

- Lean (ausschließlich CSS)
- CSS Preprozessoren wie SASS/SCSS
- Tailwind CSS
- Bulma
- Bootstrap
- Foundation

## Entscheidung
* Als Frontend-CSS Framework kommt Bulma zum Einsatz in Kombination mit SASS als Präprozessor.

## Konsequenzen aus der Entscheidung
* Bulma muss mit seinen Komponenten innerhalb des Projektes an SASS angepasst werden. 
* Bulma nutzt keinen Präprozessor, unterstützt diese aber teilweise.
* In Bulma können die einzelnen Komponenten via NPM nachinstalliert werden.
* Bulma umfasst ausschließlich CSS Funktionalitäten, was das Projekt nicht unnötig aufbläht.
