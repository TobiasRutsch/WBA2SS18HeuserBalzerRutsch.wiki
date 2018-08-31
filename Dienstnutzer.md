# Dienstnutzer

Der Dienstnutzer nutzt den Port 8080 und ist somit unter der URL http://localhost:8080 erreichbar. 

Dort kann man die Pfade /optimal, /favtank /distance und /price aufrufen. 
Die Daten werden im Dienstnutzer an den Dienstgeber übergeben, der die Antwort wieder an den Dienstnutzer schickt. In der PUT /favtank Funktion findet ein publish für den Channel /favtank/* statt, der Die Daten der Änderung weiter an den Client schickt. 


## Faye
Der DN Server verfügt unter anderem über einen SUB/PUB Kanal, der unter /favtank/* (*für nutzerID) erreichbar ist unter dem Server http://localhost:8080. Für den Server wurde das NPM Modul Faye benutzt, dass ein simples SUB/PUB Framework bietet. 