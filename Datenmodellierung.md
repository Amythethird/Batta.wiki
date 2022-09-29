# Datenmodellierung
![Datenmodellierung](https://github.com/Amythethird/Batta/blob/wiki-img/wiki_images/Project02/TechnischesKonzept/datenmodellierung.png)
## Key Facts
- Im Datenmodell existieren 3 User-Tabellen unter denen die Nutzer in Strapi-User, Customer und Shop-Besitzer unterschieden werden. Die Aufteilung ist atypisch für herkömmliche ER-Modelle. Strapi lässt eine korrekte ER-Modellierung technisch nicht zu. Das Problem wurde gelöst durch die Aufteilung des Nutzers in 3 verschiedene Tabellen, um einzelne Szenarien abzudecken.
- Ein Shop hat alle relevante [funktionale](https://github.com/Amythethird/Batta/wiki/Funktionale-Anforderungen) und [designtechnische](https://github.com/Amythethird/Batta/wiki/Designentwürfe) Merkmale, die einen Shop auf der Plattform ausmachen. Auch hier war die Aufteilung aufgrund fehlender Vererbungsmöglichkeiten umständlicher gestaltet, aber solange das Pattern über die GraphQL Schnittstelle eingehalten wird, führt das zu keine technische Probleme.
- Schließlich gibt es noch die Achievement, die an Coupons gekoppelt sind, denn gekaufte Coupons enthalten die notwendigen Informationen für das zu erhaltene/gewinnende Achievement.

Anmerkung: Das Payment wurde zu Beginn mit modelliert findet aber noch keine Anwendung im MVP.