Der Server ist ein Node.js-Server. Die Clients sind Android-Apps. 

Als Spielfeld kann beispielsweise der Uni-Campus dienen.

Szenarien sind ca. 20 min lange Spielrunden mit eigenen Regeln und Zielen. Es gibt zwei Teams, die in jedem Szenario gegeneinander antreten. Alternativ kann es auch Szenarios für mehrere Teams geben.

Ein Client versucht ein Spiel zu eröffnen, dazu sendet er dem Server ein PW und einen identifizierenden Namen.
Wurde ein Spiel erfolgreich eröffnet melden sich alle Clients als Spieler an. Jeder Spieler hat einen identifizierenden Namen. War die Anmeldung erfolgreich, tritt ein Spieler einem der beiden Teams bei.

Der Server hält eine Liste aller Clients. Diese Liste enthält die Positionen und den Zustand der Spieler. Der Zustand kann durch Interaktion mit virtuellen Objekten (z.B. Aufsammeln von Powerups) und anderen Spielern verändert werden. Ca. alle 0,1 sec informiert jeder Client den Server über seine Position. Der Server updatet die Liste und sendet dem Client die gesamte Liste. 

Eine weitere Liste enthält alle auf dem Spielfeld vorhandenen virtuellen Objekte, mit denen Spieler interagieren können. Auch diese Liste sendet der Sever dem Client. Löst z.B die Kollision eines Spielers mit einem Objekt ein Ereignis aus, updatet der Server die Listen und informiert alle Clients.

Empfängt ein Client diese Informationen, stellt er jenach Zustand und Szenario eine Auswahl der empfangenen Informationen dar (z.B. alle verbündeten und genügend nahen Spieler).

Alternativ kann der Server anhand des Zustands und des Szenarien auswählen, welche Informationen welchem Client übertragen werden.
