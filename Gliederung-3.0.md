# Implementation interaktiver Spiele auf mobilen Endgeräten

# Inhaltsverzeichnis

## 0. Abstract
Frage: Inwieweit ist es möglich interaktive Spiele, die VR und physische Welt vereinen, auf Smartphones oder Tablets umzusetzen?
Formulierung gewünschter Features; 
Evaluierung einzelner Technologien auf Einsetzbarkeit; 
Implementation von Beispielapps auf Android

## 1. Einleitung {Patrick}
erklärung was wir mit interaktiv meinen (Einbeziehung der physischen Umgebung)
Forschungsfrage: Hierzu wird insbesondere versucht die physische Welt in die virtuelle Welt und umgekehrt

VR?

"Augmented Reality" ?

Welche zusätzlichen (auch nicht umgesetzte) Features bieten Smartphones vs Computerspiele vs "Kinderspiele"/Bewegungsspiele ?
wie kann man das Smartphone in einem solchen Spiel einsetzen?
was ist der Mehrwert Smartphone einzusetzen?

Was gibts schon (Geocashing, Ingress) ? haben wir was neu gemacht ?

Warum Android ? 

Überblick folgende Kapitel

##2. Spielideen [1 Seite] {Jonas}
###2.1 Umsetzung virtueller Spiele in der physischen Welt
Bsp: Snake, Capture the Flag, Domination

Zu jeder Spielidee: Popularität/Motivation (max 1 Satz), Regeln (grob), Nennung der Spielkozepte
###2.2 Integration einer virtuellen Welt in Bewegungsspiele
Bsp: Verstecken, Fangen, Topfschlagen? (Anm.: "Nicht zu sehr Kindergeburtstag")

## 3. Spielkonzepte {Jonas}
[zu jedem Konzept: kurze Beschreibung, Links auf die benötigten technischen Lösungen]
###3.1 Integration virtueller Objekte in die physische Umgebung
###3.2 Darstellung der physischen und virtuellen Umgebung [in einer Karte]
### Kompass
### Arkustische und haptische Orientierungshilfen
### Synchronisation zwischen mobilen Endgeräten
### Kollision virtueller Objekte
### Einsammeln von Objekten
### Geschwindigkeitsmessung
### Mensch-Maschine-Kommunikation
### Chat

## 4. Technische Lösungen
[bei konkurrierenden Fetures empfehlen sich pro/contra-Tabellen
### 4.1 Positionsermittlung {Philipp, Malte}
#### LocationManager vs LocationClient
#### Genauigkeit 
GPS Genauigkeiten, Wlan (Google Location)

Genauigkeit testen, visuell aufbereiten
###4.2 Kollisionsabfrage {Nils}
#### Kollisionsabfrage über Abstandsmessung
#### Kollisionsabfrage über Linienintersektion {Martin}
###4.3 Kartendarstellung  mit Android {Patrick}
#### GoogleMaps vs OpenStreetMaps

###4.4 Server-Client-Kommunikation
#### Serverseitige vs Clientseitige Logik {Nils}
#### Übersicht Server-Technologien {Nils}
#### Umsetzung mit ZeroMQ {Malte, Martin}
###4.5 GUI {Philipp}
###4.6 Andere Sensorik {Patrick}
=> Hitze, Beschleunigungen, Ausrichtung
Warum GUI nicht mit Motion Capturing umgesetzt?
Umsetzung von Kompas und aktustischen und haptischen Orientierungshilfen (Benötigte Sensoren?).

## 5. Implementation von Beispielapps
###Snake {Martin}
#### Spielidee
Warum Snake?
Beschreibung Snake
#### Spiellogik
Detailierte Beschreibung
#### Umgesetzte Features
Darstellung von Objekten auf der Karte..
###Verstecken {Malte}
#### Spielidee
#### Spiellogik
#### Umgesetzte Features

## 6. Fazit {Nils}

##7. Ausblick {Alexandra}
[Alles was wir nicht mehr geschafft ahben umzusetzen)
### Weitere Features
Welche weiteren Features kann man aus den eingesetzten Sensoren noch rausholen?
(z.B. Geschwindigkeitsbegrenzung, verschiedenen Rollen(wahl), bewegte virtuelle Objekte (Quidditch?))

Welche weiteren Technologien gibt es?
(QR-Codes, "Beacons", 3D-Rendering in der Echtwelt etc)

Welche Features könnte man mit weiteren Sensoren/Technologien einbauen?

Inwiefern lässt sich so die Augmented Realitiy-Erfahrung verbessern?

### Weitere Spiele
Angesprochene Spiele die wir nicht umgesetzt haben. (z.B. Ameisen, CtF, interaktive Schnitzeljagd/Stadtführung mit kreativem Einsatz von Augmented Reality,andere Lernspiele?)
