# Öffnen des Dialogs
* Windows und Linux: Das Fenster mit den Einstellungen erreicht man im Menü unter _Datei_ -> _Einstellungen_ oder mit "F4".
* OS X: Menü _MediathekView_ -> _Einstellungen_ oder durch Drücken von "cmd+," (Command-Taste+Komma).

Im Folgenden wird nur eine Auswahl von Einstellungen beschrieben. Man beachte, dass zu vielen Einstellungen über den Hilfe-Button (HILFE oder Rettungsring-Symbol) direkt an der entsprechenden Stelle Erklärungen abgegeben werden.

# Einstellungen
## Allgemein

### Echtzeitsuche im Filter
Diese Option ermöglicht es, dass bei der Eingabe eines Zeichens in ein Filterfeld, die Suche sofort gestartet wird und nicht erst nach einem "Return". Wird die Filmliste zeitlich eingeschränkt (z.B. nur 10 Tage) reagiert die Suche flotter.

### nur die Filme der letzten Tage laden
Reduziert den Umfang der Filmliste auf die Zeitspanne von xx Tagen (z.B. 2 Tage), was auch Rechnern mit geringem Arbeitsspeicher ein flüssiges Arbeiten erlaubt. Natürlich können dann mit dieser Einstellung auch nur Sendungen der letzten xx Tage gefunden werden.

### Programmupdate
Damit kann das Programm überprüfen, ob es eine neue Version gibt. Dabei wird die Datei [prog-info.xml](http://zdfmediathk.sourceforge.net/prog-info.xml) heruntergeladen und die darin enthaltene Versionsnummer mit der des Programms verglichen. Unterscheiden sich diese Nummern, wird das mit der URL zum Download der neuen Version angezeigt. Es werden dabei keine Daten (Seriennummer oder ähnliches) übertragen. Das Programm wird auch nicht automatisch aktualisiert. Ist diese Funktion eingeschaltet, wird die Überprüfung einmal täglich beim ersten Start durchgeführt.

##Erweitert
### User-Agent
Diese Zeichenkette wird beim Download der Filme mitübertragen. Jeder Webbrowser schickt seinen Browsernamen mit, wenn er Webseiten lädt. Dieser Name kann hier verändert werden. Bestimmte Webseiten liefern keine Informationen, wenn der Name fehlt. In der "Auto-Einstellung" wird der Programmname und die Programmversion verwendet, es kann aber auch ein eigener Name angegeben werden oder leer bleiben.

### Webbrowser zum Öffnen von URLs
Wenn das Programm versucht, eine URL mit dem Webbrowser zu öffnen und die Standardanwendung nicht startet, kann man damit ein Programm (z.B. Firefox, InternetExplorer, Safari) auswählen, mit dem URLs geöffnet werden sollen.

# Filmliste
## Filmliste laden
### Filmliste nur manuell laden
Die Filmliste wird nicht mehr automatisch beim Programmstart (default) geladen, sondern wird nur noch manuell über den Button "Neue Filmliste laden" geladen. Dabei wird ein Dialog angezeigt, welcher es ermöglicht, aus einer Auswahl eine URL (oder Datei) zum Laden der Filmliste anzugeben. Über dieses Fenster können bei Bedarf auch archivierte (alte) Filmlisten von [diesem Server](http://92.51.131.172/archiv/) geladen werden.

# Aufzeichnen und Abspielen
## Datei- und Pfadnamen
### Eigene Einstellungen
Die Ersetzungstabelle erlaubt es, benutzerdefiniert spezifische Zeichen zu ersetzen, z.B. Leerschläge durch Unterstriche (" " -> "_") oder typographische durch gerade Anführungszeichen („ -> "). Viele potenziell unerwünschte Zeichen können jedoch auch automatisch durch die Option "nur ASCII-Zeichen verwenden" ersetzt, z.B. Umlaute ("ö" -> "oe").
Achtung: Unter OS X und Linux muss die Ersetzungstabelle eingeschaltet sein (d.h. es dürfen keine Leerzeichen erlaubt werden), damit das Hilfsprogramm FFmpeg (Avconv) keine fehlerhaften Downloads bei SRF- und gewissen WDR-Rockpalast-Sendungen ausgibt.

## Download

### Benachrichtigung anzeigen
Damit erfolgt eine Meldung, dass ein Download erfolgreich oder fehlerhaft abgeschlossen wurde.

### Downloads gleichzeitig laden
Damit kann festgelegt werden, wie viele Downloads gleichzeitig laufen können. Als festgelegte Obergrenze werden maximal zwei Downloads pro Server gestartet. Wird die maximale Anzahl auf einen Wert größer zwei gesetzt, werden die Downloads so gestartet, dass nie mehr als 2 Downloads pro Server laufen.

### Downloadgeschwindigkeit begrenzen
Diese Option ist unter Umständen hilfreich, wenn eine schnelle Verbindung (möglicherweise durch den Provider oder Website-Server (z.B. ARTE)) übermässig gedrosselt wird. Eine selbst auferlegte Begrenzung z.B. auf 500 kByte/s würde also potenziell verhindern, dass von anderswo stärker gedrosselt wird (z.B. auf unter 100 kByte/s). Der eingestellte Wert gilt pro Download, ist als keine Summenwert für alle Downloads zusammen. Der Default-Wert von MeditathekView für diese Einstellung ist "aus".

## Set bearbeiten
### Zielpfad
Hier kann das Standard-Download-Verzeichnis geändert werden. 