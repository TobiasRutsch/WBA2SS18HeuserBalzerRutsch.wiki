## Favtank
Um die Liste der Favoritentankstellen aktuell zu halten müssen die Daten der Tankstellen in regelmäßigen Abständen von der Tankerkönig API bezogen und für die Clients gepublisht werden. Demnach sollen die die Clients ein subscribe für die jeweiligen Listen durchführen.

**Publish: /favtank/** - alle favoritenlisten werden aktualisiert

**Subscribe: /favtank/*** - die EINE Liste die dem Client und somit Benutzer zugeordnet ist wird aktualisiert

Es stellt sich die Frage wie sinnvoll ein Pub/Sub-System hier ist, da bei jeder Anfrage der Favoritenliste sowieso eine Anfrage an die Takerkönig API gemacht und somit der aktuelle Preis geholt wird. 
Trotzdem kann ein Pub/Sub-System hier Sinn machen, um die Grundlage für spätere Funktionen zu schaffen. (wie z.b Pushup-Notification wenn der Preis einer Tankstelle aus der Favoritenliste unter einen bestimmten Wert fällt.)