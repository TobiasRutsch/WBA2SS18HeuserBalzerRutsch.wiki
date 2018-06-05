### Use Case 1: Hauptfunktion

Ein Nutzer möchte Tanken und nutzt die Anwendung, um die für ihn optimale Tankstelle(n) zu finden.
1. Der Nutzer legt im Vorfed fest welchen Kraftstoff er benötigt.
2. Der Dienstnutzer sendet eine Anfrage an den Dienstgeber und übermittelt dabei den Standort und den benötigten Kraftstoff des Nutzers
3. Der Dienstgeber nutzt die Tankerkönig API, um anhand des Standort des Dienstnutzers alle Tankstellen im relevanten Bereich (muss noch definiert werden z.b 10 km Umfeld) zu erhalten.
4. Der Dienstgerber ermittelt zu allen in Frage kommenden Tankstellen die Straßendistanz mittels GoogleMaps API
5. Anhand der Straßendistanz und de Durchschnittverbrauchs berechnet der Dienstgeber den ungefähren Kraftstoffverbrauch, der benötigt wird um die einzelnen Tankstellen anzufahren.
6. Anhand der Verbrauchs für die Anfahrt und des Preises ermittelt der Dienstgeber die Tankstellen mit dem niedrigsten Gesamtpreis aus Fahrtkosten und Literpreis
7. Der Dienstgeber gibt z.B die Top 3 der Tankstellen mit den relevanten Informationen wie Distanz, Literpreis und Gesamtpreis (vllt. sogar Mindesttankmenge damit diese die günstigste ist) als Response an die Anfrage des Dienstnutzers zurück.
8. Der Dienstnutzer gibt die Liste mit allen relevanten Daten an den Benutzer aus.

### Use Case 2: Anlegen einer Favoritenliste/ Hinzufügen von weiteren Tankstellen
Ein Benutzer möchte eine Liste erstellen, in der eine kurze Übersicht über eine oder mehrere Tankstellen hat, die er schnell aufrufen kann oder der Liste eine weitere Tankstelle hinzufügen.
1. Jedem Dienstnutzer wird eine ID zugewiesen über die der Benutzer Zugriff auf seine eigene Liste hat.
2. Mit der ID und den Daten der Tankstelle, die hinzugefügt werden soll wird eine POST-Anfrage an den Dienstgeber gestellt.
3. Dieser überprüft ob bereits eine Favoritenliste zur übermittelten ID existiert.
4. * A  Ist dies nicht der Fall, wird die Liste angelegt. 
* B Ist dies der Fall, geht es weiter mit 5.
5. Der Dienstgeber prüftob sich die Tankstelle bereits in der Favoritenliste befindet.
6. 1. Ist das der Fall, wird eine Meldung zurückgesendet die den Benutzer darauf hinweißt und der USe Case ist abgeschlossen.
6b. Ist das nicht der Fall, geht es weiter mit 7.
7. Die Tankstelle wird der Favoritenliste des Nutzers hinzugefügt.
8. Der Dienstgeber antwortet auf den POST-Request mit der aktualisierten Liste damit der Nutzer diese nch einmal überprüfen kann.

### Use Case 3: Anfordern der Favoritenliste
Ein Benutzer möchte die aktuellen Daten der Tankstellen sehen, die sich in seiner Favoritenliste befinden.
1. Mittels der ID sendet der Dienstnutzer eine GET-Anfrage an den Dienstgeber.
2. Dieser überrüft mittels der ID, ob eine Liste für den Benutzer existiert.
3a. Ist dies nicht der Fall, wird eine Statusmeldung an den Dienstnutzer gesendet um diesen darauf hinzuweisen und der USe Case ist abgeschlossen.
3b. Ist dies der Fall, werden die aktuellen Daten zu den Takstellen aus der Favoritenliste ittels Tankerkönig API abgerufen und als Response an den Dienstnutzer gesendet.