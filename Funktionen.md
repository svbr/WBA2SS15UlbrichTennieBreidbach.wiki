**Funktionen im Detail**<br/>
<br/>
**Bei der detaillierten Beschreibung der Funktionen gehen wir davon aus, dass auf der Home-Seite gestartet wird !**<br/>
<br/>
**Bar anlegen**<br/>
Die Funktion Bar anlegen fügt der Datenbank eine neue Bar hinzu. Um die Funktion zu nutzen, klickt der User im Header auf "Add". Nun wird er weitergeleitet auf /add. Hier findet der User nun auf der rechten Seite mehrere Eingabefelder. In diese Felder sind der Name, die Adresse, die Stadt, der Bartyp und die sonstigen Gegebenheiten der Bar einzutragen. Im Anschluss klickt der User auf den "Add"-Button. Jetzt liest der Dienstnutzer die Daten aus den Eingabefeldern ein und übergibt sie an den Dienstanbieter. Dieser speichert die neuen Daten widerum in der Datenbank. Als Nächstes wird die Seite über AJAX so verändert, dass nun auf der rechten Seite der Webpage andere Eingabefelder zu sehen sind, nämlich für die Öffnungszeiten, Sitzplatzzahlen, usw.. Hat der User auch diese Daten eingegeben, klickt er erneut auf den "Add"-Button und die Daten werden wieder mit Hilfe des Dienstnutzers an den Dienstgeber weitergeleitet, welcher die Daten in der Datenbank einspeichert. Die Bar ist nun vollständig angelegt.<br/>
<br/>
**Filterfunktion**<br/>
Die Filterfunktion stellte für uns kein Problem da. Dadurch, dass innerhalb eines Datensatzes einer Bar sämtliche Informationen eingespeichert werden und diese auch wieder abgerufen werden können, ist es möglich die Datenbank nach eben diesen gewollt gefilterten Informationen durchzugehen und die passenden Treffer auszugeben.<br/>
<br/>
**Check-In/-Out Funktion**<br/>
Die Check-In/-Out Funktion beinhaltet das gleiche Problem, wie die Suche von Bars im Umkreis, nämlich das einbinden einer GPS-Funktion. Könnte jeder User sich in eine Bar "einchecken", obwohl er sich nichtmal in der passenden Stadt befindet, wäre der Service nicht von großem Nutzen und könnte leicht missbraucht werden. Hierbei können wir allerdings nicht auf Postzahlen zurückgreifen, da der genaue Standort bestimmt werden muss, damit sichergestellt ist, dass der User auch wirklich in der Bar ist.<br/>
Eine Lösung dieses Problems haben wir bisher nicht gefunden.<br/>
<br/>
**Bilderupload**<br/>
Das Einbinden des Bilderuploads scheitert zur Zeit daran, dass wir bisher noch keine Möglichkeit gefunden haben, Dokumente/Daten (in diesem Falle Bilder) in die Redis-Datenbank einzuspeichern. Sobald wir herausgefunden haben wie dies funktioniert, wird das Implementieren dieser Funktion keine weiteren Probleme darstellen.<br/>
<br/>
**Trennung Barbesucher - Barbesitzer**<br/>
Die Trennung von Barbesucher und Barbesitzer haben wir bisher noch nicht implementiert, da wir uns als Gruppe darüber einig waren, erst einmal die grundlegenden Funktionen, wie z.B. die Suche zu implementieren und dann anschließend eine Unterscheidung zwischen den Benutzern zu machen. Die Grundidee dahinter war es, theoretisch für jeden Benutzer jede Funktion zu implementieren und später anhand eines Paramteres in der Datenbank zu entscheiden, was der entsprechende User für Möglichkeiten hat, mit dem System zu interagieren. Zudem wäre an dieser Stelle auch ein Programmieren eines Logins von Nöten, wofür aktuell noch nicht das nötige Know-How vorhanden ist. Dadurch, dass allerdings das Implementieren der Grundfunktionen an Problemen scheitert, war es uns zeitlich noch nicht möglich diese Unterscheidung einzubinden. Somit ist auch die Historiefunktion, die Favoritenfunktion und die Rezessionsfunktion hinten angestellt und noch nicht implementiert.<br/>