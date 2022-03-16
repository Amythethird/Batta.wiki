# Frontend: VueJS & React

Status: [approved]

Deciders: [alle]

Date: [09.03.2022]


Introduction
* Optionen
* Prologue (Summary)
* Discussion (Context)
* Solution (Decision)
* Consequences (Results)

Specifics
* Optionen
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
* Solution
    * CSS-Framework folgt
    * VueJs ist bereits in mehreren Projekten in unserer Studienzeit eingesetzt worden, und erfordert keinerlei Einarbeitung mehr.
    * Beide Frontend-Frameworks zeichnen sich vor allem durch  schnelle Reaktionszeit und Wartbarkeit aus, was bei häufigen Änderungen von Content Arbeit abnimmt.
* Consequences
    * VueJs kann aufgrund des MVVM Pattern unperformant, bei Verwendung von API´s und Businesslogic, sein.
    * Für React sollte JSX gelernt und implementiert werdeb.
    * React wurde noch nicht aktiv in Projekten von uns genutzt.
