## Status

SUPERSEEDED by ADR [32_strapi](https://github.com/Amythethird/Batta/wiki/32_strapi)

## Kontext

Damit Händler und Shop Daten sowie Nutzerdaten verwaltet werden können, muss eine Datenbank verwendet werden, um diese über das Backend dem Frontend bereitzustellen.

## Optionen

- Relationale Datenbank
  - PostgresSQL
  - MariaDB
- NO-SQL Datenbank
  - MongoDB
  - ArangoDB

## Entscheidung

Wegen der Flexibilität des JSON Formates Attribute zu löschne und hinzuzufügen ohne die Datenbank Struktur anzupassen fällt die Entscheidung auf eine NO-SQL Datenbank.
Wegen der optionalen Schemalosigkeit von ArangoDB wird vorallem während dem Entwickloungsstart das ändern der Datenbank einfacher und kann gegen Ende durch das Anlegen eines Schmas gehärtet werden.
Zusätzlich bietet ArangoDB eine Graph Datenbank an, die das berechnen von Shops in der Nähe eines Users vereinfacht und durch weit verbreitete und gut getestete Wegfindungsalgorithmen effizient den kürzesten Weg errechnen kann

## Konsequenzen aus der Entscheidung

Es werden keine ER Modelle benötigt, und zunächst kein Schema benötigt, was das Aufsetzen der Datenbank beschleunigt. Schemas können zunächst formlos festgehalten werden während die Datenbank noch aufgebaut wird und nach Festlegung auf ein Schema fest in der ArangoDB Instanz verankert werden.
