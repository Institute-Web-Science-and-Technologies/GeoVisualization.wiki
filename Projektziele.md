# Projektname: (Denkmaljagd)

Das Ziel dieses Projekts wird es sein, ein Spiel zu entwickeln, welches GPS-Koordinaten, verwendet. Es soll den Nutzern den momentanen Ort (z.B. Stadt-Teil) näher bringen. Es wird auf mobilen Geräten mit GPS-Funktion verwendet. Um es für die gängigen Betriebssysteme verwendbar zu machen, wird es als mobile Webseite entworfen.

## Spielkonzepte

Es werden Teams gebildet. Die Teams bekommen GPS-Koordinaten (z.B. von Sehenswürdigkeiten). Ist dies erreicht werden Ortsspezifische Fragen freigeschaltet. Diese sollte mit den dort verfügbaren Informationen beantwortbar sein. Eine Idee ist es die Fragen nach dem Muster von Dan Browns Roman "Illuminati" zu entwerfen und sich nicht unbedingt mit einer Internetrecherche beantworten lassen. Um einen gewissen Anspruch zu schaffen wird das Spiel auf Punkten gespielt, Korrektheit und Schnelligkeit beim beantworten spielt bei der Bewertung eine Rolle. Bei richtig beantworteten Fragen gibt es Bonuszeit bzw. Punkte. Die GPS-Koordinaten für das Spiel werden zunächst als Rundkurs, nach Tests vieleicht zufällig an die Teams ausgegeben. Das Spiel wird zunächst in einem "Storymodus" gespielt, der den Spielern eine fiktionales Szenario zwecks Motivation liefert.

**Optionale Features:**
* ein Monster (sich bewegende GPS-Koordinate) verfolgt die Teams, dem ausgewichen werden muss.
* zufällige Events zwischen den GPS-Koordinaten für Kurze Zeit (bringen Bonus)
* Powerups
* Projekt generalisieren um es ür beliebige Städte/Orte einsetzbar zu machen.
* Kneipenmodus (für Studenten)
* Adminoberfläche um das Spiel bequemer anzupassen.
* "Globale" Highscoreliste

##Technologien

Das Projekt wird mit JavaScript umgesetzt. Es wird ein NodeJS Server aufgesetzt. Es wird eine Datenbank (z.B. Couch-DB, Mongo-DB) zur Verwaltung der Daten. 


## Technische Umsetzung

Eine Person erstellt eine Spielsession mit Namen, die auf Wunsch Passwort geschützt ist. Dafür können sich verschiedene Teams mit Namen und ggf. Logo registrieren. Spiele werden nach einer festgelegten Zeit automatisch beendet.

##Daten

Potentielle Datenquellen:
* Touristeninformation Koblenz
* Stadtführer

Für spezifische Fragen werden die Denkmäler persönlich Besucht.

##Usecases

Schulklassen
 * sind zur Besichtigung in der Stadt und bekommen so Wissen vermittelt.

Studenten
 * sind neu in der Stadt
 * kennenlernen von anderen Studenten (z.B. Einsetzbar in der O-Phase)

##Vorgehensweise

* Aufsetzen der Server (NodeJS, Datenbank)
* Karteneinbindung auf der Website, mit GPS-Daten
* Fragenkatalog zusammenstellen (unabhängig vom Rest)
* Quizmodul implementieren (unabhängig vom Rest)
* Punkte/Ranking System implementieren
* Entwurf der grafischen Oberfläche (Framework?)




