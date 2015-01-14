# Implementation interaktiver Spiele auf mobilen Endgeräten

# Inhaltsverzeichnis

## 0. Abstract
Frage: Inwieweit ist es möglich interaktive Spiele, die VR und physische Welt vereinen, auf Smartphones oder Tablets umzusetzen? 
Formulierung gewünschter Features; 
Evaluierung einzelner Technologien auf Einsetzbarkeit; 
Implementation von Beispielapps auf Android

## 1. Einleitung
erklärung was wir mit interaktiv meinen (Einbeziehung der physischen Umgebung)

VR?

Welche zusätzlichen (auch nicht umgesetzte) Features bieten Smartphones vs Computerspiele vs "Kinderspiele"/Bewegungsspiele ?
wie kann man das Smartphone in einem solchen Spiel einsetzen?
was ist der Mehrwert Smartphone einzusetzen?

Was gibts schon (Geocashing, Ingress) ? haben wir was neu gemacht ?

Warum Android ? 

Überblick folgende Kapitel

##2. Spielideen
### Umsetzung virtueller Spiele in der physischen Welt
Bsp: Snake, Capture the Flag

Zu jeder Spielidee: Popularität/Motivation (max 1 Satz), Regeln (grob), Nennung der Spielkozepte
### Integration einer virtuellen Welt in Bewegungsspiele
Bsp: Verstecken, Fangen?

## 3. Spielkonzepte
[zu jedem Konzept: kurze Beschreibung, Links auf die benötigten technischen Lösungen]
### Integration virtueller Objekte in die physische Umgebung
### Darstellung der physischen und virtuellen Umgebung [in einer Karte]
### Kompass
### [Weitere] Arkustische und visuelle Orientierungshilfen
### 2.4 Synchronisation zwischen mobilen Endgeräten
### 2.6 Kollision virtueller Objekte
### 2.5 Einsammeln von Objekten
### 2.7 Geschwindigkeitsmessung
### Mensch-Maschine-Kommunikation
### 2.3 Chat

## 4. Technische Lösungen
[bei konkurrierenden Fetures empfehlen sich pro/contra-Tabellen
### 3.1 Positionsermittlung
#### LocationManager vs LocationClient
#### Genauigkeit 
GPS Genauigkeiten, Wlan (Google Location)

Genauigkeit testen, visuell aufbereiten
### Kollisionsabfrage
#### Kollisionsabfrage über Abstandsmessung
#### Kollisionsabfrage über Linienintersektion
### Kartendarstellung  mit Android
#### GoogleMaps vs OpenStreetMaps
### [Motion Capturing?] Ausrichtungs-Sensor
### Server-Client-Kommunikation
#### Serverseitige vs Clientseitige Logik
#### Übersicht Server-Technologien
#### Umsetzung mit ZeroMQ
### GUI
### Motion Capturing
=> GUI ist besser

## 5. Implementation von Beispielapps
###Snake
#### Spielidee
Warum Snake?
Beschreibung Snake
#### Spiellogik
Detailierte Beschreibung
#### Umgesetzte Features
Darstellung von Objekten auf der Karte..
###Verstecken
#### Spielidee
#### Spiellogik
#### Umgesetzte Features

## 6. Fazit

##7. Ausblick
### Weitere Features
### Weitere Spiele
