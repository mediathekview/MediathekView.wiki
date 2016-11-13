# Vorraussetzungen
- Oracle JDK 8 / OpenJDK 8 + JavaFX
- `git`
- [optional] `git-flow` (Toolsammlung für ein vereinfachtes Arbeiten mit Git, siehe [Cheatsheet][CheatSheet]) 

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MediathekView.git
git clone https://github.com/mediathekview/MSearch.git
cd MediathekView
```

# `git-flow` Workflow
[Cheatsheet][CheatSheet]
```bash
# Installationsanweisungen findest du im Cheatsheet.
git flow init # Alle Einstellungen auf Standard
```

## Feature entwickeln
Issue auf GitHub erstellen oder vorhandenes verwenden, z.B. #112.
Label "InBearbeitung" setzen und Assignee auf dich.

#### Mit `git-flow`
```bash
git fetch -p # -p/--purge entfernt Branch-Referenzen die Remote nicht mehr existieren.
git checkout develop
git pull origin develop
# Als Name wird immer eine Issue Nummer verwendet, optional kann zusätzlich noch ein Name vergeben werden.
git flow feature start '#112' # Beispiel für Feature #112
#
# Deine Änderungen am Code machen, mit `git add` und `git commit` arbeiten.
#
git fetch -p
git checkout develop
git pull origin develop
git flow feature finish '#112' # Feature fertig stellen (Es wird automatisch in `develop` gemergt und auf GitHub hochgeladen.)
```
#### Ohne `git-flow`
```bash
git fetch -p
git checkout develop
git pull origin develop
# Als Name wird immer eine Issue Nummer verwendet, optional kann zusätzlich noch ein Name vergeben werden.
git checkout -b 'feature/#112' # Beispiel für Feature #112
#
# Deine Änderungen am Code machen, mit `git add` und `git commit` arbeiten.
#
git fetch -p
git checkout develop
git pull origin develop
git merge 'feature/#112' # Änderungen in `develop` mergen
git push origin develop # Änderungen hochladen
```
Nach Fertigstellung des Features entferne das Label "InBearbeitung" beim Issue wieder und füge "Releasebereit" hinzu, setze Assignees zusätzlich auf alex1702.

## HotFix entwickeln
Issue auf GitHub erstellen oder vorhandenes verwenden. z.B. #113.
Label "InBearbeitung" setzen und Assignee auf dich setzen.

#### Mit `git-flow`
```bash
git fetch -p
git checkout master
git pull origin master
# Als Name wird wieder nur eine Issue Nummer verwendet, optional kann zusätzlich noch ein Name vergeben werden.
git flow hotfix start '#113' # Beispiel Hotfix #113
#
# Deine Änderungen am Code machen, mit `git add` und `git commit` arbeiten.
#
git push origin 'hotfix/#113' # Hochladen des Hotfix zu GitHub
```

#### Ohne `git-flow`
```bash
git fetch -p
git checkout master
git pull origin master
# Als Name wird wieder nur eine Issue Nummer verwendet, optional kann zusätzlich noch ein Name vergeben werden.
git checkout -b 'hotfix/#113' master # Beispiel für Bug #113
#
# Deine Änderungen am Code machen, mit `git add` und `git commit` arbeiten.
#
git push origin 'hotfix/#113' # Hochladen des Hotfix zu GitHub
```

Nach Fertigstellung des Hotfix entferne im Issue das Label "InBearbeitung" wieder und füge stattdessen "Releasebereit" hinzu.
Setze Assignees zusätzlich auf alex1702.  
Erstelle als letztes noch **2** Pull Requests: Einmal gegen `master` und einmal gegen `develop`.

## weitergehender Allgemeiner `git`-Workflow
- Entwickeln: Regelmäßig, am besten nach jedem baufähigen Commit, pushen.
`git push`
- Wenn die Entwicklung fertig ist nochmal pushen und dann Pull Request erstellen. Dann ggf. nötige Änderungen einbauen und nach erfolgreichem Merge den Branch löschen. Entweder via GitHub oder mit `git`:  
```
# Löscht den Branch "branchname", (bspw. "feature/#112") lokal, aber nur wenn breits gemerged wurde.
git branch -d [branchname]
# Löscht den Branch bei GitHub, der ":" ist wichtig.
git push origin :[branchname] 
```

# Allgemeiner GitHub Hinweis
Issues können automatisch durch Keywords bei Commits auf `master` geschlossen werden: [Closing issues via commit messages](https://help.github.com/articles/closing-issues-via-commit-messages/)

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

[CheatSheet]: https://danielkummer.github.io/git-flow-cheatsheet/index.de_DE.html
