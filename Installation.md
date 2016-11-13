Eine ausführliche Anleitung zur Installation von MediathekView finden Sie unter <https://sourceforge.net/p/zdfmediathk/wiki/Anleitung/>. Hier soll eine überarbeitete Version entstehen.


***


# Vorraussetzungen - Java und JavaFX
Neben der eigentlichen Anwendung benötigt man zum ausführen von MediathekView (MV) eine aktuelle Version der Java-Laufzeitumgebung. Je nach Betriebssystem gibt es verschiedenen Wege um Java zu installieren.

## Linux
Java ist meist als Paket im Paketmanager der Distribution verfügbar. Neben der Java-Laufzeitumgebung opnejdk ist zusätzlich noch OpenJFX notwendig. 

Ubuntu/Debian:
```bash
apt install openjdk-8-jre openjfx
```

## Windows
Unter <https://java.com> stehen Installationspakete für Java zum Download bereit. Für Anwender ist die Standardversion von Java (JRE - Java Runtime Environment) ab Version 8 ausreichend.

## macOS / OSX
Unter <https://java.com> stehen Installationspakete für Java zum Download bereit. Für Anwender ist die Standardversion von Java (JRE - Java Runtime Environment) ab Version 8 ausreichend.

# Installation
## Linux
Wie Java ist MV oft über den Paketmanager der Distribution erhältlich.

## macOS/OSX ab 10.7.3
* Auswählen des Disk-Images mit der letzten Version von MV auf der Download-Seite
* Herrunterladen der *.dmg-Datei auf den Rechner
* Doppelklick auf die dmg-Datei um das Image zu öffnen
* Kopieren der MediathekView Anwendung in den Programme-Ordner auf der Festplatte
* Starten der Anwendung durch öffnen der Anwendung aus dem Programme-Ordner
** Aufgrund der Sicherheitseinstellungen von macOS kann es beim ersten start von MV zu einer Warung kommen. Um MV trotzdem zu staten, halten Sie die ctrl-Taste gedrückt während Sie auf das Programm klicken. Wählen Sie aus dem Menü "Öffnen" aus.
* Nach der Installation kann die *.dmg-Datei gelöscht werden

## Windows
* Auswählen des Disk-Images mit der letzten Version von MV auf der Download-Seite
* Herrunterladen der *.zip-Datei auf den Rechner
* Entpacken der zip-Datei an einer geeigneten Stelle, z.B. unter C:\Users\<Benutzername>\MediathekView\
* In der entpackten Ordnerstruktur befindet sich die Programmdatei MediathekView.exe
* Nach der Installation kann die *.zip-Datei gelöscht werden