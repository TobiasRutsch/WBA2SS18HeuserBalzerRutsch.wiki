## Optimal
### GET
Die GET-Funktion ermittelt zum Standort und den Verbrauchsdaten des Anfragenstellers die Wegkosten (berechnet aus Straßenentfernung und Verbrauch). Daraus wird eine Liste von "optimalen" Tankstellen ermittelt, die an den Anfragensteller zurückgesendet wird.
Benötigt werden dafür folgende Übergabedaten:

* :lat = Längengrad
* :lng = Breitengrad
* :verbrauch = Verbrauch des Fahrzeugs
* :btype = Benötigter Kraftstoff

Dafür werden zunächst die Daten des Anfragenstellers entnommen.

Nun wird geprüft, ob die übermittelten Daten auch valide sind.

Und wenn diese korrekt sind, wird die URL für die Tankerkönig-API-Anfrage erstellt und die Daten zwischengespeichert.

Anschießend werden die Anfragen für die Google-API-Anfrage vorbereitet. Indem die Anfragen-URL erstellt wird.

Und die Straßendistanz und Wegkosten berechnet und gespeichert werden.

Nun werden die Anfragen durchgeführt und berechnet. Dies geschieht mittels ` async.timesSeries`, damit auf die Beendigung aller Anfragen gewartet wird.

Zum Schluss wird das Ergebnis an den Anfragensteller zurückgesendet.

## Favtank
### GET
Gibt die Tankstellenfavoritenliste des Nutzers samt zugehörigen Daten aus. Dafür werden folgende parameter übergeben.

* :id = Dem Nutzer zugeordnete ID mit der, die Favoritenliste des Nutzers identifiziert wird.

Zuerst wird der Parameter überprüft. Ist dieser fehlerhaft wird eine Fehlermeldung zurückgesendet.

Nun wird die gesuchte Liste aus dem Datensatz gelesen.

Anschließend wird eine Anfrage an die Tankerkönig-API durchgeführt, die alle Tankstellen der Liste abfragt.

Mittels `async.series` wird auf das Ende der Anfrage gewartet, bevor die Daten an den Nutzer gesendet werden.

### PUT
Diese Funktion erlaubt es dem Nutzer die Favoritenliste unter Angabe der ID zu verändern. Dabei werde die alten Daten überschrieben. Die neuen Daten werden im Body der Anfrage übergeben. Dies ergibt folgende Übergabe Parameter.

* :id = ID der zu Ändernden Liste
* Body = Inhalt der aktualisierten Favoritenliste in json

Zuerst werden die Parameter auf ihre Richtigkeit überprüft.
Dabei wird der Bodyinhalt mittels `ajv.validate` auch auf die genaue Formatierung überrüft. Ist ein Parameter nicht korrekt oder valide, wird eine entsprechende Fehlermeldung gesendet.

Nun wird die gesuchte Liste aus dem Datensatz gesucht, mit den neuen Daten überschrieben und zur Kontrolle zurückgesendet

### POST
Diese Funktion erlaubt es dem Nutzer eine neue Liste anzulegen. Dabei wird der Inhalt der Liste im Body übergeben.

* Body = Inhalt der aktualisierten Favoritenliste in json

Zuerst werden die Parameter auf ihre Richtigkeit überprüft.
Dabei wird der Bodyinhalt mittels `ajv.validate` auch auf die genaue Formatierung überrüft. Ist ein Parameter nicht korrekt oder valide, wird eine entsprechende Fehlermeldung gesendet.

Nun wird im Datensatz die nächste freie ID ermittelt und die Liste unter dieser ID gespeichert. 

Zum Schluss wird die neue Liste mit der neuen ID an de Anfragensteller zurückgesendet.

### DELETE

Diese Funktion löscht eine Favoritenliste aus dem Datensatz. Dafür muss die ID der zu löschenden Liste übergeben werden.

* :id = ID der Favoritenliste die gelöscht werden soll

Zuerst wirdüberprüft ob die ID gültig ist.

Nun wird die Liste aus dem Datesatz gesucht und entfernt. Dabei wird der Eintrag lediglich geleert. Die ID kann nicht erneut vergeben werden. Das könnte man in der weiteren Entwicklung jedoch noch beheben.

Anschließend wird die gelöschte Liste an den Anfragensteller zurückgesndet. 

## Price

### GET
Diese Funktion berechnet einige Preisdaten für eine bestimmte Takstelle. Dafür werden der Standort des Anfragenstellers und die ID der zu überprüfenden Takstelle benötigt.

* :id = ID zur identifizierung der gesuchte Tankstelle
* :lat = Breitengrad des Anwenderstandorts
* :lng = Längengrad des Anwenderstandorts

Zuerst wird die werden die Parameter aufgenommen.

Nun wird mittels Anfrage an die Tankerkönig-API der Standort der zu überprüfenden Takstelle geholt. 

Diese werden verwendet um mittels Google-API die Daten wie Straßendistanz zu ermitteln.

Zum Schluss werden die ausfühlichen Daten der Takstelle von der Tankerkönig-API abgefragt und die errechneten Daten werden ergänzt.

Zum Schluss werden diese Daten an den Anfragensteller zurückgesendet.

## Distance

### GET

Diese Funktion berechnet die Straßendistanz ener bestimmter Takstelle zum Standort des Anfragenstellers. Dafür werden der Standort des Anfragenstellers und die ID der zu überprüfenden Takstelle benötigt.

* :id = ID zur identifizierung der gesuchte Tankstelle
* :lat = Breitengrad des Anwenderstandorts
* :lng = Längengrad des Anwenderstandorts

Zuerst wird die werden die Parameter aufgenommen.

Nun wird mittels Anfrage an die Tankerkönig-API der Standort der zu überprüfenden Takstelle geholt. 

Diese werden verwendet um mittels Google-API die Daten wie Straßendistanz zu ermitteln.

Zum Schluss werden diese Daten an den Anfragensteller zurückgesendet.
