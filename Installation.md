Eine ausführliche Anleitung zur Installation von MediathekView finden Sie unter <https://sourceforge.net/p/zdfmediathk/wiki/Anleitung/>. Hier soll eine überarbeitete Version entstehen.


***


# Vorraussetzungen - Java und JavaFX
Neben der eigentlichen Anwendung benötigt man zum ausführen von MediathekView (MV) eine aktuelle Version der Java-Laufzeitumgebung. Je nach Betriebssystem gibt es verschiedenen Wege um Java zu installieren.

## Linux
Java ist meist als Paket im Paketmanager der Distribution verfügbar. Neben der Java-Laufzeitumgebung _OpenJDK_ ist zusätzlich noch _OpenJFX_ notwendig. OpenJFX ist Teil des OpenJDK Projekt und sollte ab Version 8 in einem Paket ausgeliefert werden (siehe <https://wiki.openjdk.java.net/display/OpenJFX/Platforms>).

### Installation über die Kommandozeile
Die aktuelleste Anleitung zur Installation von openjdk über die Kommandozeile ist unter <http://openjdk.java.net/install/> zu finden.

Ubuntu, Debian, Linux Mint:
```bash
sudo apt install openjdk-8-jre
```

Red Hat, Fedora, OpenSuse:
```bash
su -c "yum install java-1.8.0-openjdk"
```

## Windows
Unter <https://java.com> stehen Installationspakete für Java zum Download bereit. Für Anwender ist die Standardversion von Java (JRE - Java Runtime Environment) ab Version 8 ausreichend.

## macOS / OSX
Unter <https://java.com> stehen Installationspakete für Java zum Download bereit. Für Anwender ist die Standardversion von Java (JRE - Java Runtime Environment) ab Version 8 ausreichend.

# Vorraussetzungen - Video Player
Um die Dateien aus der Mediathek abzuspielen ist ein Video Player notwendig.
Je nach Betriebssystem stehen hier mehrere Programme zur Auswahl:
* VLC media player <https://www.videolan.org/> - Linux, Windows und macOS
** Hinweis: Unter OpenSuse ist für VLC noch zusätzlich das Paket vlc-codecs erforderlich.
* Videos / Totem <https://wiki.gnome.org/Apps/Videos> - Linux mit GNOME-Desktop
* u.v.a.
Eine Anleitung zur Installation finden Sie auf der Homepage des jeweiligen Video Players.

# Installation
## Linux
Wie Java ist MV oft über den Paketmanager der Distribution erhältlich. Neben der eigentlichen Anwendung sind noch zwei Pakete für die Handhabung von Videodaten notwendig.
Je nach Verfügbarkeit muss jeweils eines der unten aufgeführten Pakete installiert werden: 
* flvstreamer oder rtmpdump
* FFmpeg oder avconv

### Installation über die Kommandozeile
Ubuntu, Debian, Linux Mint:
```bash
sudo apt install mediathekview
```

Red Hat, Fedora, OpenSuse:
```bash
su -c "yum install mediathekview"
```

### Grafische Installation
Suchen Sie im Paketmanager nach _MediathekView_

### Manuelle Installation
Ist MV nicht im Paketmanager der Distribution verfügbar, kann  die Anwendung auch manuell installiert werden.
* Auswählen des Disk-Images mit der letzten Version von MV auf der Download-Seite
* Herunterladen der *.zip-Datei auf den Rechner
* Entpacken der zip-Datei an einer geeigneten Stelle, z.B. unter /home/<Benutzername>\MediathekView\
* In der entpackten Ordnerstruktur befindet sich das Shell-Script MediathekView__Linux.sh
* Nach der Installation kann die *.zip-Datei gelöscht werden

## macOS/OSX ab 10.7.3
### Installation über die Kommandozeile
Falls auf dem System der Paketmanager brew installiert ist, kann dieser benutzt werden um MV zu installieren.

```bash
brew install Caskroom/cask/mediathekview
```

### Grafische Installation
* Auswählen des Disk-Images mit der letzten Version von MV auf der Download-Seite
* Herunterladen der *.dmg-Datei auf den Rechner
* Doppelklick auf die dmg-Datei um das Image zu öffnen
* Kopieren der MediathekView Anwendung in den Programme-Ordner auf der Festplatte
* Starten der Anwendung durch öffnen der Anwendung aus dem Programme-Ordner
** Aufgrund der Sicherheitseinstellungen von macOS kann es beim ersten Start von MV zu einer Warnung kommen. Um MV trotzdem zu starten, halten Sie die ctrl-Taste gedrückt während Sie auf das Programm klicken. Wählen Sie aus dem Menü "Öffnen" aus.
* Nach der Installation kann die *.dmg-Datei gelöscht werden

## Windows
* Auswählen des Disk-Images mit der letzten Version von MV auf der Download-Seite
* Herunterladen der *.zip-Datei auf den Rechner
* Entpacken der zip-Datei an einer geeigneten Stelle, z.B. unter C:\Users\<Benutzername>\MediathekView\
* In der entpackten Ordnerstruktur befindet sich die Programmdatei MediathekView.exe
* Nach der Installation kann die *.zip-Datei gelöscht werden

## Update
<u>Windows:</u> Das Update von MediathekView geschieht dadurch, dass man die heruntergeladene ZIP-Datei der neuen Version in das selbe Verzeichnis entpackt, in dem sich die alte Version befindet. Anschließend kann man von der Startdatei im neuen Programmordner (z.B. "MediathekView_10") eine Desktopverknüpfung erstellen (vgl. Abschnitt oben). Bevor man den alten Programmordner (z.B. "MediathekView_3.3.0") löscht, sollte man allfällige selbst installierte Hilfsprogramme und Skripte transferieren. Die Einstellungen der vorhergehenden Programmversion werden von der neuen Version verwendet; es gibt also keinen neuen Einrichtungsdialog.

<u>Mac:</u> Das Update erfolgt dadurch, dass man die neue Version von MediathekView in den Programmordner zieht, wodurch die alte ersetzt wird.

<u>Portable Version:</u> Das Update erfolgt wie oben unter dem Punkt "Windows" bzw. "Mac" beschrieben. Um die bisherigen Einstellungen verwenden zu können, muss man den Ordner "Einstellungen" vom alten MV-Programmordner (z.B. "MediathekView_10") in den neuen MV-Programmordner (z.B. "MediathekView_11") kopieren. Um MediathekView Portable zu starten, muss man unter Windows zuerst wieder die Startdatei "MediathekView__Portable.exe aus dem Ordner "Portable" in den MV-Programmordner ("MediathekView_11") kopieren.

## Deinstallation
Das Programm legt nur den Ordner ".mediathek3" in den "Eigenen Dateien" respektive im Home-Verzeichnis an und speichert darin alle Einstellungen. Es werden keine weiteren Änderungen am System vorgenommen. Wird dieser Einstellungsordner und der Programmordner (z.B. "MediathekView_10" im Falle von Windows bzw. MediathekView.app im Falle von OS X) gelöscht, ist das Programm wieder komplett entfernt.
Unter OS X ist der Ordner ".mediathek3" unsichtbar, er kann jedoch durch Eingabe (Kopieren) des folgenden Befehls im Programm Terminal (Programme/Dienstprogramme/Terminal) gelöscht werden: 

    rm -R ~/.mediathek3