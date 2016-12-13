## Status: Vorschlag
Diese Wiki-Seite ist im Status WIP (Work in Progress).

## Code-Stil
Es wird der [Google Java Style](https://google.github.io/styleguide/javaguide.html) genutzt. 

Warum der Google-Stil? Nun, er ist einer der wenigen Java-Styles, der nicht nur teilweise, sondern durchgängig (d.h. in ziemlich allen Belangen) definiert wurde. Daneben wurde er auf Lesbarkeit optimiert, und nicht auf althergebrachte Probleme. Tabs haben etwa den Vorteil, individuell einstellbar zu sein und brauchen weniger Platz. Das Problem bei Tabs entsteht aber letztlich bei der Ausrichtung (nicht Einrückung, sondern alles nach dem ersten Zeichen). Daneben ist das Argument, dass ein Tab nur ein Byte einnimmt, heutzutage nicht mehr sehr wesentlich.

Bleibt die Frage, warum mit zwei (2) Spaces eingerückt wird. Die Frage ist einfach zu beantworten: Wesentliche Elemente stehen untereinander.

```java
if (condition) {
  doThis();
} else {
  doThat();
}
```


### Einrückung und Klammern
Es wird der [Google Java Style](https://google.github.io/styleguide/javaguide.html) genutzt. Das heißt im Wesentlichen:
* Klammern auf gleicher Ebene.
* Einrückung: Zwei Spaces. Keine Tabs.
* Konstanten (`static final`) an den Anfang, in Großbuchstaben.
* `null` wird nicht genutzt.
* Imports werden alfabetisch sortiert. Ausnahme sind die Projekteigenen Klassen -- die stehen am Anfang.
* `else` ist zu vermeiden.
* Es sind nicht mehr als drei Einrückungsebenen zu nutzen (kein zu tiefes verschachteln von `if`/`for`/`while` etc.).

Folgende **Änderungen** sind vorzunehmen:
* Special Imports: Hier kommen die Projekteigenen Pakete hin.
* Zeilenlänge: Wird von 100 auf 140 Erweitert.

Zum Thema else: Oft kann man `else` vermeiden, indem man etwa mit `Preconditions` und/oder frühen `if`-Abfragen auf negativ-Bedingungen aus der Methode herausspringt. Der eigentliche Code steht dann wieder auf der Haupt-Einrückungsebene.


### Zeilenumbrüche / Leere Zeilen
Folgende leere Zeilen werden eingefügt:
* Vor einem `return`
  * Ausnahme: Es ist das einzige Statements eines Blockes (`{ return; }`).
* Vor einem `if` und nach der schließenden Klammer `}`.
* Genauso bei `for`, `catch` und `while`.
* Variablen oder ähnliche Statements können nach Bedarf durch Leerzeilen visuell gruppiert werden.


### Speichern und Ändern von Code
Alter Code wird im alten Stil belassen, um Pull-Requests und Commits auf das nötigste zu reduzieren.


### Pakete
* Neue Pakete werden unter `de.mediathekview` angelegt.
* `msearch`-Pakete unter `de.mediathekview.msearch`.
* `mserver`-Pakete unter `de.mediathekview.mserver`.
* etc.
* Das ist für das Logging und für das Veröffentlichen nach Maven von Bedeutung.

### Klassennamen
* Statt `HTMLDriver` schreibt man nach Google-Konvention `HtmlDriver`. Statt `ZDFConnector` entsprechend `ZdfConnector`.

### Exceptions
* Checked exceptions (`extends Exception`) werden nur mit Begründung genutzt. Ansonsten werden unchecked exceptions genutzt (`extends RuntimeException`). 

> Anmerkung Nicklas2751: 
> 
> Ich würde diesen Punk raus nehmen. Exceptions sind m.M ein wichtiges Instrument in Java um andere Klassen zur Fehlerbehandlung zu zwingen und nicht direkt die ganze Applikation durch eine RuntimeException zu beenden. Für den Anwender ist es z.B. angenehmer wenn er bei einem Fehler einen Hinweis bekommt statt, dass das Programm einfach abstürzt. Allgemein eher wenn eine Exception nötig ist dann bitte eine checked Exception die kann man behandlen und entsprechend einfach loggen oder dem User, wenn nötigt, einen Hinweis anzeigen. Und das Argument wegen java 8 und lambdass, lambdsas sind sehr mächtig aber auch eine gefahr für clean code m.M. nach sollten diese nur für kleine, einfache Aufgben eingesetzt werden und damit fällt auch das Argument weg, dass Exceptions funktionale Programmierung da das funktionale nur in geringen MAße genutzt werden sollte.
>
> Nicklas2751
>> Anmerkung Ben:
>> 
>> Natürlich dürfen hier unchecked Exceptions das Programm nicht beenden. Absoluter Konsens.
>> 
>> Ich würde hier einen Filter-Mechanismus vorschlagen, der etwa wie Interceptoren in JavaEE7 fungieren. Der Benutzer sollte in einer Statusleiste oder per Popup über einen unvorhergesehenen Fehler informiert werden.
>>
>> Checked Exceptions sollten da benutzt werden, wo man gut darauf reagieren KANN und wo es sinnvoll ist. Etwa, bei einer fehlenden Konfiguration (neue wird erstellt), ggf. HTTP-Timeouts (neuer Versuch, wobei bei Lambdas und `CompletableFuture` das wieder eine unchecked exception wäre). 
>> 
>> Bei anderen Dingen, die wir dann nicht mehr kontrollieren können, sollten Exceptions aber nicht die Methodensignatur "beschmutzen". Das führt zu unnützen `throws`-Ketten in der call-Hierarchie oder zu unsinnigen Catches (`log.debug("Fehler bekannt, aber kann man eh nichts machen.", e);`). Und das sind, wenn man einen solchen Interceptor verwendet, erfahrungsgemäß die meisten Situationen.
>> 
>> Pro-Tipp: Ein weiterer solcher Interceptor könnte auch die Fehler an uns reporten.
>>
>> Ben


* In einer Methode geworfene `RuntimeException`s werden nicht deklariert, nur dokumentiert per JavaDoc.
* Die Exceptions `RuntimeException`, `Error` und `Throwable` werden nicht gefangen, da sonst auch `OutOfMemory` etc. gefangen werden könnten. Legacy-Code ist gesondert zu kennzeichnen.
* Wird die Exception gefangen und weitergeworfen, muss als Parameter der neuen Exception auch die alte Exception mitgegeben werden. Ein "vergessen" der History ist nicht erlaubt.
* Wird die Exception nicht weitergeworfen, so ist ein Logging erforderlich (s.u.).
* Literatur:
 * <http://literatejava.com/exceptions/checked-exceptions-javas-biggest-mistake/>
 * <https://testing.googleblog.com/2009/09/checked-exceptions-i-love-you-but-you.html>

### Funktionale Programmierung mit Lambdas und co
Mit Java 8 sind Lambdas und co gekommen wodurch es möglich ist einige dinge zu verkürzen und zu beschleunigen. Diese Möglichkeit der funktionalen Entwicklung sollte auch für genau das genutzt werden. Beschleunigung und Verkürzung. Z.B. zum schnellen und kurzen sortieren einer Liste. Größere Aufgaben sollten nicht funktional umgesetzt werden da dies u.a. die Lesbarkeit drastisch verschlechter. Also kein aufruf von komplexen Methoden o.ä. innerhalb von Lambdas und co.

### `null` etc.
* Eine Methode gibt niemals `null` zurück. Ausnahmen sind alter Code.
* Besondere Fälle müssen mit `@Nullable` annotiert werden. Javadoc ist dazu erforderlich.
* Im Zweifel ist zu Prüfen, ob `Optional` oder eine eigene Klasse mit einem "leeren" Status besser geeignet ist.
* Gibt eine Methode eine `Collection` zurück, darf ebenfalls niemals `null` zurückgegeben werden. Bei keinen Ergebnissen gibt es eine leere Liste, bei Fehlern eine abgeleitete `RuntimeException`.
* Parameter sollten nicht `null`able sein. Ausnahmen werden gekennzeichnet.
* Jede Methode sollte etwa mit Google Guava o.ä. mittels `Preconditions.checkNotNull()` den Status einer Variable prüfen.
* Optional ist nicht `Serializable`. Als Feld kann es also mitunter nicht genutzt werden. Stattdessen sollten dann ggf. eigene Klassen verwendet werden.
* Literatur:
 * <https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained>
 * <https://dzone.com/articles/java-8-optional-avoid-null-and>


### Value-Objekte
* Lombok oder [Immutables](https://immutables.github.io/)?


### Sprache
Die Kommentarsprache ist Deutsch|Englisch **[TBD]**.


### Javadoc
* An jeder public-Methode steht Javadoc.
* An `@Override`-Methoden steht kein Javadoc. Auch kein IDE-Generiertes `@see` oder `inheritdoc`, und erst recht kein `non-javadoc`.
* Parameter werden beschrieben.
* `RuntimeException`s, die in genau **dieser** Methode geworfen werden, werden an Javadoc annotiert, aber nicht deklariert.


## Code-Analyse 

### Findbugs
Es werden Findbugs, [findbugs-contrib](http://fb-contrib.sourceforge.net/) und [Findbugs-Security](https://find-sec-bugs.github.io/) genutzt.
Es werden alle Analysen eingeschaltet, mit Ausnahmen von: 
* CRLF Injection

### PMD
* Es werden keine Controversial-Prüfungen eingeschaltet.

## Logging
* Wird eine Exception nicht weitergeworfen, muss sie geloggt werden.
* Ist **absolut** ausgeschlossen, dass der Block nicht erreicht wird, loggt man im Level Trace.
* Der Logger wird immer so definiert: `private static final Logger LOG = LoggerFactory.getLogger(Class.class);`.
* Das Logging-Framework ist slf4j, damit das Backend (log4j, logback, usw.) bei Bedarf gewechselt werden kann.

## Tests
Für jeden gelösten Issue sollte ein JUnit-Test existieren.