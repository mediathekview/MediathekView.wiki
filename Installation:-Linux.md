# Installation

Die erste Anlaufstelle sollte die Paketverwaltung/Installationswerkzeuge der Distribution sein. Das ist der einfachste Weg, dabei werden alle benötigten Programme automatisch mitinstalliert. Wenn die aktuelle Version von MediathekView nicht in den Paketquellen enthalten ist, kann auch versucht werden, diese über Backports zu beziehen. Es ist auch möglich, das Programm manuell zu installieren (was sich im Wesentlichen auf das Entpacken eines Zip-Paketes beschränkt).

Backports
* https://help.ubuntu.com/community/UbuntuBackports
* https://wiki.ubuntu.com/UbuntuBackports
* https://backports.debian.org

Allgemeine Infos
* https://wiki.ubuntuusers.de/Paketquellen

Pinning für Debian, Ubuntu und alle anderen Debian basierten Distributionen
separate Wiki-Seite



## Installation über die Paketverwaltung

Für die verschiedenen Linuxdistributionen gibt es in der Regel ein vorgefertigtes Paket von MediathekView. Es werden bei der Installation wie gewohnt automatisch alle erforderlichen Abhängigkeiten an den richtigen Ort installiert:

### Debian, Ubuntu, Linux Mint (deb)

Bei auf Debian basierenden Distributionen (wie z.B. Ubuntu) kann man MediathekView so installieren:
```
apt-get install mediathekview
```
oder
```
aptitude install mediathekview
```

Auch eine grafische Installation mit Synaptic, dem Softwarecenter oder PackageKit ist möglich.

Benutzern von Debians Stable- oder Ubuntus LTS-Version, die gerne die neuste Version von MediathekView auf ihrem System installieren möchten, sei der Artikel zum Thema Pinning oder die manuelle Installation empfohlen.

### Red Hat, Fedora, OpenSuse (rpm)

Sofern ein Paket vorhanden ist, lässt es sich mit
```
yum install mediathekview
```
installieren. Bitte einen Fehlerbericht verfassen und auf das Debianpaket verweisen, falls es noch kein aktuelles Paket geben sollte.

### Arch Linux

Für Arch Linux wird ein Paket im Arch User Repository (AUR) bereitgestellt:
* <https://aur.archlinux.org/packages/mediathek/>


## Manuelle Installation

Da die Programmversion in der Paketverwaltung nicht immer aktuell ist, kommt man so zu der neuesten Version. Als erstes muss die Zip-Datei heruntergeladen und in einem beliebigen Ordner (z.B. "mv") im Home-Verzeichnis entpackt werden.

### Mint 18

Es müssen noch folgende Pakete nachinstalliert werden: vlc, ffmpeg, flvstreamer und openjfx.

MediathekView kann durch einen Doppelklick auf `MediathekView__Linux.sh` gestartet werden.

Einen Menüpunkt kann man sich so anlegen:

* rechte Maus auf _Menü_ -> _Einrichten_
* auf _Die Menübearbeitung öffnen_ klicken und z.B. das Menü _Multimedia_ auswählen und dann mit _new Item_ einen neuen Eintrag anlegen
* als "Name" z.B. _MediathekView_ und als Command die Startdatei `MediathekView__Linux.sh` im Programmordner auswählen. Mit einem Klick aufs Icon kann auch das ausgewählt werden (im Programmordner -> Infos liegen Icons).

Mit einem Klick der rechten Maus auf den neuen Menüpunkt und dann zum Schreibtisch hinzufügen kann man auch einen Startbutton auf dem Desktop anlegen.


### Ubuntu 14.04

Zuerst muss Oracle Java installiert werden, dazu in einem Terminal:
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

damit dann das Installierte Java8 auswählen:
```
sudo update-alternatives --config java
```

