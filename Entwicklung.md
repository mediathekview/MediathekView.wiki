# Vorraussetzungen
- Oracle JDK 8 / OpenJDK 8 + JavaFX
- git und git-flow

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MediathekView.git
git clone https://github.com/mediathekview/MSearch.git
cd MediathekView
```

# Git workflow [Git Flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.de_DE.html)
```bash
# Installationsanweisungen findest du im Cheatsheet.
git flow init # Alle Einstellungen auf Standard
```

# Featue entwickeln
```bash
# Als Name wird immer eine Issue Nummer verwendet, also vorher ein Issue erstellen, wenn nicht schon vorhanden.
git flow feature start '#112' # Beispiel
# entwickeln
git flow feature finish '#112' # Feature fertig stellen
```
# HotFix entwickeln
```bash
# Als Name wird wieder nur eine Issue Nummer verwendet.
git flow hotfix start '#113' # Beispiel
# hotfix entwickeln
git push origin '#113' # Hochladen und Pull Request erstellen.
```

# Release wird vom Repoverantwortlichen angelegt oder wenn man von ihm den Auftrag bekommt.


# Bauen und starten an der Kommandozeile
```bash
cd MediathekView
./gradlew run
```

# Entwicklung mit Netbeans
* Verzeichnisse `MSearch` und `MediathekView` mit Netbeans öffnen

# Entwicklung mit Eclipse
* Falls noch nicht vorhanden: [Plugin buildship](https://projects.eclipse.org/projects/tools.buildship) installieren
* Projekt `MediathekView` als Gradle-Projekt importieren. `MSearch` wird automatisch mit importiert.
