Im Reiter _Abos_ werden Sendereihen und Serien abonniert

#Erstellen eines Abos
Abos sind für halbautomatisiertes Herunterladen von Sendereihen und Serien gedacht. In Abos werden Suchkriterien gespeichert, und zwar für Sendungen, die erst später in der Filmliste auftauchen werden.

Abos können auf 2. Varianten angelegt werden:
1. im Tab "Filme" per Rechtsklick (Kontextmenü) auf einen Eintrag in der Filmliste oder
2. über das Menü "Abos", wobei man sich im Tab "Abos" befinden muss und sämtlichen Inhalt (Abokriterien) selbst festlegen muss.

Bei Variante 1 stehen im Kontextmenü stehen drei Optionen offen:
a. Abo mit Sender und Thema anlegen
b. Abo mit Sender und Thema und Titel anlegen
c. Abo aus Filter anlegen

Die Abofelder beziehen sich auf die Spalten der Filmliste bzw. auf die aktuelle Filterauswahl:
* Sender
* Thema (Gruppenbezeichnungen, die von den Sendern selbst stammen)
* Titel (ist meistens variabel)

Abofelder ohne Inhalt werden bei der Suche nicht berücksichtigt; der Inhalt dieser Spalten in der Filmliste kann beliebig sein. Die Option a ist die Standardvariante für Sendereihen bei z.B. ARD und ZDF. Wenn das Feld _Titel_ auch einen Inhalt hätte, dann würde nur die Sendung, die dazu passt, gefunden werden. Wenn man das Feld _Sender_ leer lässt, kann man senderübergreifend suchen, muss dann aber mit einer großen Trefferzahl rechnen. Dem könnte man aber begegnen mit einem [Regex](#reguläre-ausdrücke-verwenden)-String im Feld _Titel_.

Bei Sendereihen-Folgen muss man bei ARTE und 3Sat meistens das Feld "Titel" in das Abo einbeziehen. Serienteile sind oft wie folgt durchnummeriert: (1/5), (2/5) ...

Im Abofenster wird folglich das Feld _Titel_ editiert: Wenn man bei nummerierten Folgen den Klammerausdruck entfernt, so dass nur der nackte Titel übrig bleibt, dann werden alle 5 Teile gefunden.

#Abos anpassen oder ausschalten sowie Herunterladen von abonnierten Sendungen
Nachdem ein Abo angelegt wurde, ist im Tab "Abos" ein Eintrag für das eben erstellte Abo ersichtlich. Von hier aus lässt sich ein Abo auch nachträglich editieren (z.B. anderer Zielordner, Suchkriterien anpassen), und zwar per Doppelklick auf den Eintrag in der Aboliste oder per Rechtsklick. (Ein anderer Zielordner wird aber nur benutzt, wenn im zugehörigen Set unter "Speicherziel" die Option "Unterordner mit Thema anlegen" (Checkbox) nicht deaktiviert wurde!)

Nach dem Einrichten eines Abos werden alle neuen Sendungen, die von den Suchkriterien eines Abos erfasst werden, in die Download-Liste (Tab "Downloads") eingetragen. Von dort können die Downloads gestartet werden; es erfolgt also kein automatischer Download. In den Programmeinstellungen (Menü: "Datei -> Einstellungen" bzw. unter OS X MediathekView -> Einstellungen…) kann jedoch unter "Einstellungen -> Erweitert" festgelegt werden, dass beim Neuladen der Filmliste der Download der Abos automatisch gestartet wird.

Abos können "ein-" und "ausgeschaltet" werden (erster und zweiter Button in der Toolbar) und auch gelöscht werden. "Ausgeschaltete Abos" werden beim Suchen nach anstehenden Downloads nicht berücksichtigt.

## Reguläre Ausdrücke verwenden
Reguläre Ausdrücke (Regex oder RegExp) sind vorgesehen für den Einsatz in Abos; für eine einzelne Suche in der Filmliste wird man sie eher selten verwenden. Zur Anlage von Abos geht MediathekView davon aus, dass sich bereits eine der Sendungen, die abonniert werden sollen, in der Filmliste befindet. Ist dies nicht der Fall, kann man ein bestehendes Abo so modifizieren, dass eine künftig erstmals in der Filmliste erscheinende Sendung gefunden werden kann.
In den Suchfeldern "Titel" und "Thema oder Titel" kann auch mit regulären Ausdrücken (Regex) gesucht werden. Dazu den regulären Ausdruck hinter ein #: schreiben. Der reguläre Ausdruck wird automatisch vorne und hinten geankert (d.h. er wird implizit mit ^ und $ eingefasst).
Die Suche mit Klartext und mit Regex ist case-insensitive.

###Einschliessendes Regex
    #:.*Rätsel.*
Damit werden alle Filme gefunden, die "Rätsel" im entsprechenden Feld enthalten.
Für diese Suche ist in der Regel kein regex erforderlich. Eine Klartexteingabe im Suchfeld reicht aus. Oft genügt die Eingabe von Teilen des Suchbegriffs oder auch nur bestimmter Zeichenkombinationen, die im zu durchsuchenden Feld enthalten sein müssen.

###Ausschliessendes Regex mit oder-Verknüpfung
Thema "Tatort" und Titel: 
```
#:(?!.*(Vorschau|BRISANT)).*
```
Damit werden alle Filme mit Thema "Tatort", die im Titel nicht "Vorschau" oder "BRISANT" enthalten, gefunden.

###Kombiniertes Regex für Titel
    #:Sendung mit der Maus vom (?!.*\(mit).*
Damit werden alle Filme gefunden, die im Titel mit 'Sendung mit der Maus vom' beginnen, aber **nicht** '(mit' enthalten. Ganze Sendungen mit Gebärdensprache kann man auf diese Weise ausschliessen, denn die tauchen in der Liste z.B. so auf: "Sendung mit der Maus vom 17.02.2013 (mit ...", während die normale Sendung ohne den "(mit ..." Teil im Titel ist.

Vorgehensweise:
1. In der Filmliste den Sender und das Thema auswählen.
2. Ein geeignetes Regex-Muster aus der Anleitung in das Feld "Titel" der Filmliste kopieren.
3. Das Regex solange modifizieren, bis das Ergebnis in der Filmliste den Erwartungen entspricht. (rot = Syntax fehlerhaft, blau = Syntax OK)
4. Rechtsklick auf einen Eintrag in der Filmliste, und den Kontextmenü-Befehl _Abo_ -> _Abo aus Filter anlegen_ auswählen.

###Fazit:
Die Suche nach bestimmten Sendungen ist zwar kein Glücksspiel, aber keineswegs fehlerfrei. Manchmal werden in den Sendern Gruppen neu zusammengestellt, was heute im Thema "Sonntagsfilm" war, kann eine Woche später im Thema "Herzkino" sein. Bei ARTE z.B. kann man direkt erkennen, wann ein Sachbearbeiter in Urlaub war: Da laufen dann 2 Serienteile ohne Nummer, und beim 3. Teil ist dann die Nummer plötzlich wieder da. Auch Tippfehler, auf die ein Abo nicht reagieren kann, sind in den Sendern schon vorgekommen. Wenn man eine Sendung in der Filmliste vermisst, empfiehlt es sich, direkt in der Sendermediathek nachzusehen, ob es diese Sendung dort gibt, und dann exakt nach dem dort verwendeten Titel in der Filmliste zu suchen. Das hat schon öfter zum Erfolg geführt.