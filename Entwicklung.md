## Einleitend

Die Web-Applikation ist eine indirekte Weiterentwicklung des [Veedelsretter](www.veedelsretter.de). Aus den Anforderungen unseres Stakeholder entstand eine Plattform die zum einen, einen Bildungsauftrag erfüllen , und die Nachhaltigkeitsziele stationärer Händler stärken soll. 
Durch den erwerb "Nachhaltiger" Gutscheine sollen dem Nutzer durch Artefakte der **Gamification** Ressourcen Schohnung sowie dessen erhaltung näher gebracht werden.
Durch den erwerb dieser Gutscheine, die zum einen verschenkt aber auch selbst behalten werden können, unterstützen Käufer zudem den Händler und dessen einsatz für den Verkauf Nachhaltiger Waren.

## Frameworks, Bibliotheken und NodeModules
Bereits in den ADR´s wurde viel über den Einsatz moderner Frontend Frameworks wie VueJS und Angular diskutiert. Letztlich wurde die gesamte Batta App mit der JavaScript Bibliothek ReactJS in Kombination mit Bulma.io als Frontend-CSS/SCSS Framework umgesetzt. Als Script Sprache wurde im ganzen Projekt Typescript verwendet. Um Zustandsinformationen während der Laufzeit, übergreifen aus jeder Komponente abrufen zu können wurde zudem die JavaScript Bibliothek Redux verwendet. 

### Bulma
Die Wahl eines modernen CSS Frameworks ist komplex. Die meisten Frameworks haben ein großes Feature Set und häufig auch bereits implementierte JS Scripte für weiter Funktionalitäten oder etwas Icon Fonts. Die Entscheidung fiel vor allem auf Bulma, da es keine erweiterte Funktionalität neben dem Styling hat, dadurch ist es deutlich leichtgewichtiger. Es bietet außerdem die Möglichkeit, im späteren Verlauf des Projekts nur notwendige Komponenten zu importieren und so noch leichtgewichtiger zu werden. Die meisten relevanten Style Faktoren lassen sich zudem global mittels Variablen anpassen. 

## Komponenten und Pattern
ReactJs nutzt zur darstellung anders an VueJS und Angular eine JavaScript Syntaxerweiterung (JSX). Dies ermöglicht das lose koppeln von UI und Logik.
Die Bibliothek ermöglich das erzeugen von Komponenten auf zwei verschiedene Arten:
* Class-Components: Bestehen aus JavaScript Klassen und k ̈onnen Lifecycle Methoden verwenden um Zustände zwischen Komponenten während
der Laufzeit zu verändern.
* Functional-Components: Functional Components sind JavaScript Funktionen die Properties entgegennehmen können und React-Komponenten
mit Hilfe von JSX zurückzugeben.

Batte wurde mit der zweiten Variante, den Functional Components entwickelt.
Damit die Entwicklung bereits von beginn an, performant und ....läuft wurden die React Pattern für Funktionale Komponenten verwendet.
* Conditional Rendering Design: Ermöglicht es Komponenten an eine Bedingung zu knüpfen. Erst wenn diese Bedingung erfüllt ist, werden Komponenten innerhalb des Codes gerendert. 
```HTML 
let mailInput;
  if (isGift) {
    mailInput = (
      <div className="field">
        <p className="control has-icons-left has-icons-right">
          <input className="input" type="email" placeholder="Email" />
          <span className="icon is-small is-left">
            <i className="fas fa-envelope"></i>
          </span>
          <span className="icon is-small is-right">
            <i className="fas fa-check"></i>
          </span>
        </p>
      </div>
    );
  } 
```
Das Beispiel zeigt die Implementierung eines E-Mail input und soll nur bei Bedarf gerendert werden. 

* Hooks: Hooks ermöglichen es Funktionalen Komponenten einen Zustand zu besitzen und an andere Komponenten weiterzuleiten. Dies war bis 2016 nur Klassen Komponenten möglich.

``` TypeScript
  const [filter, setFilter] = React.useState(false);
```

## Modularisierung
Komponenten basierte Bibliotheken/Frameworks ermöglichen eine Kapselung und Modularisierung aller Funktionen und bestandteile der Applikation.
Nachdem alle [Funktionale Anforderungen](https://github.com/Amythethird/Batta/wiki/Funktionale-Anforderungen) erfasst wurden, konnten die React Komponenten Funktional und Repräsentativ erstellt werden.
<details>
<ol>
  <li>Layout Komponenten
 <ol>
      <li>header</li>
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
</details>
Dabei erfüllt jede Komponente nur einen Zweck und entspricht den SOLID Prinzipen. Viele der Komponenten konnten aufgrund dessen das, dass Datenmodell immer wieder überarbeitet werden musste, erst sehr spät vollständig Integriert werden. 

## Zukunft
Viele der in den Anforderungen aufgelisteten Funktionen wurden für den MVP nicht implementiert. Auch wurden einzelne Bereiche noch statisch hinzugefügt. Diese und viele weitere inhalte werden mit den nächsten Updates aber implementiert werden.

