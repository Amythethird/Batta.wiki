# Architektur
![Architektur](https://github.com/Amythethird/Batta/blob/wiki-img/wiki_images/Project02/TechnischesKonzept/Architektur.png)

# Erläuterung
Die Anwendung wurde ursprünglich zu Beginn des Projekt II mit 5 Technologien, wie in den [ADRs](https://github.com/Amythethird/Batta/wiki/Technisches-Konzept) beschrieben, geplant. Jedoch stellte sich während der Entwicklung heraus, dass ein Feature Cut durchgeführt werden musste, damit der MVP fertiggestellt werden kann.

Zu den Technologien zählen:
1. Mapbox: Für eine Kartenansicht aller Shops im Suchkreis des Nutzers.
2. ReactJS: Für die Entwicklung des Frontends der Anwendung. Weitere verwendete Technologien sind Redux, Bulma und Jest.
3. Strapi: Für die Datenhaltung und Pflege der redaktionellen Inhalte. Die Kommunikation läuft über eine GraphQL Schnittstelle.
4. Deno: Für das Backend, um beispielsweise Gamification-Konzepte oder die Achievement-Verteilung zu verwalten.
5. Ebicsbox: Für das Payment, welches über das Backend mit der Anwendung interagieren soll.

In der Grafik kann man erkennen, dass Technologien, die vorerst nicht implementiert wurden leicht ausgeblichen sind. Diese Technologien werden in [Projekt III](https://github.com/Amythethird/Batta/wiki/Ausblick-auf-Projekt-III) noch relevant werden.