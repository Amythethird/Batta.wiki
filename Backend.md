# Backend
Zu Beginn der 2. Projektphase wurde die Entscheidung über die [Datenbank Technologie](https://github.com/Amythethird/Batta/wiki/31_database-technology) einstimmig von der Gruppe geändert, da sich dadurch die Möglichkeit eröffnete eine neue Technologie kennenzulernen und produktiv einzusetzen.  
Wie in ADR [32_strapi](https://github.com/Amythethird/WTW_Veedelsretter/wiki/32_strapi) beschrieben, nutzen wir das Headless CMS [Strapi](https://strapi.io) als zentrale Datenverwaltung. Dies ermöglichte uns einfach über ein grafisches Interface Daten hinzuzufügen und problemlos über eine GraphQL Schnittstelle zugänglich zu machen. Auch konnten wir uns auf die Entwicklung des Frontends konzentrieren, da wir durch Strapi komplett auf ein klassisches Backend wie Deno verzichten konnten. Zwar behielten wir unser ADR zu [Deno](https://github.com/Amythethird/Batta/wiki/22_backend-technology) lange in der Hinterhand und implementierten dieses auch in Grundzügen. Grund dafür war, dass wir für komplexe Operationen uns die Möglichkeit erhalten wollten, diese über ein klassisches Backend laufen zu lassen. Diese Operationen waren zum Beispiel das Rendern der Karte und berechnen der Koordinaten. Tests ergaben jedoch, dass diese Operation auch im Frontend problemlos einsetzbar war und auch performanter, da sich dir Round-Trips zum Backend gespart wurden. Daraufhin entfernten wir das klassische Deno Backend und verblieben nur mit Strapi.

## Strapi GraphQL
Als Schnittstelle entschieden wir uns für GraphQL, da uns dies eine flexiblere Abfrage der Daten ermöglichte. Zur Implementierung der GraphQL Schnittstelle in Strapi war das [GraphQL](https://docs.strapi.io/developer-docs/latest/plugins/graphql.html) Plugin nötig.



Der folgende Unterpunkt behandelt das Deployment der Anwendung.

- [Deployment](https://github.com/Amythethird/Batta/wiki/Deployment)