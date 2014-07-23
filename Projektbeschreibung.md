# Beschreibung

Ziel dieses Projektes ist es ein Spiel zu entwickeln, welches mittels Smartphone über einen GPS-Sensor gespielt wird. Die Entwicklung findet auf Android statt. Zwei Teams treten in verschiednen Szenarien gegeneinander an, die für ca. 20-30 Angelegt sind. Es wird Sessions geben, die von Spielern erstellt werden und auf einem Server aufgelistet sind. Diesen Sessions können dann Spieler beitreten und sich für ein Team entscheiden. Sind genug Spieler vorhanden, kann die Session gestartet werden. Verschiedene Szenarien werden gespielt und die Leistung der Teams wird bewertet. Am Ende gibt es ein Gewinner-Team.

# Ablauf
Der Nutzer startet das Spiel. Zu Beginn bekommt der Nutzer eine ID zugeschrieben und kann einen Nickname wählen. Nun hat er die wahl eine neue Session anzulegen oder einer Session beizutreten. Wird eine Session erstellt, kann der Nutzer einen Namen und ein Passwort festlegen oder die Session "offen" lassen, so das zufällige Spieler beitreten können. Der Session wird eine ID zugewissen. Diese Daten kann der Ersteller anderen Nutzern zukommen lassen, damit sie dem Spiel beitreten können. Der Nutzer kann sich nun für eines von zwei Teams entscheiden. Haben sich genug Nutzer eingefunden, kann das Spiel gestartet werden. Hierzu erfolgt ein Mehrheitsvotum wer bereit ist um die Session zu starten. Sind über die Hälfte der Spieler bereit kann ein Startcountdown erzwungen werden, falls Nutzer bereit sind, startet das Spiel direkt. Nun beginnt die Basisgründungsphase.

Die Teams bekommen Vorschläge, wo sie ihre Basis gründen können. Dies sind POIs mit GPS-Koordinaten aus einer Open-Data-Source, in der Regel Sehenswürdigkeiten. An dem Punkt, an dem sich die meisten Teammitglieder versammeln wird zur Basis. Hierbei kann sich in einem Teamchat organisiert werden. Sind bei Basen gegründet, werden verschiedene Szenarien rundenweise gespielt.

# Komponenten

**Kernkomponenten:**

1. Textchat
   * Möglichkeit der Teams untereinander zu kommunizieren (Client)

2. GPS-Abhängige Komponenten
   * Anzeigen der Basen (Client)
   * Anzeigen des Zielobjektes (z.B. Flagge) (Client)
   * Anzeigen der aktuellen Positionen der Teammitglieder (Client)
   * Distanzmessung zu POIs (Spieler, Basen virtuelle Objekte) zwecks Interaktionsaktionsmöglichkeiten

3. Virtuelle Objekte
   * Spieler haben die möglichkeit virtuelle Objekte (z.B. Flaggge) aufzusammeln (Client)
   * Virtuelle Objekte bewegen sich (z.B. durch Spieler) auf der Karte


**Zusatzkomponenten**

## Szenarien
Zunächst wird erst einmal das Szenario "Capture the Flag" realisiert. 
### Capture the Flag (c)
####Modi:
#####Einzelflagge
* Jedes Team hat eine Basis
* Auf der Karte erscheint eine Flagge (ungefähr gleicher Abstand zu beiden Basen)
* Ziel ist es diese aufzunehmen und in die eigene Basis zu bringen
* Jeder Spieler kann dem gegnerischen Team die Flagge abnehmen. Diese spawnt dann wieder an einem Punkt zwischen den beiden Basen
* Die Flagge (und somit auch der Flaggenträger) ist dauerhaft für alle Spieler sichtbar
* Bewegt sich der Flaggenträger zu schnell, verliert er die Flagge und diese spawnt wieder

#####Jedes Team hat eine eigene Flagge
* Jedes Team hat eine Basis
* Jedes Team besitzt eine Flagge, die in der eigenen Basis stationiert ist
* Die Flaggen beider Teams sind dauerhaft auf der Karte sichtbar
* Ziel ist es die gegnerische Flagge in die eigene Basis zu bringen, während sich die eigene Flagge auch im Besitz des eigenen Teams befindet
* Wurde die eigene Flagge zurückerobert, landet sie sofort wieder in der eigenen Basis
* Bewegt sich der Flaggenträger zu schnell, verliert er die Flagge und sie landet wieder in der gegnerischen Basis

