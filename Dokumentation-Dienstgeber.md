## Optimal
### GET

URL: `https://tankenistsuper.herokuapp.com/optimal//:lat,:lng,:verbrauch,:btype`

Die GET-Funktion ermittelt zum Standort und den Verbrauchsdaten des Anfragenstellers die Wegkosten (berechnet aus Straßenentfernung und Verbrauch). Daraus wird eine Liste von "optimalen" Tankstellen ermittelt, die an den Anfragensteller zurückgesendet wird.
Benötigt werden dafür folgende Übergabedaten:

* :lat = Längengrad
* :lng = Breitengrad
* :verbrauch = Verbrauch des Fahrzeugs
* :btype = Benötigter Kraftstoff

Dafür werden zunächst die Daten des Anfragenstellers entnommen.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get1.PNG)

Nun wird geprüft, ob die übermittelten Daten auch valide sind.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get2.PNG)

Und wenn diese korrekt sind, wird die URL für die Tankerkönig-API-Anfrage erstellt und die Daten zwischengespeichert.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get3.PNG)

Anschießend werden die Anfragen für die Google-API-Anfrage vorbereitet, indem die Anfragen-URL erstellt wird.
Außerdem werden die Straßendistanz und Wegkosten berechnet und gespeichert werden.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get4.PNG)

Nun werden die Anfragen durchgeführt und berechnet. Dies geschieht mittels ` async.timesSeries`, damit auf die Beendigung aller Anfragen gewartet wird.

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get5.PNG)

Zum Schluss wird das Ergebnis an den Anfragensteller zurückgesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get6.PNG)

Beispiel: 

Request:`https://tankenistsuper.herokuapp.com/optimal/50.947702,6.913183,10,diesel`

Response:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-optimal-get-bsp1.PNG)

## Favtank
### GET

URL: `https://tankenistsuper.herokuapp.com/favtank/:id`

Gibt die Tankstellenfavoritenliste des Nutzers samt zugehörigen Daten aus. Dafür werden folgende parameter übergeben.

* :id = Dem Nutzer zugeordnete ID mit der, die Favoritenliste des Nutzers identifiziert wird.

Zuerst wird der Parameter überprüft. Ist dieser fehlerhaft wird eine Fehlermeldung zurückgesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-get1.PNG)

Nun wird die gesuchte Liste aus dem Datensatz gelesen.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-get2.PNG)

Anschließend wird eine Anfrage an die Tankerkönig-API durchgeführt, die alle Tankstellen der Liste abfragt.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-get3.PNG)

Mittels `async.series` wird auf das Ende der Anfrage gewartet, bevor die Daten an den Nutzer gesendet werden.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-get4.PNG)

Beispiel: 

Request:`https://tankenistsuper.herokuapp.com/favtank/1`

Response:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post-bsp1.PNG)

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-get-bsp1.PNG)

### PUT
URL: `https://tankenistsuper.herokuapp.com/favtank/:id`

Diese Funktion erlaubt es dem Nutzer die Favoritenliste unter Angabe der ID zu verändern. Dabei werde die alten Daten überschrieben. Die neuen Daten werden im Body der Anfrage übergeben. Dies ergibt folgende Übergabe Parameter.

* :id = ID der zu Ändernden Liste
* Body = Inhalt der aktualisierten Favoritenliste in json

Zuerst werden die Parameter auf ihre Richtigkeit überprüft.
Dabei wird der Bodyinhalt mittels `ajv.validate` auch auf die genaue Formatierung überrüft. Ist ein Parameter nicht korrekt oder valide, wird eine entsprechende Fehlermeldung gesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-put1.PNG)

Nun wird die gesuchte Liste aus dem Datensatz gesucht, mit den neuen Daten überschrieben und zur Kontrolle zurückgesendet
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-put2.PNG)

Beispiel: 

Request:`https://tankenistsuper.herokuapp.com/favtank/1`

Body:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post-bsp1.PNG)

Response:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post-bsp1.PNG)

### POST

URL: `https://tankenistsuper.herokuapp.com/favtank/`

