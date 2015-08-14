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

**Funktionen**<br/>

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

**TODO**<br/>
post<br/>
-Anlegen eines Barbesitzers (post)<br/>
-Anlegen eines Users (post)<br/>
-Bar Details anlegen (post)<br/>
-Events auf ein Datum anlegen (post)<br/>
-Karte anlegen (post)<br/>
-Getränke hinzufügen (post)<br/>
-Typ anlegen (post)<br/>
-Behindertengerecht hinzufügen (post)<br/>
-Öffnungszeiten anlegen (post)<br/>
-Gegebenheiten anlegen (post)<br/>
<br/>
put<br/>
-Sitzplätze aktualisieren (put)<br/>
[User -> CheckIn/Out function (put)]<br/>
[Öffnungszeiten bearbeiten (put)]<br/>
<br/>
get<br/>
-Sitzplätze abrufen (get)<br/>
?Events abfragen auf ein aktuelles Datum (get)<br/>
-Typ abfragen (get)<br/>
-Behindertengerecht abfragen (get)<br/>
-Gegebenheiten abfragen (get)<br/>
<br/>
Implementierung<br/>
[Rechtezuweisung der User (Implementierung)]<br/>
-Überprüfung ob alle Sitzplätze belegt sind (Implementierung)<br/>
-aktuelles Datum abfragen (Implementierung)<br/>
-Öffnungszeiten mit aktuellem Datum überprüfen (Implementierung)<br/>

**Spezifikation der Rest-Webservice**<br/>

Ressource | Methode | Semantik | content-type(req) | content-type(res)
--- | --- | --- | --- | ---
/user | post | Anlegen eines Users | application/json | application/json
/user/{:id}/bars | post | Anlegen einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/oeffnungszeiten | post | Anlegen der Öffnungszeiten einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/getraenkekarte | post | Anlegen einer Karte | application/json | application/json
/user/{:id}/bars/{:bid}/sitzplaetze | post | Anlegen der Sitzplätze einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/events | post | Anlegen der Events einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/sitzplaetze | put | Aktualisieren der Sitzplätze einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/oeffnungszeiten | put | Aktualisieren der Öffnungszeiten einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/getraenkekarte | put | Aktualisieren der Karte einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/events | put | Events zu den bisherigen hinzufügen | application/json | application/json
/user/{:id}| get | Abfragen des Users | application/json | application/json
/bars| get | Ausgabe einer Liste aller Bars | application/json | application/json
/bars/{:bid}| get | Abfragen der Bar | application/json | application/json
/bars/{:bid}/getraenkekarte | get | Abfragen der Karte | application/json | application/json
/bars/{:bid}/oeffnungszeiten | get | Abfragen der Öffnungszeiten einer Bar | application/json | application/json
/bars/{:bid}/aktuell | get | Abfragen der aktuellen Daten einer Bar | application/json | application/json
/bars/{:bid}/sitzplaetze | get | Abfragen der Sitzplaetze einer Bar | application/json | application/json
/bars/{:bid}/events | get | Abfragen der Events einer Bar | application/json | application/json
/bars/{:bid} | delete | Löschen einer Bar | application/json | application/json
/user/{:id} | delete | Löschen eines Users | application/json | application/json