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

Welche zusätzlichen (auch nicht umgesetzte) Features bieten Smartphones vs Computerspiele vs "Kinderspiele"/Bewegungsspiele ?
wie kann man das Smartphone in einem solchen Spiel einsetzen?
was ist der Mehrwert Smartphone einzusetzen?

Was gibts schon (Geocashing, Ingress) ? haben wir was neu gemacht ?

Warum Android ? 

Überblick folgende Kapitel

##2. Spielideen [1 Seite] {Jonas}
### Umsetzung virtueller Spiele in der physischen Welt
Bsp: Snake, Capture the Flag, Domination

Zu jeder Spielidee: Popularität/Motivation (max 1 Satz), Regeln (grob), Nennung der Spielkozepte
### Integration einer virtuellen Welt in Bewegungsspiele
Bsp: Verstecken, Fangen, Topfschlagen?

## 3. Spielkonzepte {Jonas}
[zu jedem Konzept: kurze Beschreibung, Links auf die benötigten technischen Lösungen]
### Integration virtueller Objekte in die physische Umgebung
### Darstellung der physischen und virtuellen Umgebung [in einer Karte]
### Kompass
### Arkustische und haptische Orientierungshilfen
### 2.4 Synchronisation zwischen mobilen Endgeräten
### 2.6 Kollision virtueller Objekte
### 2.5 Einsammeln von Objekten
### 2.7 Geschwindigkeitsmessung
### Mensch-Maschine-Kommunikation
### 2.3 Chat

## 4. Technische Lösungen
[bei konkurrierenden Fetures empfehlen sich pro/contra-Tabellen
### 3.1 Positionsermittlung {Philipp, Malte}
#### LocationManager vs LocationClient
#### Genauigkeit 
GPS Genauigkeiten, Wlan (Google Location)

Genauigkeit testen, visuell aufbereiten
### Kollisionsabfrage {Nils}
#### Kollisionsabfrage über Abstandsmessung
#### Kollisionsabfrage über Linienintersektion {Martin}
### Kartendarstellung  mit Android {Patrick}
#### GoogleMaps vs OpenStreetMaps

### Server-Client-Kommunikation
#### Serverseitige vs Clientseitige Logik {Nils}
#### Übersicht Server-Technologien {Nils}
#### Umsetzung mit ZeroMQ {Malte, Martin}
### GUI {Philipp}
### Andere Sensorik {Patrick}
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
### Weitere Features
Augmented Realitiy (QR-Codes,ect)

### Weitere Spiele
Angesprochene Spiele die wir nicht umgesetzt haben.
