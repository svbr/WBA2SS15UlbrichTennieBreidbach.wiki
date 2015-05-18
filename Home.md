# Projektidee Gruppe 26, Felix Ulbrich, Sven Breidbach, Keno Tennié
## Kneipentour
### Projektbeschreibung

**Problemstellung**<br/>
Sie sind an einem Freitag Abend mit Freunden zu einem Bier verabredet. Doch Ihre Lieblingsbar liegt genau auf der anderen Seite der Stadt. Dennoch nehmen Sie die weite Fahrt auf sich. Als ihre Gruppe aber an der Bar ankommen, ist diese total voll und niemand kennt eine gute Alternative. Sie sind verärgert und der Abend ist gelaufen. :(

**Lösung**<br/>
Jedoch wenn Sie und ihre Freunde sich mittels einer APP informieren können ob die jeweilige Bar belegt ist, können Zeit und Frust gespart werden.

**Projekt**<br/>
Hierzu kann der Service der Kneipentour benutzt werden. Er erlaubt den Benutzer das Abrufen von Daten bezüglich der freien Sitzplätze und anderen Gegebenheiten wie z.B. Happy Hour oder Live Musik. Auch kann man über den Service nachgucken, ob in der Umgebung des Standorts der Person weitere Bars vorhanden sind. Falls der User sich von anderen Standorten Informieren will, können manuelle Einstellung vorgenommen werden. Die Informationen werden von den Barbetreibern selbst verwaltet, jedoch kann der User eine CheckIN/CheckOUT-Funktion benutzen. Außerdem wird ein Aktualisierungsdatum angeben und je nach dem wie aktuell dieses ist liegt es in der Liste oben. Somit wird der Betreiber der Bar ein bisschen dazu gezwungen seine Seite aktuell zu halten, damit es weiter oben in der Liste steht und von den Usern wahrgenommen wird.

**Ressourcen**<br/>
Bar<br/>
	- Sitzplätze (Stehplätze) *int
	- Öffnungszeiten *String
	- Adresse *String
	- Typ *String
	- Angebot (Karte/Preise) *Liste?
	- Events *Liste?
	- Behindertengerecht *int
	- Gegebenheiten *String

**Funktionen**
Client (Besucher)<br/>
	- Rezession-Funktion
	- CheckIN/CheckOUT-Funktion
	- GPS-Funktion
	- Bilder-Upload-Funktion
	- Historie-Funktion
	- Favoritenlisten-Funktion
	- Filter-/Suchfunktion

Client (Barbesitzer)<br/>
	- Sitzplatzbelegungsfunktion
	- Bilder-Upload-Funktion


