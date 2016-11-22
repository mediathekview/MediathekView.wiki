Diese Seite soll erläutern, wie man als Benutzer von Debian-basierten Distributionen neuere Versionen von MediathekView installieren kann, selbst wenn diese für die jeweilige Version nicht zur Verfügung stehen. Dies ist insbesondere für Debian Stable oder Ubuntus LTS-Versionen interessant. Allen anderen wird empfohlen das gesamte System auf die neuste Version zu aktualisieren.

Wenn man stabile LTS-Versionen wie z.B. Ubuntu 14.04 schätzt, jedoch gerne immer die aktuellste MediathekView-Version haben möchte, geht man wie folgt vor: 

Im Folgenden wird als Beispiel immer Ubuntu 14.04 als Ausgangssystem verwendet. Bitte für die jeweilige stabile Version anpassen oder im Forum nachfragen.

Den Standard festlegen
----------------------

Wichtig ist, dass man bei Upgrades das Installieren ungewollter Software vermeidet. Dazu editiert man die Datei /etc/apt/apt.conf und fügt folgende Zeile hinzu:

    APT::Default-Release "trusty";

Der Codename ändert sich in Abhängigkeit von der jeweiligen stabilen Version. Für Debian Wheezy wäre es dann folgerichtig: 

    APT::Default-Release "wheezy";

Quellen freischalten
--------------------

Mit einem Editor die Datei /etc/apt/sources.list öffnen und bearbeiten. Dazu sind wieder Root-Rechte erforderlich.

   sudo vim /etc/apt/sources.list


Hier muss die Quelle derjenigen Version eingetragen werden, von welcher die neue Ausgabe von MediathekView installiert werden soll, z.B.:

    deb http://archive.ubuntu.com/ubuntu utopic main universe 

oder für Debian:

    deb http://ftp.de.debian.org/debian testing main 

Installieren
------------

    apt-get install -t utopic mediathekview

oder für Debian:

    apt-get install -t testing mediathekview