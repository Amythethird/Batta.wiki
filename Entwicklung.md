## Frontend Entwicklung

## Einleitung
Das Frontend wurde mit der JavaScript Bibliothek [React](https://reactjs.org/) entwickelt. Dies ermöglichte es, die Webapplikation modular zu entwickeln und bei Bedarf zu erweitern. Unter zuhilfe nahme verschiedener Frontend Frameworks und Bibliotheken wie [Bulma](https://bulma.io/) und [Font Awesome](https://fontawesome.com/) konnten diese wiederverwendbaren Komponenten mit weiteren Funktionalitäten angereichert werden.

## Abwägungen
Alternativen zu React wurden bereits vor der Entwicklung mithilfe von ADR´s [ADR- Frontend JS Framework](https://github.com/Amythethird/Batta/wiki/10_frontend-js-framework) diskutiert. Neben den Vorteilen der in diesem ADR genannten Bibliotheken/Frameworks wurden auch die Nachteile dessen abgewägt. Die entscheidung das VueJs aufgrund des MVVM Pattern unperformant, bei Verwendung von API´s und Businesslogic sein kann, traf auf React während der Entwicklung auch zu. Was zu beginn nicht ganz klar aus der Dokumentation von React hervorging war, das es unterschiede in der Entwicklung von React Components gibt. React selbst verweißt zwar auf die verwendung Funktionaler Komponenten statt Klassen basierter Komponenten, nennt aber zu beginn nicht den genauen Unterschied zwischen diesen. <br> 
<div align="center">
  "The above two components are equivalent from React’s point of view"
</div>
<br>
Nachdem beide Implementierungen getestet wurden, wurde weiter mit den Funktionalen Komponenten entwickelt, da diese deutlich effizienter und kürzer einzubinden waren als Klassen.

### Kapselung/Modularisierung
Komponenten basierte Bibliotheken/Frameworks ermöglichen eine Kapselung und Modularisierung aller Funktionen und bestandteile der Applikation.
Nachdem alle [Funktionale Anforderungen](https://github.com/Amythethird/Batta/wiki/Funktionale-Anforderungen) erfasst wurden, konnten die React Komponenten Funktional und Repräsentativ erstellt werden.
<ol>
  <li>Layout Komponenten
 <ol>
      <li>nav</li>
      <li>footer</li>
      <li>main</li>
 </ol>
</li>
  <li>Globals
 <ol>
      <li>categories</li>
      <li>headerShop</li>
      <li>headerUser</li>
      <li>headerUser</li>
      <li>headerUser</li>
      <li>sorted</li>
 </ol>
</li>
  <li>Elements
    <ol>
      <li>badges</li>
      <li>blogPost</li>
      <li>blogTeaser</li>
      <li>comment</li>
      <li>favorites</li>
      <li>masonry</li>
      <li>rating</li>
      <li>shopCard</li>
      <li>socialMedia</li>
      <li>voucher</li>
    </ol>
  </li>
  <li>App/Pages
  <ol>
      <li>landing</li>
      <li>login</li>
      <li>payment</li>
      <li>shops</li>
      <li>shopView</li>
      <li>user</li>
    </ol>
</li>
</ol> 



