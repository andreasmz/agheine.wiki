Eine Kurzanleitung zur Bedienung von Jupyter Notebooks. Hier werden nur die Schritte erklärt. Ich empfehle als kurze Einführung die Seite [Einführung in Jupyter Notebooks](https://github.com/andreasmz/agheine/wiki/Einf%C3%BChrung-in-Jupyter-Notebooks)


### Einführung in Visual Studio Code
Achtung: Diese Anleitung bezieht sich auf <br>
![grafik](https://github.com/user-attachments/assets/6675a236-627c-4d8c-9276-ccf599c0c9b8) <br>

***
<img align="right" src="https://github.com/user-attachments/assets/bf522447-72fd-4d52-8e81-c0922b89fd5d" /> <p> </p>
#### Dateien öffnen
Auf der linken Seite von Visual Studio Code befindet sich der Dateiexplorer. In diesem kann das gewünschte Notebook (endet auf .ipynb) geöffnet werden. Falls das Notebook hier nicht zu finden ist, kann es alternativ auch mit File->Open File in der Menüleiste geöffnet werden.

Als Beispiel wird hier das `Hello World.ipynb` Notebook geöffnet.
<br> <br> <br> <br> <br> <br> <br> <br>
***
<img align="right" src="https://github.com/user-attachments/assets/3b36ee4f-a107-4c85-92c4-f281eb2851c6" /> <p> </p>
#### Aufbau eines Notebooks

Ein Notebook ist aus Zellen aufgebaut. Jede Zelle stellt für sich eine eigene, unabhängige Einheit dar und enthält entweder Programmcode oder Markdown (formattierter Text). Welchen Typ eine Zelle enthält, ist in der unteren rechten Ecke zu erkennen. Unterhalb der Zelle erscheint ggf. die Ausgabe (_Output_). Im Beispiel rechts ist der Befehl `print("Hello World")` und die Ausgabe der Text _Hello World_. <br>
Wird ein Notebook geöffnet, so empfielt es sich erstmal über den Knopf 
![grafik](https://github.com/user-attachments/assets/689ab89e-6228-436c-bf4c-6d7e3cd382bc)
alle bisherigen Outputs zurückzusetzen. Um nun eine Zelle auszuführen, befindet sich links neben der Zelle ein Dreieck 
![grafik](https://github.com/user-attachments/assets/1743cf59-5e57-4ae7-99e0-87d06cee400c). Alternativ kann auch die Tastenkombination `Ctrl + Alt + Enter` verwendet werden. Es ist auch möglich, alle Zellen von oben nach unten der Reihe nach auszuführen, indem oben der Knopf 
![grafik](https://github.com/user-attachments/assets/ea0f02cd-9776-4e91-a58e-6ea72eee0014) verwendet wird.

***
#### Kernel auswählen
![grafik](https://github.com/user-attachments/assets/11e1ba49-87d8-47aa-bb49-c1b976690be7) <br>
Achtung: Der Kernel muss je nach System unterschiedlich ausgewählt werden! In der Regel wird als Kernel _base_ verwendet.

***
#### Fehler erkennen und verstehen
![grafik](https://github.com/user-attachments/assets/4597ca43-252b-4e82-8f1d-8b2b808e2798) <br>
Programme können immer wieder Fehler erzeugen. In Python sehen die Fehlermeldungen wie folgt aus: Als erstes wird der Fehler genannt (_ZerroDivisionError_, also Teilen durch 0). Danach folgt ein sogenannter Traceback, der chronologisch alle Schritte aufzeigt, die zum Fehler führen.

***
<img align="right" src="https://github.com/user-attachments/assets/b6d49ffa-8300-4240-aa9b-dbff9ce403a3" /> <p> </p>
#### Der häufigste Fehler
... sind fehlende Module. Hier am Beispiel des Moduls `idontexist`: <br>
* VisualStudio erkennt bereits das fehlende Modul und unterstreicht den Befehl orange
* Beim Ausführen der Zelle kommt es zum Fehler ModuleNotFoundError
<br>
In der Regel gibt es zwei Gründe dafür: <br>

* Im Programm ist tatsächlich ein Fehler
* Der aktuelle Kernel hat das entsprechende Modul nicht installiert --> Prüfen, ob wirklich der richtige Kernel ausgewählt wurde
<br><br><br><br><br><br>

***
#### So sieht es aus, wenn alles funktioniert
![grafik](https://github.com/user-attachments/assets/4248e612-032c-4dca-bd35-da54db0bdc0e)
