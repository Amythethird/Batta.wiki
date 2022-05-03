## Status
Accepted  
## Kontext
Damit in Sachen Standardisierung und Browserkompatibilität zusätzlicher Entwicklungsaufwand vermeiden kann, ist es von Vorteil auf ein Framework zurückzugreifen, das weit verbreitet ist.

## Optionen
* React (-Native)
* VueJs
* CSS Framework Bootstrap
* CSS Framework Tailwind CSS

* Prologue (Summary)
    * Komponenten basierte Frontend Entwicklung die dabei Unterstützt das System besser wartbar zu machen.
    * Modularer Aufbau von Design Komponenten für "Write ones, use everywhere".
    * Backend-Agnostik
* Discussion (Context)
    * MVVM Pattern -> Geschäftslogik kann unabhängig von der Darstellung bearbeitet werden, MVVM „erbt“ die leichtere Austauschbarkeit der View vom MVC-Muster
        * Enthält ViewModel und UI-Logiken die unabhängig von der View instanziiert werden können. Hierdurch sind keine UI-Tests nötig.
    * Abkapselung
    * Clientseitiges Rendering + Two-Way Databinding


## Entscheidung
* Das Projekt wird in React (-Native) umgesetzt

## Konsequenzen aus der Entscheidung
* VueJs kann aufgrund des MVVM Pattern unperformant, bei Verwendung von API´s und Businesslogic, sein.
* Für React sollte JSX gelernt und implementiert werden.
* React wurde noch nicht aktiv in Projekten von uns genutzt.
