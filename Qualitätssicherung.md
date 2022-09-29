# Linting und Formatting

Im gesamten Projektverzeichnis wird Prettier als Formatter genutzt. Somit wird ein einheitliches Format gewährleistet, wodurch Änderungen am Code nicht so schnell zu Konflikten führen und leichter erkannt sowie analysiert werden können. Zudem wurde im Frontend ESLint als Linter eingerichtet und mit den empfohlenen Regeln für React-Anwendungen konfiguriert, um diese während der Entwicklung einfacher einzuhalten.

Formatter sowie Linter wurden zudem über eine Git Commit Hook mittels husky eingebunden, sodass ein Commit von Code, der gegen Formatting oder Linting Regeln verstößt bei korrekten Setup nur über Umwege möglich ist. Das erleichtert die Disziplin bei der kontinuierlichen Einhaltung dieser Regeln.

# Testing

Mit dem Aufsetzen des Projektes wurde im Frontend Jest als Unit Testing Framework eingerichtet.

Aufgrund der knappen zeitlichen Begrenzung des Moduls Projekt II wurden jedoch nur vereinzelt Unit Tests geschrieben. Das Testing wurde daher als mögliche Thematik für Projekt III identifiziert (siehe [Ausblick auf Projekt III](https://github.com/Amythethird/Batta/wiki/Ausblick-auf-Projekt-III)).