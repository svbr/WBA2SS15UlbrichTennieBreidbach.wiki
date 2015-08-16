# Dokumentation
**Funktionen im Detail**<br/>
**Suche**<br/>
Die Suche sollte dazu dienen, Bars leichter zu finden. Ob es eine bestimmte Bar ist, oder Bars im Umkreis einer bestimmten Bar. Dies sollte im Interface für den User leicht zu unterscheiden sein mit Hilfe einer Check-Box.<br/>
Bei den angezeigten Ergebnissen würden Bars die voll sind oder geschlossen haben rot, Bars die geöffnet, aber wenige freie Sitzplätze haben gelb und Bars die geöffnet haben mit genügend vorhandenen freien Sitzplätzen grün hinterlegt werden.<br/>
Die Implementierung dieser Funktion bereitet uns zur Zeit allerdings ein Problem. Wenn der Benutzer nämlich nach einer Bar sucht, muss er diese auf das Zeichen korrekt angeben, damit in der Datenbank das korrekte Ergebnis gefunden und ausgegeben wird; eine Auto-Korrektur / Auto-Completion gibt es nicht. Das erschwertdem User den Umgang mit dem Service. Leider fehlt sowohl das nötige Wissen, um eine solche Funktion mit in die Suche einzubinden, als auch die Zeit sich damit auseinanderzusetzen.<br/> Leider haben wir diesbezüglich bisher keine Lösung finden können.<br/>
Auch bei der Suche von Bars im Umkreis ergibt sich ein ähnliches Problem. Um Bars im Umkreis suchen zu können, muss das System wissen, wo sich der User zur Zeit befindet. Dies wäre über GPS-Daten wie etwa im Smartphone möglich, allerdings ist dies erneut durch Unwissenheit und Mangel an Zeit offensichtlich zu schwer zu implementieren.<br/>
Eine einfachere wäre, die Suche auf die Stadt einzugrenzen, allerdings ist würde dies den Sinn des Service verfehlen, da Bars "im Umkreis" gesucht werden sollen und nicht am anderen Ende einer Stadt.<br/>
Wir haben uns deshalb vorerst darauf geeinigt, dieses Problem anhand von Postleitzahlen zu lösen. Dabei werden die Postleitzahlen zusätzlich in der Datenbank in den Informationen zu der Bar (Adresse) gespeichert. Somit kann die Suche in der Datenbank auf eben diese Postleitzahl beschränkt werden und man erhält ein einigermaßen akzeptables Ergebnis.<br/>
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
