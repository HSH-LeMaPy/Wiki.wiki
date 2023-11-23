# Installation Quarto Template
* Voraussetzungen
  + GitHub-Account https://github.com/
  + Einladung zur GitHub-Organisation HSH-LeMaPy (muss von einem Mitglied durchgeführt werden)
  + Installation von git https://git-scm.com/download/

1. SSH-Key-Check 
   + Im User-Verzeichnis einen Ordner namens .ssh suchen und dort eine Datei mit Namen id_rsa.pub finden.
   + Sollte diese Datei vorhanden sein, kann der nächste Schritt (2. SSH-Key-Gen) übersprungen werden

2. SSH-Key-Gen
    1. Konsole öffnen
    2. _ssh-keygen_ eintippen
    3. Alles bestätigen
    4. .ssh Ordner im User-Verzeichnis suchen
    5. id_rsa.pub-Datei öffnen (mit Texteditor)
    + Dies ist der SSH-Key 

3. SSH-Key bei GitHub einbinden
    1. GitHub-Account Einstellungen öffnen
    2. SSH and GPK Keys
    3. Neuen SSH Key hinzufügen
    4. SSH-Key aus der id_rsa.pub Datei kopieren (mit ssh-rsa) und einfügen, sowie einen Titel festlegen
    5. SSH-Key hinzufügen

4. Repository klonen und lokal verfügbar haben
    1. Ordner anlegen, in den das Repository geklont werden soll
    2. Ordnerpfad kopieren
    3. Konsole öffnen
    4. cd _"kopierter Pfad"_
    5. GitHub öffnen
    6. Zum gewünschten Repository navigieren
    7. Quick-Setup --> SSH (alternativ Code --> Clone --> SSH)
    8. Link kopieren 
    9. In der Konsole folgenden Befehl eintippen _git clone "Link aus Schritt 8"_

Das Repository ist nun geklont und kann bearbeitet werden.

Falls ein neues Repository angelegt werden soll, muss das Template eingebunden werden. Dass wird hier einmal kurz erklärt. Um diesen Schritt durchzuführen, muss Quarto richtig installiert worden sein (https://github.com/HSH-LeMaPy/exercise-template):

* Erstellung einer neuen Repository
    1. Auf GitHub ein neues Repository erstellen
    2. Ordner anlegen, in den das Repository geklont werden soll
    3. Ordnerpfad kopieren
    4. Konsole öffnen
    5. cd _"kopierter Pfad"_
    6. GitHub öffnen
    7. Zum gewünschten Repository navigieren
    8. Quick-Setup --> SSH (alternativ Code --> Clone --> SSH)
    9. Link kopieren 
    10. In der Konsole folgenden Befehl eintippen _git clone "Link aus Schritt 8"_
    11. VS Code öffnen
    12. Mit VS Code in den Ordner aus Schritt 2 navigieren
    13. Ein Terminal in VS Code öffnen und folgenden Befehl eintippen quarto use template hsh-lemapy/exercise-template
    14. Bei der Frage, welchen Namen der Ordner erhalten soll, ihm den Namen "Aufgabenblaetter" geben.
    15. Die erstellte .gitignore-Datei in vom Aufgabenblaetter Ordner eine Ebene höher verschieben
    16. Der .gitignore-Datei die Zeile _output hinzufügen

Beim Rendern wird eine neue .gitignore-Datei erstellt. Diese kann aber getrost ignoriert werden.

 