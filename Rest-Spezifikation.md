**Spezifikation der Rest-Webservice**<br/>

Ressource | Methode | Semantik | content-type(req) | content-type(res)
--- | --- | --- | --- | ---
/user | post | Anlegen eines Users | application/json | application/json
/user/{:id}/bars | post | Anlegen einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/oeffnungszeiten | post | Anlegen der Öffnungszeiten einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/getraenkekarte | post | Anlegen einer Karte | application/json | application/json
/user/{:id}/bars/{:bid}/sitzplaetze | post | Anlegen der Sitzplätze einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/events | post | Anlegen der Events einer Bar | application/json | application/json
/user/{:id} | put | Bearbeiten eines Users | application/json | application/json
/user/{:id}/bars/{:bid} | put | Bearbeiten einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/sitzplaetze | put | Aktualisieren der Sitzplätze einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/oeffnungszeiten | put | Aktualisieren der Öffnungszeiten einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/getraenkekarte | put | Aktualisieren der Karte einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/events | put | Vorhandene Events aktualisieren | application/json | application/json
/user/{:id}| get | Abrufen des Users | application/json | application/json
/user| get | Ausgabe aller User | application/json | application/json
/bars| get | Ausgabe aller Bars | application/json | application/json
/bars/{:bid}| get | Abrufen der Bar | application/json | application/json
/bars/{:bid}/getraenkekarte | get | Abrufen der Karte | application/json | application/json
/bars/{:bid}/oeffnungszeiten | get | Abrufen der Öffnungszeiten einer Bar | application/json | application/json
/bars/{:bid}/aktuell | get | Abrufen der aktuellen Daten einer Bar | application/json | application/json
/bars/{:bid}/sitzplaetze | get | Abrufen der Sitzplaetze einer Bar | application/json | application/json
/bars/{:bid}/events | get | Abrufen der Events einer Bar | application/json | application/json
/user/{:id}/bars/{:bid} | delete | Löschen einer Bar | application/json | application/json
/user/{:id} | delete | Löschen eines Users | application/json | application/json
/user/{:id}/bars/{:bid}/getraenkekarte | delete | Löschen der Getränkekarte einer Bar | application/json | application/json
/user/{:id}/bars/{:bid}/events | delete | Löschen der Events einer Bar | application/json | application/json