## Status

SUPERSEEDED by ADR-xxx

## Kontext

Damit Händler und Shop Daten sowie Nutzerdaten verwaltet werden können, muss eine Datenbank verwendet werden, um diese über das Backend dem Frontend bereitzustellen.

## Optionen

- Relationale Datenbank
  - PostgresSQL
  - MariaDB
- NO-SQL Datenbank
  - MongoDB
  - ArangoDB
- Headless CMS Strapi (LightQL)

## Entscheidung

Eingesetzt wird Strapi in Verbindung mit einer LightQL Datenbank.

<!--Wegen der Flexibilität des JSON Formates Attribute zu löschne und hinzuzufügen ohne die Datenbank Struktur anzupassen fällt die Entscheidung auf eine NO-SQL Datenbank.
Wegen der optionalen Schemalosigkeit von ArangoDB wird vorallem während dem Entwickloungsstart das ändern der Datenbank einfacher und kann gegen Ende durch das Anlegen eines Schmas gehärtet werden.
Zusätzlich bietet ArangoDB eine Graph Datenbank an, die das berechnen von Shops in der Nähe eines Users vereinfacht und durch weit verbreitete und gut getestete Wegfindungsalgorithmen effizient den kürzesten Weg errechnen kann-->

## Konsequenzen aus der Entscheidung

Mittels der von Strapi bereitgestellten Schnittstelle, wird das Deno Backend entlastet, da Anfragen nicht zwingend über dieses laufen müssen. Die Strukturierung von Daten wird durch Strapi vereinfacht und automatisiert verwaltet. Es ist möglich Module zu installieren, die zB Login und Zahlung innerhalb der Anwendung ermöglichen.

<!--Es werden keine ER Modelle benötigt, und zunächst kein Schema benötigt, was das Aufsetzen der Datenbank beschleunigt. Schemas können zunächst formlos festgehalten werden während die Datenbank noch aufgebaut wird und nach Festlegung auf ein Schema fest in der ArangoDB Instanz verankert werden.-->
