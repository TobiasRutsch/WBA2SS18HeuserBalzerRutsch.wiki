| Methode | Ressource  | Semantik                                                     | Content-Type(res)                    | Content-Type(req)                                            | Attribute                                                    |
| ------- | ---------- | ------------------------------------------------------------ | ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| GET     | /optimal/  | Gibt die optimale(n) Tankstellen in Bezug auf Preis und Distanz aus | json                                 | Standort(lng&lat), Benötigter Kraftstoff                     | lat (Latitude), lng (Longitude), verbrauch (Verbrauch des PKW), btype (Art des Kraftstoffes (diesel, e5, e10)) |
| GET     | /favtank/* | Gibt die Tankstellen der Favoritenliste mit aktuellem Preis und Distanz aus | json                                 | NutzerID zur identifizierung der Liste, Benötigter Kraftstoff |                                                              |
| POST    | /favtank/* | Fügt eine Tankstelle der Favoritenliste hinzu                | json (Geänderte Daten zur Kontrolle) | NutzerID zur identifizierung der Liste                       |                                                              |
| PUT     | /favtank/* | Ändert die Favoritenliste                                    | json (Geänderte Daten zur Kontrolle) | NutzerID zur identifizierung der Liste,Änderungsdaten        |                                                              |
| DEL     | /favtank/* | Löscht eine Tankstelle aus der Favoritenliste                | json (Geänderte Daten zur Kontrolle) | json NutzerID zur Identifizierung der Liste, Daten zur Identifizierung der Tankstelle |                                                              |
| GET     | /distance/ | Gibt Länge der Straßenstrecke zwischen dem Standort und einer Tankstelle aus | json                                 | Standort(lat&lng), Daten zur Identifizierung der Tankstelle) | id (ID der Tankstelle), lat (Latitude), lng (Longitude)      |
| GET     | /price/    | Gibt die Preisdaten einer Tankstelle aus (Literpreis, Distanz, Anfahrtskosten usw.) | json                                 | Standort(lat&lng), Daten zur Identifizierung der Tankstelle, Benötigter Kraftstoff | id (ID der Tankstelle), lat (Latitude), lng (Longitude)      |

HTTP Status Codes:

| HTTP Status Codes | Reason                                                |
| ----------------- | ----------------------------------------------------- |
| 200               | Ok                                                    |
| 201               | Erfolgreich erstellt                                  |
| 204               | PUT / DELETE nicht durchführbar, NO Content           |
| 400               | Die Anfrage-Nachricht war fehlerhaft aufgebaut.       |
| 403               | Problem bei der Abfrage vom externen Webservice       |
| 404               | Konnte nicht gefunden werden.                         |
| 406               | The requested representation format is not available. |
| 500               | Prozesserror                                          |