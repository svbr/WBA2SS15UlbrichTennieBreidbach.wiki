**Probleme bei der Arbeit am Projekt**<br/>
<br/>
Während der Arbeit an dem Projekt sind mehrere Probleme aufgetreten, wobei die meisten nicht signifikant schwierig zu lösen waren, weshalb hier nur die größten Probleme aufgelistet werden.<br/>
<br/>
**Problem mit der Asynchronität**<br/>
Bei der Arbeit an einer Funktion, die den aktuellen Zustand einer Bar abrufen sollte, ergab sich ein Problem mit der Asynchronität. In der Funktion wurden mehrere Datenbankaufrufe getätigt. Hierbei öffnet Javascript einerseits für den Aufruf der Funktion, andererseits auch für jeden Datenbankaufruf einen Thread. Diese Threads laufen parallel ab und in diesem Fall war der Thread der Funktion schneller als ein Datenbankaufruf beendet, was bedeutet, dass die Funktion nicht funktioniert.<br/>
Nach langem Rätseln und viel verlorener Zeit gab der Fund des Async-Moduls, dank eines Projektbetreuers, eine funktioniernde Lösung dieses Problems her.<br/>
Letztendlich wird die aktuell-Funktion nicht benutzt, allerdings wird das async-Modul ebenfalls bei anderen Funktionen, wie z.B. bei der Listenausgabe aller Bars, verwendet.<br/>
<br/>
**Keine klare Kenntnis über Unterschied Dienstnutzer/-anbieter**<br/>
<br/>
Ein weiteres Problem stellte der Unterschied zwichen Dienstnutzer und Dienstanbieter dar. Dadurch, dass der Unterschied nicht genau bekannt war, wurden zuerst alle unsere Funktionen komplett im Dienstanbieter implementiert, sodass im nachhinein nicht klar war, welche Funktionen der Dienstnutzer benötigt bzw. welche Funktion der Dienstnutzer selbst hat. Der Zeitaufwand an dieser Stelle war an dieser Stelle entgegen der Vorstellungen der Gruppe. Nach mehrfachem recherchieren und wiederholtem Anschauen der Workshops und Input Videos von Herrn Fischer, war dieses Problem gelöst und der Code musste stark abgeändert werden.<br/>
<br/>
