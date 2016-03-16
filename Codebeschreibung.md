#3 Codebeschreibung

In diesem Abschnitt werden für das Projekt wichtige Skripte und Funktionen beschrieben.

##3.1 Objekt zugriff

Im Unity kann man auf die Objekte in der Szene mit Hilfe der Funktionen GetComponent, GetComponentInChildren und GetComponentInParent zugreifen. Dadurch können aber manchmal sehr lange und unübersichtliche Aufrufe entstehen wie z.B. GetComponentInChildren(„GameObjekt“).GetComponentInChildren(„GameObjekt“)… usw.. Um solch lange Kodezeilen zu vermeiden, habe ich in der Klasse Main die static Variablen angelegt, die die wichtigen Objekte enthalten. Für jedes Objekt, das durch ein Script verändert werden soll, wurde eine Funktion geschrieben. Dadurch verweist die Variable direkt auf das Objekt. Durch diesen Umweg kann man einfacher unter Zuhilfenahme der Main Klasse () auf die Objekte zugreifen. 

Beispiel (aus der KeyInput->Update Funktion):
Main.Gelenk[0].GetComponent<Gelenk_Parameter>().RotateSpeed.y = Input.GetAxis("Rotate");


##3.2 Objekt Bewegung

Da Unity die Koordinatensysteme für die Childobjekte (die Objekte die zu einem „Parentobjekt“ gehören) selbst berechnet, braucht man hier keine große Rechnungen zu betreiben. Man muss nur die Gelenke des Roboters bewegen oder drehen, dadurch werden die  angebundenen Objekte dann mit bewegt. 

Im folgenden Codeabschnitt aus der Klasse Gelenk-Parameter wird die Objektbewegung gezeigt. Wenn der Roboter nicht verbunden ist, kann sich der simulierte Roboter durch die Tasteneingaben in alle Richtungen bewegen. Hierbei sorgt der Variablen-Vektor RotateSpeed für die Drehrichtung. Dann wird die Position des Roboters übernommen in die er sich gerade befindet.
 

        if (!COMport.isConnected())
        {
            transform.Rotate(RotateSpeed);
        }
        else
            transform.eulerAngles = RotateAngles;
Die Funktionen G0MDown, G1MDown, G0PDown und G1PDown ändern den RotateSpeed Vektor und geben somit die Rotationsbewegung an. 

##3.3 Free Fly Camera (Frei fliegende Kamera)

Leider hat Unity kein eigenes Skript, dass die Kamerabewegung ermöglicht. Dafür kann man es einfach selbst programmieren. Dafür muss man mehrere Fälle betrachten.

1.	„WASD“-Bewegung

In diesem Fall wird die Kamera wie in einer Spielfigur über die X und Z Achse bewegt (.). Da in Spielen für solche Bewegungen öfter als Standard die W, A, S, D Tasten benutzt werden heißt es auch hier „WASD“-Bewegung. In dieser Tastenbelegung werden die Tasten W und S für die Z-Achse benutzt und A und D für die X-Achse (man kann auch die F und R Tasten für die Y-Achse benutzen)

Im Kode:
Mit der Vector3 Funktion wird ein Vektor angelegt, der die Richtung in die Kamera geht angibt. 

       Vector3 dir = new Vector3();

        dir.x = KeyInput.Horizontal();
        dir.y = KeyInput.Depth();
        dir.z = KeyInput.Vertical();
Die Funktionen Horizontal, Depth und Vertical geben eine Zahl an, die
zwischen -1 und 1 liegt wenn eine „WASD“ Taste gedrückt wurde und 0 wenn keine Taste gedrückt wurde. 

Die Funktion Normalize setzt den Betrag des Vektors auf 1. So kann man die Geschwindigkeit von der Kamera im Programm anpassen. Die Funktion transform.Translate bewegt das Objekt in die Richtung des Vektors. Mit speed und Time.deltaTime wird die Geschwindigkeit (Betrag des Vektors) der Kamera angepasst. 

        dir.Normalize();

        transform.Translate(dir * speed * Time.deltaTime);

2.	Mouse Look

Außer der Bewegung brauchen wir auch die Kamera Rotation. Dafür wird der Kamerawinkel an den Mauszeiger gebunden. Um die Drehrichtung zu bestimmen müssen wir nur den Vektor der zwischen der alten und der neuen Zeigerposition anliegt herausfinden.

Im Code:
Mit Hilfe der Funktionen RotateCamerainXPos und RotateCamerainXPos aus der Klasse KeyInput kann man die X und Y Richtungen des Mauszeigervektors bekommen. Die Funktion transform.localEulerAngles dreht die Kamera in die Richtung des Vektors. Die Winkel werden in Grad eingegeben. 
       float newRotationX = KeyInput.RotateCamerainXPos(transform.localEulerAngles.x);
       float newRotationY = KeyInput.RotateCamerainYPos(transform.localEulerAngles.y);

       transform.localEulerAngles = new Vector3(newRotationX, newRotationY, 0);

##3.4 Schnittstellen

Um mit dem Roboter zu kommunizieren wurden zwei Skripte geschrieben. Das erste heißt COMPortSettings. Es verbindet die GUI der Simulation mit dem COM Port. Die eigentliche Kommunikation ist in der Klasse COMport beschrieben. Die Trennung ermöglicht eine unabhängige Veränderung von GUI und dem seriellem Port, sowohl auch die Möglichkeit die Kommunikation zwischen dem Roboter und Simulation später durch andere Kommunikations-algorithmen zu ersetzen. 

Die Funktion COMport.getPortNames() sucht nach existierenden Ports im Computer und liefert die gefundenen Ports als ein String Array. Diese Funktion muss bei der Initialisierung abgerufen werden. 

Die Funktion COMport.Connect(String port) stellt die Verbindung mit dem Roboter her und startet die Kommunikation. In dem Parameter port  soll der Name von dem Port eingegeben werden mit dem die Verbindung hergestellt wird. 

Um die Verbindung zu unterbrechen wird die Funktion COMport.Disconnect() benutzt.
Die Funktion COMport.ReceiveData() empfängt die Daten von dem Roboter. Außerdem sortiert sie und speichert diese Information in den dazu angelegten Variablen:
        switch (data[0])
        {
            case "L0": Light[0] = double.Parse(data[1]); break;
            case "L1": Light[1] = double.Parse(data[1]); break;
            case "L2": Light[2] = double.Parse(data[1]); break;
            case "L3": Light[3] = double.Parse(data[1]); break;
            case "L4": Light[4] = double.Parse(data[1]); break;

            case "S0": ServoAngle[0] = double.Parse(data[1]); break;
            case "S1": ServoAngle[1] = double.Parse(data[1]); break;
            default: info = input; break;
        }

Da die Übertragung durch die Schnittstelle viel Zeit in Anspruch nimmt und somit verlangsamt die Simulation von dem Roboter, wird die Funktion ReceiveData() in einem Thread aufgerufen.

Die Funktionen getServoAngle(int ID), getLight(int ID) und getInfo() liefern die letzten empfangenen Werte. Mit ID kann man den Servo oder den Lichtsensor auswählen. Info liefert unsortierte Information von dem Roboter.

Die Funktionen string[] getLog() und string getLastLog(int numberOfLogs) liefern den Verbindungslog. Mit Hilfe von diesen Funktionen kann man die Fehler besser nachvollziehen. 
