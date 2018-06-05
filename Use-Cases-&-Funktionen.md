## Funktionen 

### Funktion : Preis
Der der Preis Funktion werden alle relevanten Daten zu einer bestimmten Tankstelle gesammelt.
1. Es wird der aktuelle Standort und die ID der zu prüfenden Tankstelle übergeben.
2. Mittels Tankerkönig API werden ddie Daten der zu prüfenden Tankstelle ermittelt.
3. Mittels Google Maps API wird annahnd der Standorte des Nutzers und er Tankstelle die Länge der Straßendistanz ermittelt. 
4. Anhand der Straßendistanz und des Durchschnittverbrauchs wird der ungefähre Kraftstoffverbrauch, der benötigt wird um die einzelnen Tankstellen anzufahren, berechnet.
5. Die gesammelten Daten (Literpreise, Straßendistanz, Anfahrtskosten) werden zurückgegeben.

## Use Cases
### Use Case 1: Hauptfunktion

Ein Nutzer möchte Tanken und nutzt die Anwendung, um die für ihn optimale Tankstelle(n) zu finden.
1. Der Nutzer legt im Vorfed fest welchen Kraftstoff er benötigt.
2. Der Dienstnutzer sendet eine Anfrage an den Dienstgeber und übermittelt dabei den Standort und den benötigten Kraftstoff des Nutzers
3. Der Dienstgeber nutzt die Tankerkönig API, um anhand des Standort des Dienstnutzers alle Tankstellen im relevanten Bereich (muss noch definiert werden z.b 10 km Umfeld) zu erhalten.
4. Der Dienstgerber ermittelt zu allen in Frage kommenden Tankstellen die Straßendistanz mittels GoogleMaps API
5. Für jede Tankstelle wird die "Preis"-Funktion ausgeführt.
6. Der Dienstgeber gibt z.B die Top 3 der Tankstellen mit den relevanten Informationen wie Distanz, Literpreis und Gesamtpreis (vllt. sogar Mindesttankmenge damit diese die günstigste ist) als Response an die Anfrage des Dienstnutzers zurück.
7. Der Dienstnutzer gibt die Liste mit allen relevanten Daten an den Benutzer aus.

### Use Case 2: Anlegen einer Favoritenliste/ Hinzufügen von weiteren Tankstellen
Ein Benutzer möchte eine Liste erstellen, in der eine kurze Übersicht über eine oder mehrere Tankstellen hat, die er schnell aufrufen kann oder der Liste eine weitere Tankstelle hinzufügen.
1. Jedem Dienstnutzer wird eine ID zugewiesen über die der Benutzer Zugriff auf seine eigene Liste hat.
2. Mit der ID und den Daten der Tankstelle, die hinzugefügt werden soll wird eine POST-Anfrage an den Dienstgeber gestellt.
3. Dieser überprüft ob bereits eine Favoritenliste zur übermittelten ID existiert.
4. Verschiedene Optionen
* **A** Ist dies nicht der Fall, wird die Liste angelegt. 
* **B** Ist dies der Fall, geht es weiter mit 5.
5. Der Dienstgeber prüftob sich die Tankstelle bereits in der Favoritenliste befindet.
6. Verschiedenen Optionen
* **A** Ist das der Fall, wird eine Meldung zurückgesendet die den Benutzer darauf hinweißt und der USe Case ist abgeschlossen.
* **B** Ist das nicht der Fall, geht es weiter mit 7.
7. Die Tankstelle wird der Favoritenliste des Nutzers hinzugefügt.
8. Der Dienstgeber antwortet auf den POST-Request mit der aktualisierten Liste damit der Nutzer diese noch einmal überprüfen kann.

### Use Case 3: Anfordern der Favoritenliste
Ein Benutzer möchte die aktuellen Daten der Tankstellen sehen, die sich in seiner Favoritenliste befinden.
1. Mittels der ID sendet der Dienstnutzer eine GET-Anfrage an den Dienstgeber.
2. Dieser überrüft mittels der ID, ob eine Liste für den Benutzer existiert.
3. Verschiednene Optionen
* **A** Ist dies nicht der Fall, wird eine Statusmeldung an den Dienstnutzer gesendet um diesen darauf hinzuweisen und der USe Case ist abgeschlossen.
* **B** Ist dies der Fall, werden die aktuellen Daten zu den Takstellen aus der Favoritenliste mittels "Preis"-Funktion abgerufen und als Response an den Dienstnutzer gesendet.

### Use Case 4: Löschen einer Tankstelle aus der Favoritenliste
Ein Nutzer möchte eine Tankstelle aus seiner Favoritenliste entfernen.
1. Mittels der ID und den Daten der zu löschenden Tankstelle sendet der Dienstnutzer eine DEL-Abfrage an den DIenstgeber.
2. Der Dienstgeber überprüft, ob für die übergebene ID eine Liste existiert.
3. Verschiedene Optionen.
* **A** Ist dies nicht der Fall, wird eine Meldung zurückgegeben, die den Nutzer darauf hinweist und der Use Case ist beendet.
* **B** Ist dies der Fall gehts weiter mit 4.
4. Der Dienstgeber überprüft, ob sich die zu löschende Tankstelle in der Liste befindet.
5. Verschiedene Optionen
* **A** Ist dies nicht der Fall, wird eine Meldung zurückgegeben, die den Nutzer darauf hinweist und der Use Case ist beendet.
* **B** Ist dies der Fall gehts weiter mit 6.
6. Der Dienstgeber überprüft, ob die zu löschende Tankstelle die einzige in der Liste ist.
7. Verschiedene Optionen
* **A** Ist dies nicht der Fall, wird die Tankstelle aus der Liste entfernt. Es geht eiter mit 8. A
* **B** Ist dies der Fall wird die gesamte Liste gelöscht, um keinen Datenfriedhof zu verwalten. Es geht eiter mit 8. B
8. Verschiedene Optionen
* **A** Der Dienstgeber sendet eine Meldung, dass die Liste nun leer ist, also gelöscht wurde.
* **B** Der Dienstgeber sendet die aktualisierte Liste als Response an den Dienstnutzer, damit der Benutzer diese überprüfen kann.

### Use Case 5: Ändern der Favoritenliste
Ein Nutzer möchte seine Favoritenliste ändern.
1. Der Dienstnutzer sendet eine PUT Anfrage an den Dienstgeber und übermittelt dabei seine ID und sene geänderte Liste.
2. Der Dienstgeber überprüft, ob für die übergebene ID eine Liste existiert.
3. Verschiedene Optionen.
* **A** Ist dies nicht der Fall, wird eine Meldung zurückgegeben, die den Nutzer darauf hinweist und der Use Case ist beendet.
* **B** Ist dies der Fall gehts weiter mit 4.
4. Der Dienstgeber ersetzt die alte Liste durch die neue die vom Dienstnutzer übermittelt wurde.
5. Der Dienstgeber sendet die aktualisierte Liste als Response an den Dienstnutzer, damit der Benutzer diese überprüfen kann.