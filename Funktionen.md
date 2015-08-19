**Funktionen im Detail**<br/>
<br/>
**Bei der detaillierten Beschreibung der Funktionen gehen wir davon aus, dass auf der Home-Seite gestartet wird !**<br/>
<br/>
**Bar anlegen**<br/>
Die Funktion "Bar anlegen" fügt der Datenbank eine neue Bar hinzu. Um die Funktion zu nutzen, klickt der User im Header auf "Add". Nun wird er weitergeleitet auf /add. Hier findet der User nun auf der rechten Seite mehrere Eingabefelder. In diese Felder sind der Name, die Adresse, die Stadt, der Bartyp und die sonstigen Gegebenheiten der Bar einzutragen. Im Anschluss klickt der User auf den "Add"-Button. Jetzt liest der Dienstnutzer die Daten aus den Eingabefeldern ein und übergibt sie an den Dienstanbieter. Dieser speichert die neuen Daten widerum in der Datenbank. Als Nächstes wird die Seite über AJAX so verändert, dass nun auf der rechten Seite der Webpage andere Eingabefelder zu sehen sind, nämlich für die Öffnungszeiten, Sitzplatzzahlen, usw.. Hat der User auch diese Daten eingegeben, klickt er erneut auf den "Add"-Button und die Daten werden wieder mit Hilfe des Dienstnutzers an den Dienstgeber weitergeleitet, welcher die Daten in der Datenbank einspeichert. Die Bar ist nun vollständig angelegt.<br/>
<br/>
**User anlegen**<br/>
Die Funktion "User anlegen" fügt der Datenbank einen neuen User hinzu. Um die Funktion zu nutzen, klickt der User im Header auf "Registrieren". Nun wird er weitergeleitet auf /register. Hier findet der User nun auf der rechten Seite folgende Eingabefelder:<br/>
Name<br/>
Passwort<br/>
Passwort bestätigen<br/>
Nachdem der User die Daten eingetragen hat, klickt er auf den "Registrieren"-Button. Jetzt liest der Dienstnutzer die Daten aus den Eingabefeldern ein und übergibt sie an den Dienstanbieter, falls "Passwort" und "Passwort bestätigen" übereinstimmen. Stimmen sie nicht überein, wird eine Fehlermeldung ausgegeben. Hat der Dienstnutzer die Daten eingelesen, leitet er sie an den Dienstanbieter weiter, welcher die Daten dann in der Datenbank einspeichert. Der User ist dann vollständig angelegt.<br/>
<br/>
**User anmelden**<br/>
Die Funktion "User anmelden" dient zum Einloggen eines Benutzers. Auf der Home-Seite klickt der User im Header auf Login und wird dann nach /login weitergeleitet. Hier finden wir eine dem Layout übliche Seite vor. Auf der rechten Seite befinden sich zwei Eingabefelder; eines für den Namen, das andere für das Passwort. Hat der User die Daten eingetragen, klickt er auf den "Login"-Button. Der Dienstnutzer liest die eingetragenen Daten ein und vermittelt dem Dienstanbieter, dass eine Login-Anfrage gestartet wurde. Der Dienstanbieter übermittelt dem Dienstnutzer nun eine Liste mit allen Usern. Anschließend überprüft der Dienstnutzer, ob eine Übereinstimmung eines Users und seines Passworts, mit einem Eintrag aus der vom Dienstanbieter bereitgestellten Liste besteht. Ist dies der Fall, war der Login ein Erfolg und der Benutzer ist eingeloggt. Wurde keine Übereinstimmung gefunden, wird eine Fehlermeldung zurückgegeben.<br/>
<br/>
**Bar suchen**<br/>
Die Funktion Bar suchen dient einerseits zum Suchen einer bestimmten Bar, andererseits aber auch zum Filtern nach Bars z.B. in einer bestimmten Stadt.
<br/>
**Trennung Barbesucher - Barbesitzer**<br/>
Die Trennung von Barbesucher und Barbesitzer haben wir bisher noch nicht implementiert, da wir uns als Gruppe darüber einig waren, erst einmal die grundlegenden Funktionen, wie z.B. die Suche zu implementieren und dann anschließend eine Unterscheidung zwischen den Benutzern zu machen. Die Grundidee dahinter war es, theoretisch für jeden Benutzer jede Funktion zu implementieren und später anhand eines Paramteres in der Datenbank zu entscheiden, was der entsprechende User für Möglichkeiten hat, mit dem System zu interagieren. Zudem wäre an dieser Stelle auch ein Programmieren eines Logins von Nöten, wofür aktuell noch nicht das nötige Know-How vorhanden ist. Dadurch, dass allerdings das Implementieren der Grundfunktionen an Problemen scheitert, war es uns zeitlich noch nicht möglich diese Unterscheidung einzubinden. Somit ist auch die Historiefunktion, die Favoritenfunktion und die Rezessionsfunktion hinten angestellt und noch nicht implementiert.<br/>