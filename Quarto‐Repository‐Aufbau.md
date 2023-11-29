Link zum Template: https://github.com/HSH-LeMaPy/exercise-template

Im Template existiert eine Kurzbeschreibung der Funktionen, hier soll nochmal detailliert darauf eingegangen werden, wie das Repository aufgebaut ist.

| Ordner| Beschreibung |
| -------- | ------- |
| _output | Das Zielverzeichnis, in dem die generierten Aufgabenblätter (by Default, PDF) abgelegt werden. Der Ordner wird beim Rendern nicht ins Repository geladen. |
| Anhänge | Dateien, die direkt in das Zielverzeichnis kopiert werden. Diese können dann bspw. auf Moodle mit als Anhang hochgeladen werden, um Aufgaben zu bearbeiten. |
| Aufgabenblätter | Definieren den Rahmen, für das Aufgabenblatt und referenzieren die Einzelaufgaben. |
| Einzelaufgaben | Einzelne Aufgaben inkl. Lösungen. |
| Ressourcen | Inhalte wie Bilder, die in die Aufgabenblätter eingebunden werden, aber nicht in das Zielverzeichnis kopiert werden. |


## _output
Der ”_output Ordner” ist zuerst in den Unterordner ”aufgaben” und dann in die Unterordner ”Anhänge”
& ”Aufgabenblätter” unterteilt. Im Ordner ”Anhänge” befinden sich alle Anhänge, welche im Ordner
”Anhänge” (auf der Hauptebene) wiederzufinden sind und den Studierenden zur Verfügung gestellt werden,
um Aufgaben zu bearbeiten.
Der Ordner ”Aufgaben” ist unterteilt in die Anzahl der  ̈Übungsblätter. So findet sich  ̈Übungsblatt 1 in
Ordner ”1” wieder,  ̈Übungsblatt 2 in Ordner ”2” usw.

## Anhänge
Im Ordner ”Anhänge” sind die Anhänge, welche den Studierenden zur Verfügung gestellt werden abgelegt.
Diese werden in den Ordner ” output” beim Erstellen der Übungsblätter kopiert.

## Aufgabenblätter
Der Ordner "Aufgabenblätter" beinhaltet durchnummerierte Ordner je nach Anzahl der Aufgabenblätter. In diesen Ordnern befinden sich dann die jeweiligen Aufgabenblätter, welche die etwaigen Einzelaufgaben referenzieren. Um das Aufgabenblatt als Jupyter-Notebook zu generieren, muss eine "_metadata.yml" Datei in den Ordner des jeweiligen Aufgabenblattes abgelegt werden, welches als Jupyter-Notebook generiert werden soll. In dieser Datei wird dann die folgende Zeile Code geschrieben: `{format: ipynb}`

## Einzelaufgaben
Im Ordner befindet sich das Herzstück der Aufgabenblätter. Die Einzelaufgaben werden in Ordner geschachtelt. Wichtig dabei ist die Nummerierung der Ordner und der Aufgabenblätter. Jedes Kapitel (oder alternativ jeder Aufgabenordner) ist mit einer zweistelligen Nummer geordnet. Zusätzlich zu dieser Nummer wird eine Beschreibung angefügt. Diese kann wie bereits erwähnt, dass Kapitel sein, in die die Aufgabe thematisch passt, oder aber die Nummer der Aufgabe (bspw. Aufgabe 1 von Übungsblatt 1). Die Nummer wird dabei mit einem _ von dem Thema getrennt. Hier einige Beispiele, die das veranschaulichen:
* 10_Rechenaufgaben
* 10_Funktionen_darstellen
   * 10_Funktionen_Zeichnen.qmd
* 20_Aufgabenblatt
    * 10_Aufgabe
         * 50_Nullstellen_bestimmen.qmd

Die Einzelaufgaben werden als .qmd-Dateien gespeichert. Wenn nun die Aufgabe 50_Nullstellen_bestimmen.qmd im Ordner 10_Aufgabe und wiederum im Ordner 20_Aufgabenblatt abgespeichert ist, dann legt man die ID der Aufgabe auf 201050 fest. *Hier Link einfügen zu Includes/Rendern*

## Ressourcen
Im Ordner "Ressourcen" efinden sich Inhalte, die den Studierenden nicht als Datei zur Verfügung gestellt werden wie bspw. Bilder oder Diagramme, welche nicht in Quarto über Python gezeichnet werden sollen, sondern als eigene Dateien existieren. Auch das HsH-Logo befindet sich im Ordner Ressourcen.



