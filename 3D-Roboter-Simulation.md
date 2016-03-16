# 4. 3D Roboter Simulation


Beim Start des Phototropi Simulators erscheint ein Einstellungsfenster (Abbildung 10). Hier kann man auswählen ob man den Simulator in Fullscreen öffnen will oder in einem Fenster. Um die Performance bei einem schwächeren Computer zu verbessern kann man hier auch die Grafikqualität heruntersetzen.

Im Input Tab kann man die Tastenbelegung ändern. Dafür muss man die gewünschte Funktion zweimal klicken und dann die gewünschte Taste drücken. Für eine Funktion kann man zwei Tasten belegen, wie z.B. horizontale Bewegung in Plus-Richtung: Pfeiltaste „Rechts“ und Taste „D“.

Nachdem alles eingestellt wurde, kann mit dem Drücken auf die Taste „Play!“ die Simulation gestartet werden. Die Einstellungen werden gespeichert und bei dem nächsten Start wieder übernommen. 
 
Abbildung 11 Phototropi Simulationsfenster
Das Simulationsfenster (Abbildung 11) ist das Hauptfenster in dem Programm. Es unterteilt sich in 5 Abschnitte. 

In dem ersten (1) Abschnitt wird das 3D Model gezeigt. Mit Rechtsklick + Mausbewegung oder durch berühren von zwei Fingern auf dem Touchscreen kann die Kamera gedreht werden. Die Knöpfe WASDRF bewegen die Kamera (die Tasten können sich je nach Einstellung unterscheiden). 

Der zweite (2) Abschnitt zeigt die Information über den Roboter. Im oberen Teil wird die Information über den Zustand des Roboters angezeigt. Servo 1 und 2 zeigt den Winkel in Grad in die sich der Roboter gedreht hat. Licht  zeigt die Lichtstärke von jedem Sensor. 

Im Abschnitt drei (3) werden die Knöpfe für Kamerabewegung gezeigt, für den Fall wenn die Tastatur nicht vorhanden ist, wie z.B. bei arbeiten mit einem Smartphone. 
 
Die Knöpfe im Abschnitt 4 sind für die Testbewegungen des Roboters zuständig. Diese Knöpfe funktionieren nur wenn der Roboter nicht verbunden ist. G0 (Gelenk 0) dreht den Servo, der auf der Bodenplatte angebunden ist. G1 dreht den zweiten Servo. Für diese Knöpfe gibt es die Tastenkombination: Auf dem Numpad – ‚0‘+‘+‘/‘-‘ um den ersten Servo zu bewegen und ‚1‘+‘+‘/‘-‘ um den Zweiten zu bewegen. 

In dem verbleibenden Abschnitt 5 befinden sich die Knöpfe „Connect“ und „Exit“. Mit dem „Exit“ Knopf kann man die Anwendung schließen (es ist bequemer wenn das Programm im Fullscreen gestartet wurde). Der „Connect“ Knopf öffnet das Verbindungsmenu (Abbildung 12), dass die Einstellungen für die Schnittstelle enthält. 


Um die Simulation mit dem Roboter zu verbinden, wird im Hauptfenster der „Connect“ Knopf gedrückt. Dann wird im Verbindungsmenu der Port auswählt (der Port soll kleiner als COM10 sein) mit dem eine Verbindung hergestellt werden soll. Im Dropdown Menü Connect muss „True“ ausgewählt werden um die Verbindung zu starten. Wenn die Verbindung getrennt werden soll, dann muss Connection „False“ gestellt werden.

Im rechten Teil werden die angehende und ausgehende Information und die Übertragungsfehler gezeigt.
