## Optimal
### GET
Die GET-Funktion ermittelt zum Standort und den Verbrauchsdaten des Anfragenstellers die Wegkosten (berechnet aus Straßenentfernung und Verbrauch). Daraus wird eine Liste von "optimalen" Tankstellen ermittelt, die an den Anfragensteller zurückgesendet wird.
Benötigt werden dafür folgende Übergabedaten:

:lat = Längengrad
:lng = Breitengrad
:verbrauch = Verbrauch des Fahrzeugs
:btype = Benötigter Kraftstoff

Dafür werden zunächst die Daten des Anfragenstellers entnommen.

Nun wird geprüft, ob die übermittelten Daten auch valide sind.

Und wenn diese korrekt sind, wird die URL für die Tankerkönig-API-Anfrage erstellt und die Daten zwischengespeichert.

Anschießend werden die Anfragen für die Google-API-Anfrage vorbereitet. Indem die Anfragen-URL erstellt wird.

Und die Straßendistanz und Wegkosten berechnet und gespeichert werden.

Nun werden die Anfragen durchgeführt und berechnet. Dies geschieht mittels ` async.timesSeries`, damit auf die Beendigung aller Anfragen gewartet wird.

Zum Schluss wird das Ergebnis an den Anfragensteller zurückgesendet.

## Favtank
### GET
Gibt die Tankstellenfavoritenliste des Nutzers samt zugehörigen Daten aus.
### PUT
### POST
### DELETE

## Price
## Distance
