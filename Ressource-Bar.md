**Bar**<br/>
Die Ressource Bar stellt die Daten zu einer Bar bereit, die im folgenden genauer erklärt werden.

**Sitzplätze**<br/>
Die Sitzplätze werden als JSON-Objekt abgespeichert und als Subressource unter /user/{:id}/bars/{:bid}/sitzplaetze abgespeichert. Es handelt sich hierbei um ein JSON-Objekt mit 2 Werten als Inhalt. Sitzplätze, als Indikator für die maximale Anzahl an Sitzplätzen in der Bar und asp(akutelle Sitzplätze) für die aktuell freien Sitzplätze.<br/>

**Öffnungszeiten**<br/>
Die Öffnungszeiten werden genau wie auch die Sitzplätze als JSON-Objekt separat unter der Subressource /user/{:id}/bars/{:bid}/oeffnungszeiten abgespeichert. Hier wird ein JSON-Objekt eingespeichert mit jeweils 2 Werten für jeden Wochentag. Ein Wert gibt an, wann die Bar an diesem Tag öffnet, der andere wann sie schließt.<br/>
**Adresse**<br/>
Die Adresse wird in das JSON-Objekt der Bar selbst mit hineingeschrieben.<br/>
**Typ**<br/>
Der Typ der Bar (Cocktailbar, Kneipe,...) wird ebenfalls im JSON-Objekt der Bar selbst abgespeichert.<br/>
**Angebot**<br/>
Das Angebot (Getränke-/Speisekarte) wird als JSON-Objekt unter der Subressource /user/{:id}/bars/{:bid}/getraenkekarte abgespeichert und mit den Namen der Getränke/Speisen, sowie den zugehörigen Preisen abgespeichert.<br/>
**Events**<br/>
Die Events werden unter der Subressource /user/{:id}/bars/{:bid}/events als Array von JSON-Objekten abgespeichert. Jedes JSON-Objekt repräsentiert ein Event.<br/>
**Behindertengerecht**<br/>
Ob eine Bar behindertengerecht ist oder nicht (alles auf einer Ebene etc.), wird in dem JSON-Objekt der Bar an sich als boolean (true/false bzw. ja/nein) hinzugefügt.<br/>
**Sonstige Gegebenheiten**<br/>
Die Sonstigen Gegebenheiten (WLAN verfügbar, etc.) werden ebenfalls dem JSON-Objekt der Bar selbst hinzugefügt.<br/>