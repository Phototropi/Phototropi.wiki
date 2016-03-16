# 2. Unity 3D

Unity ist eine Laufzeit- und Entwicklungsumgebung für Spiele (Spiel-Engine) die von Unity Technologies entwickelt wurde. Diese Entwicklungsumgebung wird für die Entwicklung von Computerspielen und anderer interaktiver 3D-Grafik-Anwendungen benutzt. Die Umgebung läuft auf den Betriebssystemen Windows und OS X und ermöglicht die Kompilation für die Zielplattformen wie Windows, Mac, Linux, PS3, Xbox 360, Wii, iOS, Android, PSV und Webbrowser über WebGL oder das Plug-in: Unity Web Player

Wegen der einfacher Oberfläche und der Vielzahl an Möglichkeiten wird es für 3D Simulationen und weitere wissenschaftliche Zwecke benutzt. Außerdem funktioniert es mit der Visual Studio Umgebung und arbeitet mit der Monoversion von C#. Leider arbeitet es nur mit .NET 2.0 und .NET 2.0 Subset. Dies erschwert die Programmierung von manchen speziellen Funktionen. Außer C# ermöglicht es auch die Programmierung mit JavaScript, und BOO. Wenn man kein Visual Studio benutzen kann, kann man auch MonoDevelop als Entwicklungsumgebung benutzen. 

Das Layout beim Unity ist frei gestaltbar. Man kann jedes Unity-Fenster aus dem Programm herauslösen und sich dahin bewegen, wo es dem User am besten passt. Das ermöglicht die vereinfachte Arbeit mit der Umgebung und es ergibt sich die Möglichkeit auf mehreren Bildschirme zu arbeiten.
 
## 2.1 Hierarchie Fenster

In diesem Bereich werden die in der Scene benutzten Objekte gezeigt. Jedes Objekt kann eine Parent – Child Beziehung haben. Die Unterobjekte, die in einem Oberobjekt liegen sind Child-Objekte. Durch diese Beziehung wird das Koordinatensystem von dem Child-Objekt an das des Parent angepasst. Sonst muss man die Koordinaten durch eine Formel umrechnen. 
In der Hierarchie werden 8 Objektarten angelegt.
1.	Empty:  ist ein Leeres, unsichtbares Objekt, dass man sich als durchsichtbare Tüte vorstellen kann.  Dieses Objekt kann man als Platzhalter benutzen, oder wenn mehrere Objekte miteinander verbunden sind (dann funktionier es als ein Gruppe von Objekten). So kann man die Bewegungen mit Hilfe von einfachen Objekten  vorprogrammieren und später, wenn das Design fertig kann man die einfachen Objekte durch komplizierte Objekte ersetzen.

2.	3D Object: Ist eine Gruppe von einfachen geometrischen Objekten wie Würfel, Kegel oder 3D Text. Diese Objekte kann man sehen und sie haben bestimmte Eigenschaften, wie z.B. eine Kollisionserkennung.   

3.	2D Object: Ist ein Sprite Objekt. In dieses Objekt kann man Bilder und Videos laden. Dieses Objekt wird immer nur in 2D dargestellt und wird nie in die Tiefe gedreht (nur X und Y Achse).

4.	Light: Dieses Objekt enthält alle Beleuchtungsarten. Die 3D Figuren brauchen immer Licht, sonst kann man diese nicht sehen. Die wichtigsten Lichtarten sind Spot und Directional Light. Spotlight scheint wie ein Projektor (in der Mitte gibt es Licht, außen aber nicht). Directional Light ist wie die Sonne, es leuchtet in eine Richtung. 

5.	Audio: Dieses Objekt enthält Audiosignale,  es ist mehr für Spiele interessant. Für das Projekt ist es aber sinnlos und kann nur als Feinschliff eingefügt werden z.B. der Roboter soll bei der Drehung  mechanische Geräusche rausgeben wie im Film Robocop (1987).

6.	UI: Das User Interface ist ein wichtiges Objekt für uns. Es erstellt die Knöpfe, und gibt den Text raus. Es funktioniert ähnlich wie 2D Objekte. 

