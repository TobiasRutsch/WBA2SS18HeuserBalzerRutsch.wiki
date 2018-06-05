
| Methode | Ressource | Semantik | Content-Type(res) | Content-Type(req) |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| GET  | /optimal/  | Gibt die optimale(n) Tankstellen in Bezug auf Preis und Distanz aus | json | json (Standort) |
| GET  | /favtank/  | Gibt die Tankstellen der Favoritenliste mit aktuellem Preis und Distanz aus | json | -json (NutzerID zur identifizierung der Liste) |
| POST | /favtank/  | Fügt eine Tankstelle der Favoritenliste hinzu | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Daten zur Identifizierung der Tankstelle) |
| PUT | /favtank/  | Ändert die Favoritenliste  | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Änderungsdaten) |
| DEL | /favtank/  | Löscht eine Tankstelle aus der Favoritenliste | json (Geänderte Daten zur Kontrolle) | json (NutzerID zur Identifizierung der Liste & Daten zur Identifizierung der Tankstelle) |
| GET| /distance/  | Gibt Länge der Straßenstrecke zwischen dem Tandort und einer Tankstelle aus | json | json (Standort & Daten zur Identifizierung der Tankstelle) |

