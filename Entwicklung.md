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
Issue auf Github erstellen oder vorhandenes verwenden. z.B. #112.
Label "inBearbeitung" setzen und Assignees auf dich setzen.
#### Mit Gitflow
```bash
git fetch -p
git checkout develop
git pull origin develop
# Als Name wird immer eine Issue Nummer verwendet
git flow feature start '#112' # Beispiel für Feature #112
# deine Änderungen am Code machen und mit git add und git commit arbeiten.
git fetch -p
git checkout develop
git pull origin develop
git flow feature finish '#112' # Feature fertig stellen (Es wird automatisch in develop gemergt und auf github hochgeladen.)
```
#### Ohne Gitflow
```bash
git fetch -p
git checkout develop
git pull origin develop
# Als Name wird immer eine Issue Nummer verwendet
git checkout -b 'feature/#112' # Beispiel für Feature #112
# deine Änderungen am Code machen und mit git add und git commit arbeiten.
git fetch -p
git checkout develop
git pull origin develop
git merge 'feature/#112' # Änderungen in develop mergen
git push origin develop # Änderungen hochladen
```
Nach fertigstellung des Features entferne das Label "inBearbeitung" wieder beim Issue und füge "ReleaseBereit" hinzu.
Setze Assignees zusätzlich auf alex1702.

## HotFix entwickeln
Issue auf Github erstellen oder vorhandenes verwenden. z.B. #113.
Label "inBearbeitung" setzen und Assignees auf dich setzen.

#### Mit Gitflow
```bash
git fetch -p
git checkout master
git pull origin master
# Als Name wird wieder nur eine Issue Nummer verwendet.
git flow hotfix start '#113' # Beispiel Hotfix #113
# deine Änderungen am Code machen und mit git add und git commit arbeiten.
git push origin 'hotfix/#113' # Hochladen des Hotfix zu Github
```

#### Ohne Gitflow
```bash
git fetch -p
git checkout master
git pull origin master
# Als Name wird wieder nur eine Issue Nummer verwendet.
git checkout -b 'hotfix/#113' master # Beispiel für Bug #113
# deine Änderungen am Code machen und mit git add und git commit arbeiten.
git push origin 'hotfix/#113' # Hochladen des Hotfix zu Github
```

Nach fertigstellung des Hotfix entferne das Label "inBearbeitung" wieder und füge "ReleaseBereit" beim Issue hinzu.
Setze Assignees zusätzlich auf alex1702.
Erstelle als letztes noch 2 Pull Requests: Einmal gegen master und einmal gegen develop.

## Weitergehender allgemeiner git Workflow
```bash
# entwickeln
git push # Regelmäßig bzw. am besten nach jedem baufähigen Commit.
# Wenn die Entwicklung fertig ist nochmal pushen und dann Pull Request erstellen. Dann ggf. nötige Änderungen einbauen und nach erfolgreichem merge den branch löschen. Entweder via GitHub oder:
git branch -d [branchname hier, z.B. feature/#112] # Löscht den Branch lokal
git push origin :[branchname hier] # Löscht den Branch bei Github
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
