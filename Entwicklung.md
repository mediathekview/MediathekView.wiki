# Vorraussetzungen
- Oracle JDK 8 / OpenJDK 8 + JavaFX
- git

# Code auschecken
```bash
mkdir mediathekview
cd mediathekview
git clone https://github.com/mediathekview/MediathekView.git
git clone https://github.com/mediathekview/MSearch.git
```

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
