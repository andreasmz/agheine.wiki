Dieses Tutorial soll eine kurze Einführung in die Bedienung von Jupyter Notebooks bieten.

<details>
<summary> <h2> Exkurs: Wofür braucht man Jupyter Notebooks? (Eine Zusammenfassung von ChatGPT) </h2> </summary>
<h3> Was sind Jupyter Notebooks? </h3>
Jupyter Notebooks sind interaktive Entwicklungsumgebungen, die es ermöglichen, Code, Text, Visualisierungen und andere Inhalte in einem einzigen Dokument zu kombinieren. Sie sind besonders nützlich für wissenschaftliches Rechnen und Datenanalyse, da sie es ermöglichen, Code Schritt für Schritt auszuführen und die Ergebnisse sofort zu visualisieren.
Das Besondere an Jupyter Notebooks ist die Mischung aus Code und erklärendem Text. Das bedeutet, dass neben dem Programmcode auch Notizen, Erklärungen und Bilder eingefügt werden können, um deinen Arbeitsprozess besser zu dokumentieren. Jupyter Notebooks unterstützen verschiedene Programmiersprachen, am häufigsten wird jedoch Python verwendet.
Durch ihre Benutzerfreundlichkeit sind Jupyter Notebooks ideal für Anfänger geeignet, da sie es ermöglichen, in kleinen, übersichtlichen Schritten zu lernen und sofortiges Feedback zu erhalten. Gleichzeitig sind sie auch leistungsstark genug, um komplexe wissenschaftliche Projekte zu unterstützen.

<h3> Warum werden Notebooks und nicht ausführbare Programme mit einer schönen Oberfläche verwendet? </h3>

Jupyter Notebooks bieten gegenüber herkömmlichen ausführbaren Programmen mit grafischen Benutzeroberflächen (GUIs) einige entscheidende Vorteile, besonders im wissenschaftlichen und datenanalytischen Bereich.
1. <b> Entwicklungszeit </b>: Da keine grafische Oberfläche erdacht, entwickelt und getestet werden muss, reduziert die Entwicklungszeit deutlich (In der Regel um >70%)
2. <b> Codetransparenz </b>: Im Gegensatz zu einem „richtigen“ Programm ist der Code nicht versteckt, sondern jederzeit änderbar. Hat man sich so einmal in eine Programmiersprache eingearbeitet, kann man sehr schnell Änderungen vornehmen. Beispiel: Ein Programm erstellt aus Daten ein Histogramm. Möchte man die Beschriftung der x-Achse ändern, ist das nur einen Klick entfernt
3. <b> Erweiterbarkeit </b>: Jede Codezelle kann beliebig erweitert werden. Stehen weitere Auswertungen an, kann der neue Code einfach daruntergesetzt werden. 
4. <b> Abstürze oder Programmfehler haben keine Auswirkungen </b>: Der Code in einem Notebook wird <i> Zelle für Zelle </i> ausgeführt. Kommt es nun zu einem Fehler, so bleiben die Daten weiterhin im Notebook geöffnet und können über eine leichte Korrektur des Codes weiterhin verwendet werden (Merke: Ein Notebook stürzt in der Regel nicht ab)
***
</details>


<img align="right" src="https://github.com/user-attachments/assets/3b36ee4f-a107-4c85-92c4-f281eb2851c6" /> <p> </p>
#### Aufbau eines Notebooks

Ein Notebook ist aus Zellen aufgebaut. Jede Zelle stellt für sich eine eigene, unabhängige Einheit dar und enthält entweder Programmcode oder Markdown (formattierter Text). Welchen Typ eine Zelle enthält, ist in der unteren rechten Ecke zu erkennen. Unterhalb der Zelle erscheint ggf. die Ausgabe (_Output_). Im Beispiel rechts ist der Befehl `print("Hello World")` und die Ausgabe der Text _Hello World_. <br>
Wird ein Notebook geöffnet, so empfielt es sich erstmal über den Knopf 
![grafik](https://github.com/user-attachments/assets/689ab89e-6228-436c-bf4c-6d7e3cd382bc)
alle bisherigen Outputs zurückzusetzen. Um nun eine Zelle auszuführen, befindet sich links neben der Zelle ein Dreieck 
![grafik](https://github.com/user-attachments/assets/1743cf59-5e57-4ae7-99e0-87d06cee400c). Alternativ kann auch die Tastenkombination `Ctrl + Alt + Enter` verwendet werden. Es ist auch möglich, alle Zellen von oben nach unten der Reihe nach auszuführen, indem oben der Knopf 
![grafik](https://github.com/user-attachments/assets/ea0f02cd-9776-4e91-a58e-6ea72eee0014) verwendet wird.

#### Was ist ein Kernel?
![grafik](https://github.com/user-attachments/assets/11e1ba49-87d8-47aa-bb49-c1b976690be7) <br>
Vor der ersten Ausführung fragt ein Jupyter Notebook, welcher Kernel verwendet werden soll. Ein Kernel ist die Recheneinheit, die den Code im Notebook ausführt. Er ist für das Ausführen von Befehlen und das Bereitstellen der Ergebnisse zuständig. Wenn Code ausgeführt wird, wird dieser an den Kernel gesendet, der ihn interpretiert und das Ergebnis zurückgibt. Jeder Kernel ist auf eine bestimmte Programmiersprache ausgelegt, z.B. Python. Der Kernel behält auch den Zustand des Notebooks bei, d.h., er speichert Variablen und Daten, die während der Sitzung erstellt werden, bis das Notebook geschlossen oder der Kernel zurückgesetzt wird.