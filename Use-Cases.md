# Use Cases

**Use Cases als Text**<br/>
<br/>
**Use Case Bar in Umgebung finden**<br/>
Der User gibt die Adresse der vollen Bar in die Suchzeile ein. In Folge dessen wertet der Dienstnutzer die eingegebene Adresse aus und gibt eine Liste mit Bars in der Umgebung zurück. In dieser Liste werden Bars, mit keinen vorhandenen Sitzplätzen/die nicht geöffnet haben, rot markiert. Bars die wenige freie Sitzplätze und geöffnet haben, werden gelb markiert und geöffnete Bars mit vielen freien Sitzplätzen grün. Nun kann der User anhand dieser Liste eine alternative Bar finden. Falls die volle Bar nicht in der Datenbank registriert ist, wird eine Fehlermeldung zurückgegeben.<br/>
<br/>
**Use Case Bar suchen**<br/>
Der User gibt den Namen einer Bar in die Suchzeile ein. Daraufhin gibt der Dienstnutzer eine Liste mit allen Treffern (gleicher Name) zurück. Wie schon im Use Case "Bar in Umgebung finden", werden die Ergebnisse in der Liste farbig markiert. Falls kein Treffer gefunden wurde, wird eine Fehlermeldung zurückgegeben. Nun kann der User eine der gefundenen Bars auswählen und seine Daten abrufen.<br/>
<br/>
**Use Cases wie in ST**<br/>
<br/>  
**Use Case 1**<br/>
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
**Use Case 2**<br/>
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