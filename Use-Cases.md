# Use Cases<br/>
<br/>
**Use Case 1**<br/>
<br/>
**use case** Bar anlegen<br/>
**actors** user<br/>
**precondition** user registriert UND user angemeldet<br/>
**main flow**<br/>
**1.** user gibt den Namen, die Adresse, die Stadt, den Typ und sonstige Gegebenheiten der Bar, in die entsprechenden Felder ein und betätigt den "add"-Button<br/>
**2.** user trägt die restlichen Informationen (Öffnungszeiten, Sitzplätze usw.) in die entsprechenden Felder ein und betätigt den "add"-Button<br/>
**postcondition** Bar mit automatisch generierter ID angelegt<br/>
<br/>
**Use Case 2**<br/>
<br/>
**use case** Bar suchen<br/>
**actors** user<br/>
**precondition** user registriert UND user angemeldet  _//das hier stimmt nicht_<br/>
**main flow**<br/>
**1.** user gibt Namen der Bar in Suchleiste ein<br/>
**2.** user startet die Suche<br/>
**3.** user wählt die Bar aus<br/>
**postcondition** Bar gefunden und ausgewählt<br/>
**exceptional flow** Bar nicht gefunden<br/>
**3a.** Bar nicht in der Datenbank registriert<br/>
**postcondition** Bar nicht ausgewählt<br/>
**end** Bar suchen<br/>
<br/>
**Use Case 3**<br/>
<br/>
**use case** Bar bearbeiten<br/>
**actors** user<br/>
**precondition** user registriert UND user angemeldet<br/>
**main flow**<br/>
**1.** include Bar suchen<br/>
**2.** user ändert die Daten der Bar in den entsprechenden Eingabefeldern und betätigt anschließend den "ändern"-Button<br/>
**postcondition** Daten der Bar aktualisiert<br/>
**exceptional flow** Der User ist nicht berechtigt die Bar zu ändern<br/>
**2a.** Die ID des Users stimmt nicht mit der "User ID" der Bar überein<br/>
**postcondition** Bar nicht bearbeitet<br/>
**end** Bar bearbeiten<br/>