# Dienstnutzer

Der Dienstnutzer nutzt den Port 8080 und ist somit unter der URL http://localhost:8080 erreichbar. 

Dort kann man die Pfade /optimal, /favtank /distance und /price aufrufen. 
Die Daten werden im Dienstnutzer an den Dienstgeber übergeben, der die Antwort wieder an den Dienstnutzer schickt. In der PUT /favtank Funktion findet ein publish für den Channel /favtank/* statt, der die Daten der Änderung weiter an den Client schickt. 


## Faye
Der DN Server verfügt unter anderem über einen SUB/PUB Kanal, der unter /favtank/* (*für nutzerID) erreichbar ist unter der URL http://localhost:8080. Für den Server wurde das NPM Modul Faye benutzt, dass ein simples SUB/PUB Framework bietet.

## Anleitung

1. Den Dienstgeber über node AbgabeMeilenstein2/Dienstgeber/server.js Aufrufen. Der Dienstnutzer ist nun unter http://localhost:3773 verfügbar. 
2. Den Dienstnutzer über node AbgabeMeilenstein2/Dienstnutzer/dienstnutzer.js aufrufen.Er ist nun verfügbar unter http://localhost:8080