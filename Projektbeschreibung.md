# Beschreibung

Ziel dieses Projektes ist es einen Prototyp eines Spiel (App) zu entwickeln, welches mittels Smartphone über einen GPS-Sensor gespielt wird. Die Entwicklung findet auf Android statt. Zwei Teams treten in verschiednen Szenarien gegeneinander an, die für ca. 20-30 Spieler angelegt sind. Es wird Sessions geben, die von Spielern erstellt werden und auf einem Server aufgelistet sind. Diesen Sessions können dann Spieler beitreten und sich für ein Team entscheiden. Sind genug Spieler vorhanden, kann die Session gestartet werden. Verschiedene Szenarien werden gespielt und die Leistung der Teams wird bewertet. Am Ende gibt es ein Gewinner-Team.

# Ablauf
Der Nutzer startet das Spiel. Zu Beginn bekommt der Nutzer eine ID zugeschrieben und kann einen Nickname wählen. Nun hat er die wahl eine neue Session anzulegen oder einer Session beizutreten. Wird eine Session erstellt, kann der Nutzer einen Namen und ein Passwort festlegen oder die Session "offen" lassen, so das zufällige Spieler beitreten können. Der Session wird eine ID zugewissen. Diese Daten kann der Ersteller anderen Nutzern zukommen lassen, damit sie dem Spiel beitreten können. Der Nutzer kann sich nun für eines von zwei Teams entscheiden. Haben sich genug Nutzer eingefunden, kann das Spiel gestartet werden. Hierzu erfolgt ein Mehrheitsvotum wer bereit ist um die Session zu starten. Sind über die Hälfte der Spieler bereit kann ein Startcountdown erzwungen werden, falls Nutzer bereit sind, startet das Spiel direkt. Nun beginnt die Basisgründungsphase.

Die Teams bekommen Vorschläge, wo sie ihre Basis gründen können. Dies sind POIs mit GPS-Koordinaten aus einer Open-Data-Source, in der Regel Sehenswürdigkeiten. An dem Punkt, an dem sich die meisten Teammitglieder versammeln wird zur Basis. Hierbei kann sich in einem Teamchat organisiert werden. Sind bei Basen gegründet, werden verschiedene Szenarien rundenweise gespielt.

# Anwendugsfalldiagramm (Vorläufiger Entwurf)
Diagramm mit App als Focus

![alt text](https://raw.githubusercontent.com/Institute-Web-Science-and-Technologies/GeoVisualization/master/Pflichtenheft/UML/Anwendungsfalldiagram/Anwendungsfalldiagramm.png "Anwendungsfalldiagramm")

# HUD Skizze
Ein grober Entwurf eines Head-up Display
![alt text](https://raw.githubusercontent.com/Institute-Web-Science-and-Technologies/GeoVisualization/master/Pr%C3%A4sentationen/Skizzen/HUD.png "HUD")

# Komponenten

**Kernkomponenten:**

1. Kommunikation
    1. Möglichkeit der Teams untereinander zu kommunizieren (Textchat)
    2. Übermittlung der GPS-Positionen von anderen Mitspielern, und virtuellen Objekten

2. Kartenabhängie Komponenten
   1. Anzeigen der Karte des Spielgebietes
   1. Anzeigen der Basen (Client)
   2. Anzeigen des Zielobjektes (z.B. Flagge)
   3. Anzeigen der aktuellen Positionen der Teammitglieder
   4. Distanzmessung zu POIs (Spieler, Basen, virtuelle Objekte) zwecks Interaktionsaktionsmöglichkeiten
     * anderen Spieler angreifen
     * Basis einnehmen
     * Virtuelle Objekte

3. Virtuelle Objekte
   1. Spieler haben die möglichkeit virtuelle Objekte (z.B. Flagge) aufzusammeln
   2. Virtuelle Objekte bewegen sich (z.B. durch Spieler) auf der Karte
   3. Manuelles setzten von virtuellen Objekten durch z.B. den Session eröffner (Zusatzkomponenten)

4. Klassenwahl (Zusatzkomponente)
  1. Möglichkeit zwischen verschiedenen Klassen zu wählen, mit unterschiedlichen Fähigkeiten

5. Mauerbau (Zusatzkomponente)
  1. Plazieren eines Mauerknoten
  2. Ziehen einer Mauerwand zwischen zwei Knoten und Interaktionsmöglichkeiten als virtuelles Hindernis
  3. "Kollisionsabfrage" ob Spieler Mauer berührt bzw. durchschritten hat

6. Geschwindikeitsmessung (Zusatzkomponente)
  1. Verlust eines Objektes (z.B. Flagge) wenn man sich zu schnell damit bewegt.

7. Power-Ups (Zusatzkomponente)
  1. Aufsammeln und verwenden von Power-Ups
  2. Manipulation von verschiedenen Objekten, Bedingungen während eines Szenarios

8. Erweiterte Kommunikation
  1. Pingen, einblenden von Positionen

9. Navigation
 1. Navigationspfeil
 2. Sonarscan
 3. GPS-Koordinaten einfach als Punkte anzeigen

# Szenarien
Zunächst wird erst einmal das Szenario "Capture the Flag" realisiert. Die weiteren Szenarien sind erst mal Optional. Die Nummern unter Komponenten beziehen sich auf die oben genannten.
### Capture the Flag
####Komponenten
1. Vollständig
2. Vollständig
3. Vollständig
4. Nein
5. Nein
6. Vollständig

####Beschreibung:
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


### Ameinsenrunde
####Komponenten

1. Vollständig
2. Vollständig
3. Vollständig
4. Vollständig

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


### "Einkreisen", -mauern
####Komponenten
1. Vollständig
2. Vollständig
3. Vollständig
4. Nein
5. Vollständig
8. Vollständig

####Beschreibung:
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

## Szenarienmodul
Ein grober Entwurf, aus welchen Modulen sich ein Szenario zusammmensetzen kann, um später einfacher neue Szenarienarten generieren zu können.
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

#Systeme (UNDER CONSTRUCTION)
Das Projekt teilt sich in 2 Systme mit unterschiedlichen Funktionalitäten auf.
**Client**
1. Technologien:
   * Android-App
   * MAP(DO-TO)

2. Funktionalitäten
   * GUI
   * ....

**Server**
1. Technolgien:
   * TODO

2. Funtionalitäten
   * Bereitstellen eines Chats
   + ....

#Zeitplan
![alt text](https://raw.githubusercontent.com/Institute-Web-Science-and-Technologies/GeoVisualization/master/Pflichtenheft/Zeitplan_Dummy.png "Zeitplan_Dummy")