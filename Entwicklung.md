# Vorraussetzungen
- Oracle JDK 8 / OpenJDK 8 + JavaFX
- git
- [optional] git-flow (git-flow ist eine optionale Tool Sammlung für ein vereinfachtes Arbeiten mit git siehe: https://danielkummer.github.io/git-flow-cheatsheet/index.de_DE.html) 

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MediathekView.git
git clone https://github.com/mediathekview/MSearch.git
cd MediathekView
```

# Git Flow workflow [Git Flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.de_DE.html)
```bash
# Installationsanweisungen findest du im Cheatsheet.
git flow init # Alle Einstellungen auf Standard
```

## Feature entwickeln
```bash
# Als Name wird immer eine Issue Nummer verwendet, also vorher ein Issue erstellen, wenn nicht schon vorhanden.
git flow feature start '#112' # Beispiel
# entwickeln
git flow feature finish '#112' # Feature fertig stellen
```
## HotFix entwickeln
```bash
# Als Name wird wieder nur eine Issue Nummer verwendet.
git flow hotfix start '#113' # Beispiel
# hotfix entwickeln
git push origin '#113' # Hochladen und Pull Request erstellen.
```

# Git Workflow

## Feature entwickeln
```bash
# Als Name wird immer eine Issue Nummer verwendet, also vorher ein Issue erstellen, wenn nicht schon vorhanden.
git checkout -b 'feature/#112' master # Beispiel für Feature #112
git push -u origin 'feature/#112' # Pusht den Beispiel branch
# Weiteres siehe: Weitergehender allgemeiner git Workflow
```
## HotFix entwickeln
```bash
# Als Name wird wieder nur eine Issue Nummer verwendet.
git checkout -b 'hotfix/#112' master # Beispiel für Bug #112
git push -u origin 'hotfix/#112' # Pusht den Beispiel branch
# Weiteres siehe: Weitergehender allgemeiner git Workflow
```

## Weitergehender allgemeiner git Workflow
```bash
# entwickeln
git push # Regelmäßig bzw. am besten nach jedem baufähigen Commit.
# Wenn die Entwicklung fertig ist nochmal pushen und dann Pull Request erstellen. Dann ggf. nötige Änderungen einbauen und nach erfolgreichem merge den branch löschen. Entweder via GitHub oder:
git branch -d [branchname hier, z.B. feature/#112]
git push origin --delete [branchname hier]
```

# Allgemeiner Git Hinweis
Issues können automatisch durch Key Words bei Commits auf dem master branch geschlossen werden: https://help.github.com/articles/closing-issues-via-commit-messages/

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
