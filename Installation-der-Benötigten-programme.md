## Installation


zur installation (unter windows) gibt es zwei möglichkeiten.

### winget

(empfolen,muss noch getesed werden bin gerade dabei)
<!--

-->

winget ist ein packet manager ähnlich wie `pip` oder `conda` für python.

um beispielsweise `numpy` und `pandas` mit `pip` zu installieren muss lediglich `pip install numpy pandas` in die `cmd` geschrieben/copiert werden und sich nicht durch irgendwelche websites geklickt werden!

unter *windows 11* ist `winget` standartmäßig installier *für windows 10* muss dieses zunächst installier werden.

[zur Microsoft winget](https://learn.microsoft.com/de-de/windows/package-manager/winget/)



zur installation:



`powershell` öffnen (start und danach suchen)

folgende zeilen in die `powershell` kopieren:



__alle auf einmal__

``` shell
winget install Anaconda.Anaconda3 Microsoft.VisualStudioCode Posit.Quarto Git.Git JGraph.Draw
```




__einzeln__

1. Anaconda (Python umgebung)

``` shell
winget install Anaconda.Anaconda3
```
2. VSCode

```shell 
winget install Microsoft.VisualStudioCode
```

3. Quarto

```shell
winget install Posit.Quarto 
```

4. Git

```shell
winget install Git.Git
```

zusätzlich zur editierung von `svg` grafiken. (mit quarto lassen sich keinen zeichnerischen grafiken erstellen)

5. drawio (wird derzeit nur für die statistik Presenationen benötigt)

```shell
winget install JGraph.Draw
```

> [!important]
>__TexLive__
>
>Texlive ist nich über winget verfügbar und muss manuel installier werden
>
>[https://tug.org/texlive/](https://tug.org/texlive/)



updaten der programe:



__Alle programme (auf ihrem rechner)__

``` shell
winget upgrade --all
```

__Nur die hier aufgeführten programme__

``` shell
winget upgrade Anaconda.Anaconda3 Microsoft.VisualStudioCode Posit.Quarto Git.Git JGraph.Draw
```


### Manuele installation

(nicht empfolen, zeitverschwendung)

Instalieren sie folgende Programme über die websites:



- [ ] [https://www.anaconda.com/download](https://www.anaconda.com/download)
- [ ] [https://code.visualstudio.com/download](https://code.visualstudio.com/download)
- [ ] [https://quarto.org/docs/get-started/](https://quarto.org/docs/get-started/)
- [ ] [https://git-scm.com/download/win](https://git-scm.com/download/win)
- [ ] [https://github.com/jgraph/drawio-desktop/releases/tag/v24.7.5](https://github.com/jgraph/drawio-desktop/releases/tag/v24.7.5)
- [ ] [https://tug.org/texlive/](https://tug.org/texlive/)




<!---->




## Download bzw Clonen eines Repositories



zunächst müssen sie ein `ssh`-key auf ihrem rechner generieren. Hiermit kann sich ihr rechner auf websites autentifiezieren und sichersteleen das __Sie__ sich mit dieser verbinden ohne das sie ein passwort eingeben müssen. 

### Generierung des schlüssels




`powershell` oder `konsole` öffnen. 

folgendes eingeben und alles mit Enter Bestätigen:

```shell
ssh-keygen
```

danach ist unter ihrem user verzeichniss ein `.ssh` ordner. 

in diesem öffnen sie die datei `id_rsa.pub` in einem Texteditor und copieren den Inhalt.



Einfügen in :




### github

- Melden sie sich auf github mit ihrem acount an
- rechts oben auf ihrem __profilbild__ clicken und __settings__ wählen.
-  __SSH and GPG keys__ wählen. 
- __New SSH key__ wählen. 
    - Titel sollte mit ihrem rechner assozierbar sein zB: `Asus Laptop`
    - __Authentication Key__ wählen (ist default)
    - Bei __Key__ den zuvor Kopierten text aus `id_rsa.pub` einfügen. 
    - __Add SSH key__ wählen. Fertig !

Offiziele dokumentation:
: [github ssh](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)


### gitlab


ähnlich wie github. Hier vorerst nicht explizit aufgeführt

[https://docs.gitlab.com/ee/user/ssh.html](https://docs.gitlab.com/ee/user/ssh.html)




clonen des Repositories:



Die Statistik Dateien können mit :

```shell
git clone git@github.com:HSH-LeMaPy/statistik.git
```
in das derzeitige verzeichnis geladen werden


der `statistik-quarto-guide` kann mit:

```shell
git clone git@github.com:HSH-LeMaPy/statistik-quarto-guide.git
```

in das derzeitige verzeichnis geladen werden

