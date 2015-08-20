### Probleme bei der Arbeit am Projekt
<br/>
Während der Arbeit an dem Projekt sind mehrere Probleme aufgetreten, wobei die meisten nicht signifikant schwierig zu lösen waren, weshalb hier nur die größten Probleme aufgelistet werden.<br/>
<br/>
**Problem mit der Asynchronität**<br/>
Bei der Arbeit an einer Funktion, die den aktuellen Zustand einer Bar abrufen sollte, ergab sich ein Problem mit der Asynchronität. In der Funktion wurden mehrere Datenbankaufrufe getätigt. Hierbei öffnet Javascript einerseits für den Aufruf der Funktion, andererseits auch für jeden Datenbankaufruf einen Thread. Diese Threads laufen parallel ab und in diesem Fall war der Thread der Funktion schneller als ein Datenbankaufruf beendet, was bedeutet, dass die Funktion nicht funktioniert.<br/>
Nach langem Rätseln und viel verlorener Zeit gab der Fund des Async-Moduls, dank eines Projektbetreuers, eine funktioniernde Lösung dieses Problems her.<br/>
Letztendlich wird die aktuell-Funktion nicht benutzt, allerdings wird das async-Modul ebenfalls bei anderen Funktionen, wie z.B. bei der Listenausgabe aller Bars, verwendet.<br/>
<br/>
**Keine klare Kenntnis über Unterschied Dienstnutzer/-anbieter**<br/>
Ein weiteres Problem stellte der Unterschied zwichen Dienstnutzer und Dienstanbieter dar. Dadurch, dass der Unterschied nicht genau bekannt war, wurden zuerst alle Funktionen komplett im Dienstanbieter implementiert, sodass im nachhinein nicht klar war, welche Funktionen der Dienstnutzer benötigt bzw. welche Funktion der Dienstnutzer selbst hat.<br/> 
Nach mehrfachem recherchieren und wiederholtem Anschauen der Workshops und Input Videos von Herrn Fischer, war dieses Problem gelöst und der Code musste stark abgeändert werden. Der Zeitaufwand an dieser Stelle war an entgegen der Vorstellungen der Gruppe.<br/>
<br/>
**Content-type Problem mit AJAX**<br/>
Beim implementieren der Funktion "Bar anlegen" des Dienstnutzers, musste der Content-type von application/x-www-form-urlencoded zu application/json geändert werden, damit der Dienstnutzer die verschickten JSON-Daten lesen kann. Dies führte allerdings zu einem Problem, da sich der Content-type trotz Angabe des Content-type=application/json Parameters nicht änderte. Die Ursache hierfür war AJAX, welches als Standard Content-type application/x-www-form-urlencoded eingespeichert hatte.<br/> 
Nach langem Suchen und viele Stunden später konnte der Fehler endlich gefunden werden und durch ajaxSetup behoben werden.<br/>
<br/>
<br/>
### Abwägungen
<br/>
**Trennung Barbesucher/-besitzer**<br/>
Anfangs war eine Trennung für User vorgesehen, nämlich zwischen Barbesitzern und Barbesuchern. Die Barbesitzer sollten, neben den Funktionen der Barbesucher, Bars hinzufügen und löschen, die Sitzplatzzahlen ändern, sowie die Daten der Bar bearbeiten können. Der Barbesucher hätte lediglich Bars suchen und deren Status abrufen können. Nach langer Überlegung ist das Team auf den Entschluss gekommen, diese Trennung nicht zu implementieren, da sie sehr zeitaufwändig wäre und durch eine einfache Abfrage, ob der jeweilige User das Recht hat, die Daten einer Bar zu ändern ein ähnlich akzeptables Ergebnis entsteht.<br/>
Ein Nachteil ist allerdings, dass nun jeder User Bars hinzufügen kann und in diesem Sinne den Service "missbrauchen" könnte, indem er Bars anlegt, die nicht existieren.<br/> 
Eine Lösung für die Zukunft zu diesem Problem wäre eine Valdidierung seitens des Benutzers, dass er tatsächlich Besitzer einer solchen Bar ist.<br/>
<br/>
**Login**<br/>
Bei einem Login stellte sich die Frage wie notwendig er ist. Wenn sich der Benutzer jedes mal einloggen müsste um sämtliche Funktionen nutzen zu können, spräche dies gegen die Benutzerfreundlichkeit. Aus diesem Grund hat sich die Gruppe dazu entschieden, einen Login einzubauen der nur dann gebraucht wird, wenn ein Benutzer eine Bar hinzufügen oder bearbeiten möchte.<br/> 
Der Nachteil der aktuellen Lösung befindet sich jedoch darin, dass sich der Benutzer jedes mal neu einloggen muss, sobald er die Seite aktualisiert oder auf eine andere Seite klickt.<br/>
Eine Lösung dieses Problems wäre nur mit Hilfe von Login-Sessions möglich, deren Implementierung viel Zeit in Anspruch nehmen würde. Da die Zeit allerdings knapp bemessen ist, wäre dies eine weitere Idee für die Zukunft, um den Webservice auszubauen.<br/>
<br/>
**Details einer Bar einzeln Löschen**<br/>
Ein weiterer Diskussionspunkt innerhalb der Gruppe war die Funktion zum Löschen einzelner Details einer Bar. Einerseits wäre sie nicht notwendig, da einzelne Daten ebenfalls mit der Funktion "Bar bearbeiten" gelöscht werden können, indem Eingabefelder freigelassen werden, andererseits wäre eine Implementierung dieser Funktion sinnvoll da möglicherweise nicht für jeden User direkt ersichtlich ist, dass einzelne Daten mit der Funktion "Bar bearbeiten" gelöscht werden können und somit die Benutzerfreundlichkeit zunimmt.<br/>
Die Entscheidung traf aus Zeitgründen auf die Lösung, eine solche Funktion nicht zusätzlich zu implementieren. <br/>
<br/>
**Suchergebnisse sortieren**<br/>
Ursprünglich sollten bei der Suche von Bars die Ergebnisse sortiert werden. Bars, die geöffnet haben und bei denen viele freie Sitzplätze vorhanden sind, sollten zuerst angezeigt werden, wobei Bars die geschlossen haben als letzte angezeigt werden sollten. Zusätzlich sollte eine farbige Markierung Auskunft eben darüber geben. Eine grüne Markierung sollte bedeuten, dass die Bar geöffnet und viele freie Sitzplätze zur Verfügung hat, eine gelbe Markierung, dass die Bar geöffnet und noch wenige freie Sitzplätze zur Verfügung hat und eine rote Markierung, dass die Bar geschlossen hat.<br/>
Die Implementierung dieser Funktion wäre keine Schwierigkeit, allerdings hat das Team durch vorher genannte Probleme sehr viel Zeit verloren, weshalb diese Sortierung aus Zeitgründen ausgespart wurde.<br/>
<br/>
**Restliche in der Ursprungsidee genannte Funktionen**<br/>
In der Urspurngsidee waren viele weitere Funktionen genannt, die das System benutzerfreundlich oder gar sinnvoll zur realen Anwendung machen würden, allerdings fehlte der Gruppe schlicht ergreifend die Zeit, oder teilweise die Kenntnis (GPS Check-In/-Out Funktion), um diese Funktionen zu implementieren. An erster Stelle stand, dass der Webservice eine Funktion hat, die dem Problemszenario und dessen Lösung möglichst nahe kommt. Sonstige Feinheiten wurden hinten angestellt.<br/>