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