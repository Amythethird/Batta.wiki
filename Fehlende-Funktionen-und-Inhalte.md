# Fehlende Funktionen und Inhalte

Aufgrund der Größe des Projekts konnten nicht alle geplanten Features vollständig implementiert werden. Im Folgenden werden die sichtbaren, jedoch nicht funktionalen Features aufgelistet und kurz beschrieben.

## Navigation und Footer
Der Vollständigkeitshalber wurde die Navigationsleiste mit den Links "Über uns" und "Kontakt" versehen. Da diese aber nicht Teil des MVPs waren, haben diese keine Funktion. Dasselbe gilt für den Footer.

## Blogartikel
Wegen des großen redaktionellen Aufwands und um Urheberrechtskonflikte zu vermeiden, wurde dieses Feature bewusst nur in Ansätzen implementiert. So existieren auf der Hauptseite drei Dummy-Artikel, die jedoch keine Weiterleitung auf den Blogbereich besitzen. Dasselbe gilt für den Blog Link in der Navigationsleiste der Seite.
![Blogartikel auf der Hauptseite](https://github.com/Amythethird/Batta/blob/wiki-img/wiki_images/Project02/unimplemented/Blog.PNG)
Da dieses Feature außerhalb der Scope von Projekt 3 liegt, ist eine Implementierung in naher Zukunft nicht vorgesehen, und wird vermutlich mit Livegang der Plattform einhergehen.

## Shops und Filter
Auf der Shopseite muss im MVP explizit nach Shops gesucht werden, um diese angezeigt zu bekommen. Bei der Suche funktionieren im Moment leider nur die Postleitzahl (anders als der Platzhalter suggeriert). In den unteren Filtern gibt es im Moment noch keine Funktion, da dies wegen Problemen mit der [Datenmodellierung](https://github.com/Amythethird/Batta/wiki/Probleme#datenmodell) in der vorgegebenen Zeit nicht umsetzbar war.
![Shops Filter](https://github.com/Amythethird/Batta/blob/wiki-img/wiki_images/Project02/unimplemented/Shops.PNG)
Des Weiteren wurde der Slider "Entfernung" nicht mit Funktion versehen, da wir erst relativ spät eine passende und kostenlose Maps-API fanden, für die keine Kreditkarte notwendig ist. Insofern war es uns nicht möglich das Map Feature zur automatischen Suche von Shops in der Nähe zu implementieren.

## Registrierung und Anmeldung
Wegen Problemen mit der verwendeten Backend Technologie ([Strapi](https://github.com/Amythethird/Batta/wiki/32_strapi)) konnte zwar der Login implementiert werden. Die Registrierung stellte jedoch größere Probleme dar, weshalb hier nur die Form existiert.
![Registrierung und Login](https://github.com/Amythethird/Batta/blob/wiki-img/wiki_images/Project02/unimplemented/Register.PNG)