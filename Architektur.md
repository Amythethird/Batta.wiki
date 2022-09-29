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

# Warum (vorerst) kein Backend
Das Backend war bisher noch nicht relevant, weil wir uns in diesem Semester rein auf das Online bringen einer minimalisierten Webanwendung fokussiert haben. Da das Backend weder mit der Datenhaltung noch mit anderen Teilsystemen kommunizieren musste, haben wir uns dazu entschieden das Backend vorerst aus dem System zu entfernen. Das Anwendungsszenario wäre in diesem Projekt für Features wie der Gamification, der Achievement und das Payment gewesen und da diese Features nicht Teil des MVPs sind wurde das Backend auf das Projekt III verlegt.