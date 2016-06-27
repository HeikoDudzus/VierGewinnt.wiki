Welcome to the VierGewinnt wiki!

### ToDo Network
* abstrakte Klassen Server und Client einfügen &#9745;
* Templates für GameServer und GameClient einfügen &#9745;
* Protokoll im GameServer implementieren **WIP**
* Klasse _VierGewinntSpiel_ muss die Spieler als Objekte der Klasse _Spieler_ verwalten, um deren Zustände ändern zu können. Auf diese Zustände greift der _GameServer_ zu, um den Kontext einer Client-Anfrage zu ermitteln und dem Client zu melden, dass er am Zug ist. **WIP**
 * Konstruktor _VierGewinntSpiel(Spieler pSpieler1, Spieler pSpieler2)_ schreiben &#9745;
 * Code review: Verwaltung des aktiven Spielers (Gerrit? kennst den Code genauer?)
* Protokoll mit Zustandscache im _GameClient_ implementieren (Heiko)
* Aufrufe an die Spiellogik aus dem GUI über Gameclient abwickeln

### ToDo GUI
* Eingabefelder für IP und Port des Servers und Button zum Verbinden
* Textfeld für den Spielernamen und ein Rückmeldefeld, ob dieser Name noch frei ist
* Textfeld für die Darstellung der Antworten des Servers muss noch positioniert werden.
* Statusanzeige, ob der Spieler an der Reihe ist (aktiv/passiv)
* _setzeNeuesSpiel()_:
 * _GameServer_ initiiert Spiel &#9745;
 * _GUI_ fordert am Server neues Spiel an
* _spielerGewonnen(String str)_:
 * sollte umgewandelt werden in _spielerGewonnen()_ und nur den Status des Spielers abfragen, den die GUI repräsentiert.
* _setzeSymbol(int i, int j)_ kann problemlos an den _GameClient_ gestellt werden.
* Überlegung: In jedem GUI wird der eigene Spieler als gelb oder "X" gekennzeichnet, dann braucht neben dem Namen kein 
* Abfrage der Mausklicks mit Mouse-Adapter statt Schleifen (wie in Minesweeper)

### ToDo ohne zugewiesene Verantwortlichkeit
* Zustände als globale Konstanten (Interface) &#9745;

### _GameServer_
* Führt eine Warteschlange von Spielern im Zustand WAIT. &#9745;
* Testet bei jedem neuen Spieler, der in Zustand WAIT kommt, ob ein Gegenspieler vorhanden ist, und beginnt gegebenenfalls ein _VierGewinntSpiel_. Die Spiele werden in einer Liste gespeichert. &#9745;
* _processActive()_:
 * muss "MOVE"-Nachricht verarbeiten und an _VierGewinntSpiel_ schicken, Rückmeldung an Client senden: entscheidet, ob der anfragende Client dazu gerade durch den Zustand ACTIVE berechtigt ist. 
 * Falls nicht, sendet er eine Fehlermeldung gemäß Protokoll
 * falls schon, gibt er den Zug an das _VierGewinnt_Spiel_ weiter, wartet auf Rückmeldung von _setzeSymbol()_, ändert ggf. den Zustand, meldet den Spielzug an die Clients und meldet die Zustände.
 * muss überprüfen, ob aktiver Spieler gewonnen hat und in diesem Falle beide Clients informieren, evtl. Spiel beenden, aus Liste löschen, Clients in Zustand WAIT setzen, in die Warteschlange einfügen.
 * muss überprüfen, ob letztes Feld belegt ist und das Spiel damit unentschieden ist, gegebenenfalls beide Clients informieren, Spiel beenden, aus Liste löschen, Clients in Zustand WAIT setzen, in die Warteschlange einfügen.

### _GameClient_ und _GUI_
* _GUI_ übergibt dem Konstruktor _GameClient()_ auch das Button-Array und ein Textfeld zur Ausgabe der Meldungen des Servers. &#9745;
* _GUI_ sollte nur noch Mausklicks auf Buttons verarbeiten. Die Änderung der Darstellung mit Farbe oder Beschriftung sollte von _GameClient_ aus erfolgen, weil der Gameclient auf Netzwerkereignisse reagieren kann.
* _buttonsFreiGegeben_: Das sollte vom GameServer entschieden werden. Er verwaltet die Zustände ACTIVE und PASSIVE. GUI schickt einfach eine Anfrage an den GameServer und der entscheidet, ob der anfragende Client dazu gerade durch den Zustand ACTIVE berechtigt ist. 
 * Falls nicht, sendet er eine Fehlermeldung gemäß Protokoll
 * falls schon, gibt er den Zug an das _VierGewinnt_Spiel_ weiter, wartet auf Rückmeldung von _setzeSymbol()_, ändert ggf. den Zustand, meldet den Spielzug an die Clients und meldet die Zustände.

### _VierGewinntSpiel_
* Verwaltung des aktiven Spielers mit _Spieler_-Objekten, gesteuert vom GameServer. Dazu sollte _VierGewinntSpiel_ eine Methode _setzeAktivenSpieler(Spieler pSpieler)_ implementieren