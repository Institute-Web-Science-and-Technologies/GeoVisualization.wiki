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

Welche zusätzlichen (auch nicht umgesetzte) Features bieten Smartphones vs Computerspiele vs "Kinderspiele"/Bewegungsspiele

Was gibts schon? haben wir was neu gemacht ? 

## Spielideen
### Umsetzung virtueller Spiele in der physischen Welt
Bsp: Snake, Capture the Flag

Zu jeder Spielidee: Popularität/Motivation (max 1 Satz), Regeln (grob), Nennung der Spielkozepte
### Integration einer virtuellen Welt in Bewegungsspiele
Bsp: Verstecken, Fangen?

## 2. Spielkonzepte
### Integration virtueller Objekte in die reale Umgebung
### Darstellung der realen und virtuellen Umgebung
### 2.4 Synchronisation zwischen mobilen Endgeräten
### 2.6 Kollision virtueller Objekte
### 2.5 Einsammeln von Objekten
### 2.7 Geschwindigkeitsmessung
### Mensch-Maschine-Kommunikation
### 2.3 Chat

## 3. Technische Lösungen
### 3.1 Positionsermittlung
#### LocationManager vs LocationClient
#### Genauigkeit 
GPS Genauigkeiten, Wlan (Google Location)
### Kollisionsabfrage
#### Kollisionsabfrage über Abstandsmessung
#### Kollisionsabfrage über Linienintersektion
### Kartendarstellung  mit Android
#### GoogleMaps vs OpenStreetMaps
### Server-Client-Kommunikation
#### Serverseitige vs Clientseitige Logik
#### Übersicht Server-Technologien
#### Umsetzung mit ZeroMQ
### Motion Capturing
### GUI

## 4. Implementation einer Beispielapp
### Spielidee
Warum Snake?
Beschreibung Snake
### Spiellogik
Detailierte Beschreibung
### Umgesetzte Features
Darstellung von Objekten auf der Karte

## 5. Fazit

## 6. Further Work
### Weitere Features
### Weitere Spiele
