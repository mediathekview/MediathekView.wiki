Für neue Entwickler hier ein Quickstart Guide: https://github.com/mediathekview/MediathekView/wiki/Quickstart-Guide

Um den Code für die Zukunft wartbar zu halten und Bugs zu minimieren sollte der Code so sauber wie nötig geschrieben werden. Hierzu empfhielt sich z.B. folgende Lektüre: https://www.bbv.ch/images/bbv/pdf/downloads/V2_Clean_Code_V3.pdf [(archivierte Version)](https://web.archive.org/web/20190809104453/https://www.bbv.ch/images/bbv/pdf/downloads/V2_Clean_Code_V3.pdf)

# Voraussetzungen
- Java 8 JDK (für OpenJDK wird zusätzlich JavaFX benötigt)
- `git`
- `git-flow` (*optional*; eine Toolsammlung für vereinfachtes Arbeiten mit Git Flow, siehe [Workflow](#workflow)) 

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MediathekView.git
cd MediathekView
```

## Workflow
Wir setzten Git Flow als Workflow ein. Wir empfehlen die dazugehörigen Tools zu verwenden. Es ist es aber auch möglich mit reinem Git zu arbeiten.

- [[mit Tools|Entwicklung:-git-flow]] (**empfohlen**)
- [[ohne Tools|Entwicklung:-Ohne-git-flow]]

## Weitergehender Allgemeiner `git`-Workflow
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
* Verzeichnisse `MLib` und `MediathekView` mit Netbeans öffnen

# Entwicklung mit Eclipse
* Falls noch nicht vorhanden: [Plugin buildship](https://projects.eclipse.org/projects/tools.buildship) installieren
* Projekt `MediathekView` als Gradle-Projekt importieren. `MSearch` wird automatisch mit importiert.

[CheatSheet]: https://danielkummer.github.io/git-flow-cheatsheet/index.de_DE.html
