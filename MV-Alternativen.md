Diese Seite beschreibt Alternativen zum Download einer Sendung, wenn MediathekView (MV) eine ältere oder eine von den Sendern nicht am üblichen Ort einsortierte Sendung nicht in der Filmliste aufführt.

# JDownloader 2 (JD2)
Für dieses Programm braucht man kein Hintergrundwissen. [JDownloader 2](http://jdownloader.org/download/offline) funktioniert bei einigen Sender-Mediatheken, bei anderen nicht. Wie MediathekView muss dieses Programm stets wieder Anpassungen vornehmen, wenn sich die Website eines Senders ändert.

<u>Grundprinzip</u>  
Man öffnet zuerst das Programm. Dann steuert man mit dem Webbrowser die Webseite der gewünschten Sendung an und kopiert dort die URL in der Adressleiste des Browsers. JDownloader 2 beginnt die Seite sofort zu analysieren und bietet bald eine Liste mit dem Video zur Sendung (in unterschiedlicher Auflösung/Qualität) an. Ein Rechtsklick auf den gewünschten Listeneintrag ermöglicht den Download.

Bei Fragen und Problemen ist das JD-Forum die richtige Anlaufstelle. Im MV-Forum werden <u>keine</u> Fragen zu JD2 beantwortet.

# Firefox-Erweiterung "Video DownloadHelper"
Für die Benutzung des Firefox-Addons [Video DownloadHelper](http://www.downloadhelper.net/howto.php) braucht man kein Hintergrundwissen. Man installiert zuerst den Webbrowser [Firefox](https://addons.mozilla.org/de/firefox/addon/video-downloadhelper) und öffnet anschliessend mit Firefox diese [Seite](https://addons.mozilla.org/de/firefox/addon/video-downloadhelper/), um das besagte Addon zu installieren.

<u>Grundprinzip</u>  
Man steuert mit dem Webbrowser Firefox die Webseite der gewünschten Sendung an und wählt – falls möglich – die gewünschte Auflösung und Sprachversion des Videos aus (z.B. bei arte) . Der Video DownloadHelper bietet danach das Video zum Download an.

Bei Fragen und Problemen ist die [DownloadHelper-Website](http://www.downloadhelper.net/howto.php) die richtige Anlaufstelle.

# Firefox mit Entwicklerwerkzeugen
Diese Methode eignet sich nur für Leute mit spezifischem Wissen in Webentwicklung und bei Video-Kenndaten. Sie basiert auf Handarbeit, braucht eine gewisse Ausdauer, funktioniert universeller und führt dafür aber fast immer zum Ziel.

<u>Grundprinzip</u>  
Mit dem Webbrowser Firefox steuert man die Webseite der gewünschten Sendung an, wartet allerdings mit dem Abspielen des Videos noch zu. Mithilfe der Webentwicklerwerkzeugen von Firefox startet man nun die Netzwerkanalyse und lässt anschliessend das Video abspielen. In der Folge wird der beim Aufrufen (Abspielen) eines Videos stattfindende Netzwerkverkehr aufgezeichnet. Daraus lässt sich früher oder später auch die gewünschte Video-URL finden. Nun öffnet man einen weiteren Tab im Browser und fügt die kopierte Video-URL in die Adressleiste ein. Ein Rechtsklick auf das im Browser geladene Video (oder auch ausserhalb davon) erlaubt das Speichern des Videos.

<a href="http://sourceforge.net/p/zdfmediathk/wiki/MV-Alternativen/attachment/FF_Entwickler_ARD_Video-URL.png"><img src="http://sourceforge.net/p/zdfmediathk/wiki/MV-Alternativen/attachment/FF_Entwickler_ARD_Video-URL_th.jpg"/></a>

Das Vorgehen ist beim jedem Sender anders. Wenn man die Seite (meistens ein xml-File) mit den Video-URLs gefunden hat, sollte man nach einem Link für die Web-Version suchen (nicht HBBTV oder anderes). Geeignete URLs sind solche vom Stil "http://…mp4" (nicht rtmp://…mp4). Für die Auswahl der gewünschten Qualität richtet man sich am besten nach der angegebenen Auflösung (im obigen Beispiel wurde die URL für das Video in 960x544-Auflösung gewählt).

<u>Weitere Hinweise</u>  
Gewisse Mediatheken (z.B. ARD) erlauben es die Video-Wiedergabe von Flash auf HTML5 umzuschalten. Im besten Fall wird dann die Video-URL direkt in der Konsole der Entwicklerwerkzeuge sichtbar. Der Debugger ermöglicht den Blick auf den Quellcode der einzelnen Dateien. Oftmals hat man bei mobilen Seiten komprimierte Javascript-Dateien die unlesbar sind. Hier hilft meistens der Webdienst [jsbeautifier](http://jsbeautifier.org). Noch einfacher macht man den JavaScript-Code direkt in den Entwicklerwerkzeugen mit Hilfe des Firefox-Add-ons [Javascript Deminifier](https://addons.mozilla.org/en-US/firefox/addon/javascript-deminifier) lesbarer. 

Fragen zum Suchen von Video-URLs mit dieser Methode werden im MV-Forum <u>nicht</u> beantwortet, da diese mit dem Programm MediathekView nichts zu tun haben.

# Weitere Tools

Analoge Funktionen wie die Firefox Entwicklerwerkzeuge decken die Firefox-Add-ons [Firebug](http://getfirebug.com) und [HttpFox](https://code.google.com/p/httpfox/) ab.
Wem die Firefox Entwicklerwerkzeuge zu unübersichtlich sind, kann unter Windows das kostenlose Programm [Fiddler](http://www.telerik.com/download/fiddler) verwenden. 
Für die Befehslzeile gibt es [youtube-dl](http://rg3.github.io/youtube-dl/).