# 1.Einleitung

Dieses ATR Projekt ist eine Erweiterung von einem bestehenden Projekt mit einem kleinen Solarroboter. Dieser Roboter sucht den hellsten Punkt in einem Raum und richtet sich auf diesen Punkt wie eine Blume aus. Der Roboter soll so klein und robust sein, dass man ihn auf Messen und Vorträgen in der ganzen Welt mitnehmen kann. Der vorhandene Roboter ist aber noch nicht robust.

## 1.1 Solarroboter

Der Solarroboter ist ein selbstgebauter Hobbyroboter der nur 2 Rotationsachsen hat. Jede Achse kann sich nur um 90° drehen. Am Ende des Armes befindet sich eine Fläche mit 5 Lichtsensoren, diese Sensoren messen die Lichtstärke und 
geben somit die Drehrichtung an. 


Auf der Bodenplatte des Roboters befindet sich eine Platine mit einem Atmega8-Mikrocontroller, mit dem der Roboter gesteuert wird. Außerdem hat der Roboter einen 2 Zeilenbildschirm, auf dem Informationen angezeigt werden können. Zur Steuerung gibt es zwei Tasten.

## 1.2 Verteilung von den Aufgaben

Die Erweiterung des Projektes wurde in 4 Aufgabenbereiche aufgeteilt. Der erste Bereich befasst sich mit der Robustheit des Roboters. Für diesen Teil sollen neue, bessere Motoren angeschafft werden und ein neues Design soll entwickelt werden. Da man heutzutage die Bauteile mit einem 3D Drucker einfach drucken kann, wird alles was möglich ist mit einem 3D Drucker hergestellt.

Der zweite Bereich befasst sich mit der Portierung des alten Quellcodes auf den neuen Mikrocontroller. Der Grund dafür ist, dass der Speicher des alten Mikrocontroller voll ist und kann nicht mehr erweitert werden kann.

Der dritte behandelt die Kommunikation über eine Schnittstelle des Mikrocontrollers mit dem Computer. Die Schnittstelle  übergibt die Information des Roboters an den Computer und ermöglicht somit die Steuerung.

Im letzten Teilbereich wird die Erstellung eines 3D-Modells des Solarroboters behandelt. Dieses Model empfängt die Information von dem Roboter durch die Schnittstelle und zeigt die Stellung in 3D.

## 1.3 Gliederung 

Das folgende zweite Kapitel gibt eine Einführung in das Programm Unity 3D, dass für das 3D Modell des Roboters benutzt wurde. Dieses Programm enthält alle nötige Elemente wie Lichtquellen, geometrische Formen, Perspektiven auf die Szene und ist daher elementarer Bestandteil der hier entwickelten Anwendung.
 

Das dritte Kapitel beschreibt den Quellcode der Simulation. Hier wird beschrieben wie man auf die einzelnen Objekte zugreifen kann, um diese dann zu manipulieren. Auch findet man in diesem Kapitel die Beschreibung für die Kamerabewegung, die Objektsteuerung und die Schnittstelle zu dem echtem Roboter. 

In dem viertem Kapitel steht die Beschreibung von dem fertigem Programm. Dieses Kapitel beschreibt die einzelnen Funktionen und Einstellungen von der Simulation. 
