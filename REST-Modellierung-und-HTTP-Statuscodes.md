
| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| GET  | /optimal/  | Gibt die optimale(n) Tankstellen in Bezug auf Preis und Distanz aus | json | json (Standort) |
| GET  | /favtank/  | Gibt die Tankstellen der Favoritenliste mit aktuellem Preis und Distanz aus | json | -json (NutzerID zur identifizierung der Liste) |
| POST | /favtank/  | Fügt eine Tankstelle der Favoritenliste hinzu | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Daten zur Identifizierung der Tankstelle) |
| PUT | /favtank/  | Ändert die Favoritenliste  | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Änderungsdaten) |
| DEL | /favtank/  | Löscht eine Tankstelle aus der Favoritenliste | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Daten zur Identifizierung der Tankstelle) |
| GET| /distance/  | Gibt Länge der Straßenstrecke zwischen dem Standort und einer Tankstelle aus | json | json (Standort & Daten zur Identifizierung der Tankstelle) |
| GET| /price/  | Gibt die Preisdaten einer Tankstelle aus (Literpreis, Distanz, Anfahrtskosten usw.)| json | json (Standort & Daten zur Identifizierung der Tankstelle) |

HTTP Status Codes:

| HTTP Status Codes | Reason |
| ------------- |------------- |
| 200 | Ok |
| 201 | Erfolgreich erstellt |
| 204 | PUT / DELETE nicht durchführbar, NO Content |
| 400 | Die Anfrage-Nachricht war fehlerhaft aufgebaut. |
| 403 | Problem bei der Abfrage vom externen Webservice |
| 404 | Konnte nicht gefunden werden. |
| 406 | The requested representation format is not available. |
| 500 | Prozesserror |


