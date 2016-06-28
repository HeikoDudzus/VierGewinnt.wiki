Welcome to the VierGewinnt wiki!

### ToDo Network
* Protokoll im GameServer implementieren (nur noch Kleinigkeiten)
* Protokoll (mit Zustandscache?) im _GameClient_ implementieren &#9745;

### ToDo GUI
* Eingabefelder für IP und Port des Servers und Button zum Verbinden (muss _verbinde(String pIP, int pPort)_ aufrufen)
* Eingabefeld für den Spielernamen und ein Button zum Anfragen (muss _gameClient.setzeNamen(name)_ aufrufen)
* Eingabefeld für die Darstellung der Antworten des Servers muss noch positioniert werden.
* JLabel für den Namen des Gegenspielers
* JLabel für den eigenen Namen (kann vom Server verändert werden)
* Statusanzeige, ob der Spieler an der Reihe ist (aktiv/passiv), vielleicht ein roter bzw. grüner Bereich
* Abfrage der Mausklicks mit Mouse-Adapter statt Schleifen (wie in Minesweeper) &#9745;

### _GameServer_
* Führt eine Warteschlange von Spielern im Zustand WAIT. &#9745;
* Testet bei jedem neuen Spieler, der in Zustand WAIT kommt, ob ein Gegenspieler vorhanden ist, und beginnt gegebenenfalls ein _VierGewinntSpiel_. Die Spiele werden in einer Liste gespeichert. &#9745;
* _processActive()_:
 * muss "MOVE"-Nachricht verarbeiten und an _VierGewinntSpiel_ schicken, Rückmeldung an Client senden: entscheidet, ob der anfragende Client dazu gerade durch den Zustand ACTIVE berechtigt ist. &#9745;
 * Falls nicht, sendet er eine Fehlermeldung gemäß Protokoll &#9745;
 * falls schon, gibt er den Zug an das _VierGewinnt_Spiel_ weiter, wartet auf Rückmeldung von _setzeSymbol()_, ändert ggf. den Zustand, meldet den Spielzug an die Clients und meldet die Zustände. &#9745;
 * muss überprüfen, ob aktiver Spieler gewonnen hat und in diesem Falle beide Clients informieren, evtl. Spiel beenden, aus Liste löschen, Clients in Zustand WAIT setzen, in die Warteschlange einfügen. &#9745;
 * muss überprüfen, ob letztes Feld belegt ist und das Spiel damit unentschieden ist, gegebenenfalls beide Clients informieren, Spiel beenden, aus Liste löschen, Clients in Zustand WAIT setzen, in die Warteschlange einfügen. &#9745;
* **Spiel beenden bei QUIT**
* **mit regulären Ausdrücken Spielernamen ohne Sonderzeichen erzwingen**

### _GameClient_ und _GUI_
* _GUI_ übergibt dem Konstruktor _GameClient()_ auch das Button-Array und ein Textfeld zur Ausgabe der Meldungen des Servers. &#9745;
* Konstruktor wird etwas unübersichtlich, vielleicht lieber noch ein paar Setter-Methoden schreiben:
 * Label für Namen des Gegenspielers
 * Ausgabefeld
 * Button-Array
* _GUI_ sollte nur noch Mausklicks auf Buttons verarbeiten. Die Änderung der Darstellung mit Farbe oder Beschriftung sollte von _GameClient_ aus erfolgen, weil der Gameclient auf Netzwerkereignisse reagieren kann. &#9745;
* _buttonsFreiGegeben_: Das sollte vom GameServer entschieden werden. Er verwaltet die Zustände ACTIVE und PASSIVE. GUI schickt einfach eine Anfrage an den GameServer und der entscheidet, ob der anfragende Client dazu gerade durch den Zustand ACTIVE berechtigt ist. 
 * Falls nicht, sendet er eine Fehlermeldung gemäß Protokoll &#9745;
 * falls schon, gibt er den Zug an das _VierGewinnt_Spiel_ weiter, wartet auf Rückmeldung von _setzeSymbol()_, ändert ggf. den Zustand, meldet den Spielzug an die Clients und meldet die Zustände. &#9745;
* Statusvariablen entfernen, stattdessen Rückmeldungen des Servers in die JLabels der GUI schreiben. &#9745;


### ToDo
* Anbindung der Datenbank an GameServer
* Klassendiagramme mit Java-Editor erzeugen
* Dokumentation der Methoden
* Protokoll um QUITs ergänzen
* Exceptions für
 * Netzwerkverbindung (GUI)
 * parseInt (GameClient und GameServer)
 * ?
* +SYMBOL kann raus aus Protokoll
* toString()-Methode für VierGewinntSpiel schreiben (siehe Minesweeper). Dann kann man das Spiel mit telnet spielen!
* Client und Server in zwei Projekte teilen und jeweils mit einer main-Methode versehen.
* Server an Interface binden?


