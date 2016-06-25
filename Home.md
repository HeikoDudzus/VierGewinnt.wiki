Welcome to the VierGewinnt wiki!

### ToDo Network
* abstrakte Klassen Server und Client einfügen
* Templates für GameServer und GameClient einfügen
* Protokoll im GameServer implementieren
* Aufrufe der Spiellogik aus dem GUI über Gameclient abwickeln (?)

### ToDo GUI
* Wir benötigen ein Textfeld für den Spielernamen und ein Rückmeldefeld, ob dieser Name noch frei ist.
* wir benötigen Textfelder für IP und Port des Servers.
* Ruth wollte, dass man den Spielernamen aus einer Liste wählen kann. Das müsste ebenfalls in der GUI implementiert werden. (Ich sehe das Problem von race conditions, wenn z.B. 3 Spieler gleichzeitig zyklisch ihren Gegenspieler auswählen. Alternative: Der Server weist paarweise einfach Gegenspieler zu)