Diese Funktion erlaubt es dem Nutzer eine neue Liste anzulegen. Dabei wird der Inhalt der Liste im Body übergeben.

* Body = Inhalt der aktualisierten Favoritenliste in json

Zuerst werden die Parameter auf ihre Richtigkeit überprüft.
Dabei wird der Bodyinhalt mittels `ajv.validate` auch auf die genaue Formatierung überprüft. Ist ein Parameter nicht korrekt oder valide, wird eine entsprechende Fehlermeldung gesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post1.PNG)

Nun wird im Datensatz die nächste freie ID ermittelt und die Liste unter dieser ID gespeichert. 
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post2.PNG)

Zum Schluss wird die neue Liste mit der neuen ID an de Anfragensteller zurückgesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post3.PNG)

Beispiel: 

Request:`https://tankenistsuper.herokuapp.com/favtank/`

Body:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post-bsp2.PNG)

Response:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-post-bsp1.PNG)

### DELETE

URL: `https://tankenistsuper.herokuapp.com/favtank/:id`

Diese Funktion löscht eine Favoritenliste aus dem Datensatz. Dafür muss die ID der zu löschenden Liste übergeben werden.

* :id = ID der Favoritenliste die gelöscht werden soll

Zuerst wirdüberprüft ob die ID gültig ist.

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-del1.PNG)

Nun wird die Liste aus dem Datensatz gesucht und entfernt. Dabei wird der Eintrag lediglich geleert. Die ID kann nicht erneut vergeben werden. Das könnte man in der weiteren Entwicklung jedoch noch beheben.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-del2.PNG)

Anschließend wird die gelöschte Liste an den Anfragensteller zurückgesndet. 
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-del3.PNG)

Beispiel: 

Request:`https://tankenistsuper.herokuapp.com/favtank/1`

Response:

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-favtank-del-bsp.PNG)

## Price

### GET

URL: `https://tankenistsuper.herokuapp.com/favtank/:id,:lat,:lng`

Diese Funktion berechnet einige Preisdaten für eine bestimmte Takstelle. Dafür werden der Standort des Anfragenstellers und die ID der zu überprüfenden Tankstelle benötigt.

* :id = ID zur identifizierung der gesuchte Tankstelle
* :lat = Breitengrad des Anwenderstandorts
* :lng = Längengrad des Anwenderstandorts

Zuerst werden die werden die Parameter aufgenommen.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-price-get1.PNG)

Nun wird mittels Anfrage an die Tankerkönig-API der Standort der zu überprüfenden Takstelle geholt. 
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-price-get2.PNG)

Diese werden verwendet um mittels Google-API die Daten wie Straßendistanz zu ermitteln.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-price-get3.PNG)

Zum Schluss werden die ausfühlichen Daten der Tankstelle von der Tankerkönig-API abgefragt und die errechneten Daten werden ergänzt.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-price-get4.PNG)

Zum Schluss werden diese Daten an den Anfragensteller zurückgesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-price-get5.PNG)



## Distance

### GET

URL: `https://tankenistsuper.herokuapp.com/favtank/:id,:lat,:lng`

Diese Funktion berechnet die Straßendistanz einer bestimmten Takstelle zum Standort des Anfragenstellers. Dafür werden der Standort des Anfragenstellers und die ID der zu überprüfenden Takstelle benötigt.

* :id = ID zur identifizierung der gesuchte Tankstelle
* :lat = Breitengrad des Anwenderstandorts
* :lng = Längengrad des Anwenderstandorts

Zuerst wird die werden die Parameter aufgenommen.

![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-distance-get1.PNG)

Nun wird mittels Anfrage an die Tankerkönig-API der Standort der zu überprüfenden Tankstelle geholt. 
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-distance-get2.PNG)

Diese werden verwendet um mittels Google-API die Daten wie Straßendistanz zu ermitteln.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-distance-get3.PNG)

Zum Schluss werden diese Daten an den Anfragensteller zurückgesendet.
![](https://github.com/TobiasRutsch/WBA2SS18HeuserBalzerRutsch/blob/master/bilder/dg-distance-get4.PNG)