7.	Particle System: Simuliert das Verhalten von kleinen Teilchen wie Feuer, Nebel, Rauch, Haare, Staub usw.. Es ist wie die Audioobjekte für das Projekt eher sinnlos und kann als Feinschliff z.B. für die Fehlerausgabe (Rauch, wie wenn ein elektrisches Element durchbrennt.) benutzt werden. Das Particle System kann zur besseren Dekoration Bestandteil sein (Sonnenstrahlen, Wolken am Himmel, Regen).

8.	Camera: Die Kamera ist wie das Licht, ein wichtiges Objekt in der 3D Szene. So können wir wie durch eine echte Kamera sehen was in der Szene passiert. Man kann den Blickwinkel ändern oder auch eine feste Position festlegen.

## 2.2 Inspektor Fenster

Das inspektor Fenster zeigt die Einstellungen der Objekte in dem Programm.  Die meist gezeigte Einstellungen gehören zu den Objekten im Hierarchie-Fenster. Es zeigt aber auch das Projekt, den Player, die Input Settings und Andere. 


In den Einstellungen für das Objekt steht fast immer ein Kopf. Hier kann man den Namen für das Objekt ändern (im Bild - „Gelenk_n“) sowie auch das Icon festlegen (der Quader links von dem Namen). Mit dem Häkchen, links von dem Namen, kann man das Objekt verstecken. So kann man unbrauchbare Objekte verstecken und somit einfacher an den Details der Szene arbeiten.  Auch hier kann man den Tag und den Layer festlegen. Mit diesen Einstellungen ist es einfacher die Objekte zu suchen und voneinander zu trennen. Das Static Häkchen ermöglicht den statischen Zugriff auf das Objekt. 
Hier werden die wichtigen Objekte beschrieben und Erklärt:

1.	Transform: Die Einstellungen, die das Bewegen eines Objektes ermöglicht. Es existiert im jedem Objekt, dass in der Szene benutzt wird. Position zeigt die Stellung des Objektes im 3-Dimensionalem Raum. Rotation dreht das Objekt und Scale vergrößert oder verkleinert es. 

2.	Mesh Filter: Es beschreibt die Mesh-Struktur. Es existiert in jedem geometrischem Objekt, sowohl auch komplizierten Objekten (z.B. Kopf, Baum). Man kann es für die Kollisionserkennung benutzen.

3.	Mesh Renderer: Zeigt die Einstellungen die das Aussehen eines Objektes ändern. Mit diesen Einstellungen kann man festlegen ob Schatten oder Reflektion gezeigt werden. Hier kann man dem Objekt ein Material zuordnen.

4.	Script: Dies wird verwendet um ein Script anzubinden und die globalen statischen Variablen festzulegen. Dieses Feld unterscheidet sich je nach Script. 

5.	Texturen Inspektor:  Hier stehen die Einstellung für die einzelne Texturen. 

Hier sind noch ein Paar wichtige UI Elemente, die man im Menu Bereich finden kann:

6.	Canvas: In diesem Bereich kann man die Position von dem Menu auswählen. Sort Order gibt die Position von dem Objekt in der Tiefe (was wird von was bedeckt) an. Render Mode ist die Anknüpfung für:
a.	den Bildschirm – es wird immer auf dem Bildschirm gezeigt
b.	die Kamera – es wird immer an eine bestimmte Kamera gezeigt
c.	die Welt – es steht irgendwo in der Welt (schwebend in der Luft mit einem 3D Effekt).


7.	Canvas Scaler:  Die Fläche passt zur Bildschirmauflösung. Man stellt hier die Ausgangsauflösung ein, durch dieser Einstellung kann man das Programm später ohne Probleme und Verzahnungen skalieren. 

##2.3 Projekt Fenster

Abbildung  Projekt Fenster
Dieses Fenster ist ein Fileexplorer, dass die Daten, die im Projekt benutzt werden, aufgelistet. Hier kann man die Daten, wie Bilder, Skripte, Animationen, Materiale, Audio/Videodaten und viele andere Arten von Dateien finden. 

1.	Script: Sind mit JavaScript oder C# geschriebene Skripte, die das Verhalten von Objekten und andere Funktionen beschreiben. In jedem Standartskript werden immer 2 Funktionen aufgelistet.  Start ist die Initialisierung von dem Objekt und Update ist eine Funktion, die mehrmals aufgerufen wird. 

