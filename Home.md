Welcome to the VierGewinnt wiki!

### ToDo Network (Heiko)
* abstrakte Klassen Server und Client einfügen &#9745;
* Templates für GameServer und GameClient einfügen &#9745;
* Protokoll im GameServer implementieren **WIP**
* Klasse _VierGewinntSpiel_ muss die Spieler als Objekte der Klasse _Spieler_ verwalten, um deren Zustände ändern zu können. Auf diese Zustände greift der _GameServer_ zu, um den Kontext einer Client-Anfrage zu ermitteln und dem Client zu melden, dass er am Zug ist. **WIP** (Heiko)
 * Konstruktor _VierGewinntSpiel(Spieler pSpieler1, Spieler pSpieler2)_ schreiben &#9745;
 * Code review: Verwaltung des aktiven Spielers **WIP**
* Aufrufe an die Spiellogik aus dem GUI über Gameclient abwickeln (?)
* Frage klären, wie die GUI darüber informiert wird, dass der Spieler am Zug ist. Event handling? (Wie?) Wiederholte Abfrage? (Unschön)

### ToDo GUI (Lucia)
* Wir benötigen ein Textfeld für den Spielernamen und ein Rückmeldefeld, ob dieser Name noch frei ist.
* wir benötigen Textfelder für IP und Port des Servers.
* Ruth wollte, dass man den Spielernamen aus einer Liste wählen kann. Das müsste ebenfalls in der GUI implementiert werden. (Ich sehe das Problem von race conditions, wenn z.B. 3 Spieler gleichzeitig zyklisch ihren Gegenspieler auswählen. Alternative: Der Server weist paarweise einfach Gegenspieler zu)

### ToDo ohne zugewiesene Verantwortlichkeit
* Klasse _VierGewinntSpiel_ muss die Spieler als Objekte der Klasse _Spieler_ verwalten, um deren Zustände ändern zu können. Auf diese Zustände greift der _GameServer_ zu, um den Kontext einer Client-Anfrage zu ermittelnund dem Client zu melden, dass er am Zug ist. (siehe oben)
* Zustände als globale Konstanten