Es müssen noch folgende Pakete nachinstalliert werden: vlc, flvstreamer und libav-tools. Das geht am besten mit dem Tool: synaptic oder im Terminal mit:
```
sudo apt-get install vlc flvstreamer libav-tools
```
MediathekView kann durch einen Doppelklick auf `MediathekView__Linux.sh` gestartet werden (dafür muss im Dateimanager zuerst eingestellt werden: _Einstellungen_ -> _Verhalten_ -> _Ausführbare Textdateien_ Jedes Mal nachfragen").

Beim ersten Start muss für ffmpeg /usr/bin/avconv ausgewählt werden.

Einen Menüpunkt kann man sich so anlegen:
Mit gedit eine Datei mit folgendem Inhalt im Programmordner anlegen (z.B. mv.desktop):

```
[Desktop Entry]
Name=MV
GenericName=MediathekView
Exec=/home/BENUTZERNAME/PROGRAMMORDNER/MediathekView__Linux.sh
Icon=/home/BENUTZERNAME/PROGRAMMORDNER/Info/MediathekView.png
Terminal=false
Type=Application
StartupNotify=false
Categories=AudioVideo;Player;
OnlyShowIn=GNOME;XFCE;
MimeType=video/mpeg;audio/mpeg;
```

Mit einem Rechtsklick auf die Datei: _Eigenschaften_ -> _Zugriffsrechte_ -> _Ausführen_ ausführbar machen.
Man kann dann das Programm mit einem Doppelklick darauf starten. Die Startdatei kann man auch mit der Maus in den Starter ziehen. Damit hat man einen Starter angelegt.


### Ubuntu 16.04

Es müssen noch folgende Pakete nachinstalliert werden: default-jre, openjfx, vlc, flvstreamer und ffmpeg. Das geht am besten mit dem Tool: synaptic oder im Terminal mit:
```
sudo apt-get install default-jre openjfx vlc flvstreamer ffmpeg
```
MediathekView kann durch einen Doppelklick auf `MediathekView__Linux.sh` gestartet werden (dafür muss im Dateimanager zuerst eingestellt werden: _Einstellungen_ -> _Verhalten_ -> _Ausführbare Textdateien_: Jedes Mal nachfragen").

Einen Menüpunkt kann man sich so anlegen:
Mit gedit eine Datei mit folgendem Inhalt im Programmordner anlegen (z.B. mv.desktop):

```
[Desktop Entry]
Name=MV
GenericName=MediathekView
Exec=/home/BENUTZERNAME/PROGRAMMORDNER/MediathekView__Linux.sh
Icon=/home/BENUTZERNAME/PROGRAMMORDNER/Info/MediathekView.png
Terminal=false
Type=Application
StartupNotify=false
Categories=AudioVideo;Player;
OnlyShowIn=GNOME;XFCE;
MimeType=video/mpeg;audio/mpeg;
```

Mit einem Rechtsklick auf die Datei: _Eigenschaften_ -> _Zugriffsrechte_ -> _Ausführen_ ausführbar machen.
Man kann dann das Programm mit einem Doppelklick darauf starten. Die Startdatei kann man auch mit der Maus in den Starter ziehen. Damit hat man einen Starter angelegt.


### Kubuntu 15.04

Damit die fehlenden Pakete installiert werden können, sollte zuerst das Programm Muon Paketverwaltung installiert werden. Damit werden dann die fehlenden Pakete nachinstalliert: openjdk-8-jre, openjfx, vlc, flvstreamer und libav-tools.

Im Terminal kann dann Java 8 als aktuelle Java-Version ausgewählt werden:
```
sudo update-alternatives --config java
```

Beim ersten Programmstart muss für ffmpeg die Datei `/usr/bin/avconv` ausgewählt werden. MediathekView kann durch einen Klick auf `MediathekView__Linux.sh` gestartet werden.

Einen Menüpunkt kann man sich so anlegen:

* rechte Maus aufs Menü -> _Menüeinträge bearbeiten_ oder _Anwendungen bearbeiten_
* z.B. das Menü Multimedia auswählen und dann mit neues Element einen neuen Eintrag anlegen
* als "Name" z.B. _MediathekView_ und als Command die Startdatei `MediathekView__Linux.sh` im Programmordner auswählen. Mit einem Klick aufs Icon kann auch das ausgewählt werden (im Programmordner -> Infos liegen Icons).

Mit einem Klick der rechten Maus auf den neuen Menüpunkt und dann zur Arbeitsfläche hinzufügen oder einfach mit der Maus auf den Desktop ziehen, kann man auch einen Startbutton auf dem Desktop anlegen.

### Kubuntu 16.04

Zum Installieren von Paketen wird am besten synaptic verwendet.
Diese fehlenden Pakete müssen nachinstalliert werden: openjfx, vlc, flvstreamer und ffmpeg.

MediathekView kann durch einen Klick auf MediathekView__Linux.sh gestartet werden.

Einen Menüpunkt kann man sich so anlegen:

* rechte Maus aufs _Menü_ -> _Anwendungen bearbeiten_
* z.B. das Memü Multimedia auswählen und dann mit neues Element einen neuen Eintrag anlegen
* als "Name" z.B. _MediathekView_ und als Command die Startdatei `MediathekView__Linux.sh` im Programmordner auswählen. Mit einem Klick aufs Icon kann auch das ausgewählt werden (im Programmordner -> Infos liegen Icons).

Mit einem Klick der rechten Maus auf den neuen Menüpunkt und dann zur Arbeitsfläche hinzufügen oder einfach mit der Maus auf den Desktop ziehen, kann man auch einen Startbutton auf dem Desktop anlegen.


### Debian 8 (Gnome)

Zuerst muss openjfx und Java 8 installiert werden (als root):
```
echo "deb http://http.debian.net/debian jessie-backports main" >> /etc/apt/sources.list
apt-get update
apt-get -t jessie-backports install openjdk-8-jre openjfx
```
Java 8 dann mit
```
update-alternatives --config java
```
auswählen.

Folgende Pakete müssen dann noch nachinstalliert werden: VLC, flvstreamer, ffmpeg.

MediathekView kann durch einen Doppelklick auf `MediathekView__Linux.sh` gestartet werden (dafür muss im Dateimanager zuerst eingestellt werden: _Einstellungen_ -> _Verhalten_ -> _Ausführbare Textdateien_: Jedes Mal nachfragen).

Zum Anlegen eines Starters eine ".desktop" Datei (z.B. mv.desktop) im Ordner (im Benutzerverzeichnis): `~/.local/share/applications` anlegen, diese Datei einmal doppelklicken und als vertrauenswürdig markieren. Mit einem Klick aufs Icon kann auch das ausgewählt werden (im Programmordner -> Infos liegen Icons).

```
[Desktop Entry]
Name=MV
GenericName=MediathekView
Exec=/home/BENUTZERNAME/PROGRAMMORDNER/MediathekView__Linux.sh
Icon=/home/BENUTZERNAME/PROGRAMMORDNER/info/MediathekView.png
Terminal=false
Type=Application
StartupNotify=false
Categories=AudioVideo;Player;
OnlyShowIn=GNOME;XFCE;
MimeType=video/mpeg;audio/mpeg;
```

### OpenSuse Leap 42.1 (KDE)

Zuerst sollten die Codecs nachinstalliert werden (es fehlen sonst die benötigten Pakete!):
opensuse-community.org

Dann die Pakete: vlc, vlc-codec, flvstreamer und ffmpeg nachinstallieren.

Java muss von Oracle kommen (oder man installiert openjfx): java_1_8_0_sun
und dann aktivieren mit:
```
update-alternatives --config java
```

MediathekView kann durch einen Klick auf MediathekView__Linux.sh gestartet werden.

Einen Menüpunkt kann man sich so anlegen:

* rechte Maus aufs Menü->Menüeinträge bearbeiten
* z.B. das Memü Multimedia auswählen und dann mit neues Element einen neuen Eintrag anlegen
* als "Name" z.B. MediathekView und als Command die Startdatei MediathekView__Linux.sh im Programmordner auswählen. Mit einem Klick aufs Icon kann auch das ausgewählt werden (im Programmordner -> Infos liegen Icons).

Mit einem Klick der rechten Maus auf den neuen Menüpunkt und dann zur Arbeitsfläche hinzufügen kann man auch einen Startbutton auf dem Desktop anlegen.


### Raspbian (06.2015)

(noch für Programmversion 11)
Es müssen noch folgende Pakete nachinstalliert werden: vlc, flvstreamer und ffmpeg. Zum Download des Programms von http://sourceforge.net/projects/zdfmediathk wird noch ein Browser, z.B. chromium, benötigt. Die Installation kann in der Konsole mit dem Befehl erfolgen:

```
sudo apt-get update
sudo apt-get install vlc ffmpeg flvstreamer chromium
```

MediathekView kann durch einen Doppelklick auf MediathekView__Linux.sh (und dann "Ausführen" auswählen) gestartet werden.

Einen Starter auf dem Desktop kann man sich so anlegen:
Rechte Maus auf dem Desktop -> Neu -> Leere Datei und als Namen dann z.B. "mv.desktop" eingeben. Dann die Datei mit der rechten Maus -> TextEditor öffnen und Folgendes eingeben:

```
[Desktop Entry]
Encoding=UTF-8
Type=Application
Name=Mediathek
Name[de_DE]=Mediathek
Icon=/home/pi/PFAD_ZUM_PROGRAMM/Info/MediathekView.svg
Exec=/home/pi/PFAD_ZUM_PROGRAMM/MediathekView__Linux.sh
Comment[de_DE]=MediathekView
StartupNotify=true
```

(PFAD_ZUM_PROGRAMM mit dem eigenen Pfad abändern!)

Man kann dann das Programm mit einem Doppelklick darauf starten.


# Deinstallation

Wurde das Programm über die Paketverwaltung installiert, kann es auch darüber wieder deinstalliert werden. Das Programm selbst legt nur den Ordner ".mediathek3" im Home-Verzeichnis an und speichert darin alle Einstellungen. (Standardmäßig sind unter Linux Ordner mit führendem Punkt unsichtbar, das kann aber in den Einstellungen des Dateimanagers geändert werden.) Es werden keine weiteren Änderungen am System vorgenommen. Wird dieser Einstellungsordner (und bei manueller Installation der Programmordner) gelöscht, ist das Programm wieder komplett entfernt.