2.	Bilder-, Video- und Audiodaten: Sind die im Projekt benutzten Bilder-, Video- und Audiodaten. Man kann diese als Hintergrund abspielen/zeigen lassen oder auch als Texturen benutzen.

3.	Materiale: Beschreiben die Oberfläche von dem Objekt. Somit kann man glänzende oder transparente Materiale erstellen. Hier kann man auch das Verhalten der Materie beschreiben wie z.B. die Bewegung von Wasseroberflächen, insbesondere wie diese sich durch Berührung verändern so dass z.B. Kreiswellen entstehen.

4.	Animationen: Sind Bewegungen des Objektes. Mit dieser Datei kann man schwierigere Bewegungen erstellen wie z.B. die Bewegungen von Händen und Füßen oder vorprogrammiertes Verhalten der Objekte. 

5.	Folder: Die Ordner erleichtern die Übersicht von Daten und sie funktionieren genauso wie die Ordner im Explorer im Windows, Finder im OSX oder dem Nautilus im Linux. 

## 2.4 Konsolenausgabe Fenster

 
Abbildung 5 Konsolenausgabe Fenster

Im dem Konsolenfenster werden die Fehler und Warnungen angezeigt. Es gibt auch die Konsolenausgabe wie println aus. Es funktioniert genauso wie die Konsolenausgabe im Visual Studio oder Eclipse. 

## 2.5 Scene und Game Fenster
 
Abbildung 6 Scene und Game Fenster
 

In dem Szenenfenster wird die 3D Szene hergestellt. Hier kann man die Objekte selektieren und bewegen. Da wo das Wort Shaded steht wird die Anzeigeneinstellung geändert. Man kann somit entweder das Liniendesign oder das 3D Design mit Schatten auswählen. Diese Funktion erleichtert die Bearbeitung von der Szene, da man durch die Linien besser dem versackten Objekte sehen kann als mit Shaded.

2D verändert die Szene von 3D ins 2D Mode. Es erleichtert die Bearbeitung von 2D Objekten, wie z.B. das Menu.

Mit Rechter Maustaste kann man die Szene drehen. 
Mit Linker Maustaste bewegt und selektiert man die Objekte. 
Mit der Scroll taste kann man das Bild vergrößern und klicken und bewegen. 
Mit den Pfeiltasten kann man durch die Szene gehen. 

Mit dem Koordinatensystem oben rechts kann man die Szene in die Top, Front und weitere Hauptrichtungen drehen. Der Text unter dem Koordinatensystem ändert die Szene in 2 verschiedene Sichten. Die eine ist isometrisch und die andere ist perspektivisch. Hierbei ist zu beachten, dass bei der isometrischen Sichtweise die Genauigkeit höher ist.

## 2.6 Build Einstellungen

Build Einstellungen (Abbildung 8 Links): Hier kann man das Laufsystem auf dem man  später die Simulation starten will auswählen. Wenn man es für Android kompiliert hast, dann muss man hier Android als Plattform auswählen und für diese Plattform die Parameter setzen. 

Player Settings (Abbildung 8 Mitte): Hier stehen die App-Einstellungen für bestimmte Plattformen. Man muss aber beachten, dass die Kompatibilität zu dieser Plattform passt z.B. muss das Default API Level auf .NET 2.0 Subset eingestellt werden. Um die .NET 2.0 Entwicklungsumgebung voll auszunutzen zu können, muss hier .NET 2.0 anstatt .NET 2.0 Subset ausgewählt werden. Weitere interessante Einstellungen die man hier finden kann, sind unter anderem die Einstellungen für den Programnamen, Icon und Startbild. Die restlichen Einstellungen sind plattformabhängig. 

Input Manager (Abbildung 8 Rechts): Dieses Menu liegt in Edit->Project Settings->Input. Dort kann man Key-Kombinationen zuweisen. Diese werden dann beim Starten von dem Programm gezeigt. Man kann aber auch die Keys ohne dem Input-Manager an die Funktionen anbinden. Dies hat aber ein paar Nachteile, wie z.B. die Tastenänderung und in dem Manager kann man den Tasten ein Name zuweisen, dies erleichtert die Programmierung. 