####Komponenten:
* GPS:
 * Der Server empfängt durchgehend die GPS-Positionen der Spieler
 * Die eigene und gegnerische Basis ist für jeden Spieler sichtbar
 * Man sieht die GPS-Positionen der eigenen Teammitglieder, jedoch nicht die der Gegner
 * Die Flaggen (und somit auch die Flaggenträger) sind dauerhaft auf der Karte sichtbar
 * Es wird die Bewegungsgeschwindigkeit der Flaggenträger gemessen
 * Es werden Abstandsmessungen zwischen Flaggen (Flaggenträgern) und Spielern durchgeführt
* Chat:
 * Man hat die Möglichkeit mit eigenen Teammitgliedern per Chat zu unterhalten
* GUI:
 * Zum Aufnehmen einer Flagge muss ein Button gedrückt werden
 * Zum Abnehmen der eigenen Flagge von den Gegnern muss ebenfalls ein Button gedrückt werden
 * Es werden Warnungen ausgegeben, wenn eine Flagge gestohlen wurde
 * Weiterhin wird angezeigt, wenn eine Flagge zurückerobert wurde
* Powerups (Shop)
 * Man erkennt für eine kurze Zeit die Positionen der gegnerischen Spieler
 * Man darf sich für eine kurze Zeit schneller als die maximal zulässige Bewegungsgeschwindigkeit bewegen, wenn man die Flagge trägt

### Area Control
* Klassisches Domination
* Teams können Punkte auf der Karte einnehmen, werden dafür mit Punkten pro Zeit belohnt
* Denkbar sind folgende Modis:
 * Einnahme durch Überzahl
 * Einnahme durch mini-CTF, sprich man bringt einen virtuellen Gegenstand zurück zur Basis, dann gehört einem der Punkt, bis der Gegner das gleiche macht.

#####Komponenten:
* GPS
 * Der Server empfängt durchgehend die Position aller Spieler
 * Der Server sendet einmal am Anfang der Runde die Position aller Einnahme-Punkte und updated, wenn ein Team einen Punkt einnimmt
 * Die Smartphones senden das Team an den Server, wenn ein Punkt übernommen wird
 * Die Smartphones berechnen die Distanz zu Einnahme-Punkten und senden an den Server, wenn die Person nah genug zum Einnehmen ist
*GUI
 * Die GUI stellt die Position aller Einnahme-Punkte dar
 * Die GUI zeigt alle verbündeten Spieler an
 * Die GUI stellt für jeden Punkt da, von welchem Team er kontrolliert wird
* Chat:
 * Man hat die Möglichkeit mit eigenen Teammitgliedern per Chat zu unterhalten

### Ameinsenrunde
* Jeder wählt eine Rolle, entweder Arbeiterin oder Kriegerin. Im eigenen "Bau", der eigenen Basis kann man seine Rolle beliebig ändern.
* Rollen und Positionen der Spieler sind für alle sichtbar.
* In der Mitte des Spielfelds gibt es ca. drei "Futterquellen". Läuft eine Arbeiterin zu einer Futterquelle und dann zurück zum Bau, werden ihrem Team Punkte gutgeschrieben.
* Befindet sich eine feindliche Kriegerin in der Nähe einer Arbeiterin aber keine verbündete Kriegerin, muss die Arbeiterin zurück zum Bau gehen, bevor sie weiterspielen darf.
* Alternativ:
 * Futterquellen werden versetzt, nachdem eine Arbeiterin sie besucht hat.
 * Rollenwechsel kann kostenpflichtig sein.
* Zusätzliche Rollen:
  * Erreicht eine Arbeiterin den feindlichen Bau wird sie zur Königin, sie kann jetzt alle Ameisen ausschalten.
  * Drohnen sehen für die Gegner aus wie Arbeiterinnen, können Arbeiterinnen ausschalten, werden aber von Kriegerinnen ausgeschaltet.

####Komponenten:

* GPS:
 * Der Server empfängt durchgehend die GPS-Positionen der Spieler
 * Die eigene und gegnerische Basis ist für jeden Spieler sichtbar 
 * Man sieht die GPS-Positionen aller Spieler und deren Rolle (evtl. erst, wenn sie in der Nähe sind)
 * Die Königin ist immer für alle sichtbar
 * Es werden Abstandsmessungen zwischen gegnerischen Kriegern zu Arbeitern durchgeführt

