# Use Cases

**use case** Bars in Umgebung ausgeben<br/>
**actors** user(Barbesucher)<br/>
**precondition** User registriert UND user angemeldet UND volle Bar<br/>
**main flow**<br/>
**1.** User gibt Adressdaten der vollen Bar in Umgebunssuchfunktion ein<br/>
**2.** User startet Suche<br/>
**postcondition** Liste von Bars in der Umgebung ausgegeben, die geöffnet sind und freie Sitzplätze haben<br/>
**exceptional flow** Bar nicht gefunden<br/>
**2a.** Die volle Bar ist nicht in der Datenbank registriert<br/>
**postcondition** keine Liste ausgegeben<br/>
**end** Bars in Umgebung ausgeben<br/>
<br/>
**use case** alternative Bar auswählen<br/>
**actors** user(Barbesucher)<br/>
**precondition** user registriert UND user angemeldet<br/>
**main flow**<br/>
**1. include** Bars in Umgebung ausgeben<br/> 
**2.** user wählt eine Bar aus der Liste aus <br/>
**postcondition** Bar ausgewählt<br/>
**exceptional flow** zu wenig Plätze<br/>
**2a.** Die Bar hat nicht genügend freie Sitzplätze<br/>
**postcondition** Bar nicht ausgewählt<br/>
**end** alternative Bar auswählen<br/>
<br/>
**use case** Bar suchen<br/>
**actors** user(Barbesucher)<br/>
**precondition** user registriert UND user angemeldet<br/>
**main flow**<br/>
**1.** user gibt Namen der Bar in Suchleiste ein<br/>
**2.** user startet die Suche<br/>
**3.** user wählt die Bar aus<br/>
**postcondition** Bar gefunden und ausgewählt<br/>
**exceptional flow** Bar nicht gefunden<br/>
**3a.** Bar nicht in der Datenbank registriert<br/>
**postcondition** Bar nicht ausgewählt<br/>
**end** Bar suchen<br/>