* Chat:
 * Man hat die Möglichkeit mit eigenen Teammitgliedern per Chat zu kommunizieren
* GUI:
 * Zum Aufnehmen einer Nahrung (Arbeiter) muss ein Button gedrückt werden
 * Zum "Ausschalten" einer gegnerischen Ameise (Krieger) muss ebenfalls ein Button gedrückt werden
 * Es wird eine Warnung ausgegeben, wenn eine Ameise zur Königin wird
* Powerups (Shop)
 * Drohne
 * Kein Versetzen der Futterstelle
 * mehr Nahrung gleichzeitig tragen


### "Einkreisen", -mauern (a)
####Modi:
* Personen:
 * ein Team (Fänger) hat die Aufgabe das andere Team (Läufer) einzufangen
 * das Fänger-Team muss, Mauerknoten einsammeln. Je nach Teamgröße könnte dies wegfallen
 * Um einen Mauerknoten zu plazieren muss ein Fänger-Mitglied an der gewünschten Stelle sein
 * sind mehere Knoten plaziert, können gerade verlaufende Verbindungen zwischen den Knoten gezogen werden
 * steht eine solche Mauerwand werden die Mitglieder des Läufer-Teams gewarnt, sollten sie sich einer Mauerwand nähern. die genaue Position ist für das Läufer-Team erst mal nicht zu sehen
 * berührt ein Läufer die Mäuer gilt er als Ausgeschieden, seine Letze Position wird für alle sichtbar auf der Karte angezeigt.
 * gelingt es dem Mauerteam ein geschlossenes Vieleck zu erzeugen gelten alle Läufer, die sich noch darin befinden als Ausgeschieden.
 * dieser Modus ist Zeitlich begrenzt
 * Am Ende der Runde werden Punkte vergeben. Je nachdem wieviele eingefangen bzw. noch Frei sind
* Rettung:
 * Läufer müssen vorgebenes Ziel erreichen
 * Fänger müssen die Zugang dazu verhindern
 * sonst wie oben

####Komponenten
* GPS
 * Der Server benötigt permanent die GPS-Koordinaten der Spieler
 * Die beiden Teams sehen sich nicht
 * Mauerknoten sind virtuelle Objekte auf der Karte
 * Mauerwände können über Vektoren verfasst werden
 * die Verknüpfungen der Mauerknoten sind dem Server bekannt
 * Es werden "Kollisionsabfragen" zwischen Läufer und Mauer gemacht
 * Entsteht ein "Mauer-Vieleck" muss innerhalb der Fläche geprüft werden, ob sich dort ein Läufer Befindet
* Chat
 * Teams können sich untereinander in einem Textchat organisieren
 * Möglichkeit Positionen zu Pingen, ggf. Ernennung eines Anführers der der spezielle 
Teamziele zuweist
* GUI
 * Anzeige der zur Verfügung stehenden Mauerknoten
 * Button zum Plazieren der Mauerknoten mit zusätzlicher Abfrage ob Mauerknoten hier plaziert werden soll
 * Anzeige eines Warnhinweis, wenn Läufer nahe an einer Mauer
* Power-Ups
 * Mauer für kurze Zeit sichtbar
 * Mauerknoten Zerstören
 * Mauerwände für kurze Zeit passierbar
 * für kurze Zeit Positionen des Gegnerteams sicht

## Features

* Mauern bauen (a)
* Open Data (b)
* Geschw. Messung (c)
* Bleep unter Zug (d)
* Gruppenchat (e)


##Events
### Ausweichen (Evade)
Die Teams dürfen sich nicht bis auf einen gewissen Radius nähern. Die Positionen des anderen Teams werden nur kurz angezeigt. Wenn sich die Teams begegnen gibt es Strafen (Noch zu diskutieren). Powerups können die Anzeigezeit des Anderen Teams verlängern.

# Spielemodul
1. POI
  * Personen
  * Sehenswürdigkeiten
    * Basen
  * Gegenstände
    * Nahrung (Ameisenrunde)
    * Fahne (Capture the Flag)
    * Power-Ups
    * Virtuelle Objekte (z.B. Mauern)
2. Fähigkeiten
  * Mauern bauen
  * Gegnererische Spieler schlagen (virtuell)
  * Objekte tragen
3. Chat
4. Sichtbarkeit der Spieler
5. Navigationsarten
   * Position direkt anzeigen
   * Ping
   * Navigationspfeile