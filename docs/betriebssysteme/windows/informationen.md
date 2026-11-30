(windows-informationen)=
# Informationen

Nützliche Befehle, um Informationen über das System, Dateien und Programme abzurufen, Befehle nachzuschlagen und Dateien zu archivieren.

```{admonition} Auf einen Blick
:class: tip

- Hilfe und Verlauf: `help`, `doskey /history` → [](#windows-info-hilfe)
- System und Speicher: `systeminfo`, `Get-PSDrive`, `where` → [](#windows-info-system)
- Dateien vergleichen und archivieren: `fc`, `tar` → [](#windows-info-dateien)
- Ausgabe im Terminal: `echo`, `cls` → [](#windows-info-terminal)
```

---

(windows-info-uebersicht)=
## Übersicht

| Befehl | Bedeutung | Kategorie |
| :--- | :--- | :---: |
| `help` | Hilfe zu einem Befehl | {bdg-primary}`Hilfe` |
| `doskey /history` | Bisherige Befehle anzeigen | {bdg-primary}`Hilfe` |
| `systeminfo` | Infos zu System und Windows | {bdg-info}`System` |
| `Get-PSDrive` | Auslastung der Laufwerke (PowerShell) | {bdg-info}`System` |
| `dir /s` | Speicherbedarf von Ordnern | {bdg-info}`System` |
| `where` | Speicherort eines Programms | {bdg-info}`System` |
| `fc` | Zwei Dateien vergleichen | {bdg-warning}`Dateien` |
| `tar` | Archive erstellen und entpacken | {bdg-warning}`Dateien` |
| `echo` | Text ausgeben | {bdg-secondary}`Terminal` |
| `cls` | Terminal leeren | {bdg-secondary}`Terminal` |

Welcher Befehl passt zu deiner Frage?

```{mermaid}
flowchart TD
    A["Was möchtest du wissen?"] --> B["Wie funktioniert<br/>ein Befehl?"]
    A --> C["Wo liegt ein<br/>Programm?"]
    A --> D["Wie viel Platz<br/>ist belegt?"]
    A --> E["Welches System<br/>läuft?"]
    A --> F["Was ist<br/>anders?"]

    B --> B1["help"]
    C --> C1["where"]
    D --> D1{"Ordner oder<br/>ganzes Laufwerk?"}
    D1 -->|"Ordner"| D2["dir /s"]
    D1 -->|"Laufwerk"| D3["Get-PSDrive"]
    E --> E1["systeminfo"]
    F --> F1["fc"]

    style B1 fill:#dbeafe,stroke:#2563eb,color:#000
    style C1 fill:#dcfce7,stroke:#16a34a,color:#000
    style D2 fill:#fef9c3,stroke:#ca8a04,color:#000
    style D3 fill:#fef9c3,stroke:#ca8a04,color:#000
    style E1 fill:#dcfce7,stroke:#16a34a,color:#000
    style F1 fill:#fee2e2,stroke:#dc2626,color:#000
```

---

(windows-info-hilfe)=
## Hilfe und Verlauf

(windows-info-help)=
### help

Zeigt die Hilfe eines Befehls an. Für CMD-Befehle gibt es `help` oder die Option `/?`, in PowerShell `Get-Help`.

```bat
help dir
dir /?
```

```powershell
Get-Help Get-ChildItem
Get-Help Get-ChildItem -Examples
```

Lange Hilfeseiten kannst du wie bei {ref}`more <windows-dateien-more>` seitenweise lesen:

| Eingabe | Bedeutung |
| :--- | :--- |
| `help dir \| more` | Hilfe seitenweise anzeigen (CMD) |
| `Get-Help Get-ChildItem -Online` | Hilfeseite im Browser öffnen |
| `Get-Help Get-ChildItem -Full` | Komplette Hilfe in PowerShell |
| `help` | Liste aller CMD-Befehle |

```{tip}
Eine Kurzfassung gibt es bei den meisten CMD-Befehlen mit `/?`, zum Beispiel `copy /?`.
```

(windows-info-history)=
### history

Zeigt die bisher ausgeführten Befehle. In CMD mit `doskey`, in PowerShell mit `Get-History`.

```bat
doskey /history
```

```powershell
Get-History
```

```text
  101  cd Downloads
  102  dir
  103  notepad test.txt
```

| Eingabe | Wirkung |
| :--- | :--- |
| `F7` | Verlauf als Auswahlliste anzeigen (CMD) |
| `F3` | Letzten Befehl erneut ausführen (CMD) |
| `Invoke-History 103` | Befehl Nummer 103 erneut ausführen (PowerShell) |
| `Strg + R` | Rückwärts im Verlauf suchen (PowerShell) |
| `doskey /history \| findstr notepad` | Verlauf nach einem Wort durchsuchen |

```{note}
Mit der Pfeiltaste nach oben holst du ebenfalls frühere Befehle zurück (siehe {ref}`Terminal und Shell <windows-terminal>`). Mehr zu `findstr`: {doc}`suche`.
```

---

(windows-info-system)=
## System und Speicher

(windows-info-systeminfo)=
### systeminfo

Zeigt Informationen über Betriebssystem und Rechner.

```bat
systeminfo
```

| Befehl | Zeigt |
| :---: | :--- |
| `systeminfo` | Alle Informationen |
| `ver` | Windows-Version |
| `hostname` | Rechnername |
| `echo %PROCESSOR_ARCHITECTURE%` | Architektur (z. B. `AMD64`) |
| `whoami` | Aktueller Benutzer |

Der Kernel wird erklärt unter {ref}`Was ist Windows? <windows-was-ist>`.

(windows-info-df)=
### Laufwerke (df)

Windows hat kein `df`. In PowerShell zeigst du die Auslastung der **Laufwerke** so an:

```powershell
Get-PSDrive -PSProvider FileSystem
```

```text
Name     Used (GB)   Free (GB)  Root
C            20.00       28.00  C:\
```

| Spalte | Bedeutung |
| :--- | :--- |
| `Name` | Laufwerksbuchstabe, z. B. `C` (siehe {ref}`Verzeichnisstruktur <windows-verzeichnisse>`) |
| `Used` | Belegt |
| `Free` | Frei |
| `Root` | Wurzelverzeichnis des Laufwerks |

```{tip}
Kürzer in CMD: `wmic logicaldisk get name,size,freespace` zeigt die Werte in Bytes.
```

(windows-info-du)=
### Ordnergrösse (du)

Windows hat kein `du`. Den Speicherbedarf von **Dateien und Ordnern** ermittelst du so:

```bat
dir /s Downloads
```

Ganz am Ende der Ausgabe steht die Summe aller Dateien. In PowerShell geht es übersichtlicher:

```powershell
"{0:N2} GB" -f ((Get-ChildItem Downloads -Recurse -File | Measure-Object Length -Sum).Sum / 1GB)
```

```text
1.20 GB
```

| Teil | Bedeutung |
| :---: | :--- |
| `-Recurse` | Auch alle Unterordner durchsuchen |
| `-File` | Nur Dateien, keine Ordner |
| `Measure-Object Length -Sum` | Grössen zusammenrechnen |
| `/ 1GB` | Von Bytes in Gigabyte umrechnen |

```{tip}
Merke dir den Unterschied: `Get-PSDrive` fragt das **ganze Laufwerk**, `dir /s` fragt **einen Ordner**.
```

(windows-info-where)=
### where

Zeigt, wo ein Programm liegt.

```bat
where python
```

```text
C:\Users\noemi\AppData\Local\Programs\Python\Python312\python.exe
```

In PowerShell gibt es dafür `Get-Command`:

```powershell
Get-Command python
```

```{note}
Gibt `where` nichts aus, wurde das Programm nicht gefunden. Dann ist es nicht installiert oder nicht im Suchpfad (`PATH`). In PowerShell musst du `where.exe` schreiben, weil `where` dort ein Alias für `Where-Object` ist. Mehr zum Suchen von Dateien: {doc}`suche`.
```

---

(windows-info-dateien)=
## Dateien vergleichen und archivieren

(windows-info-fc)=
### fc

Vergleicht zwei Dateien und zeigt die Unterschiede (**f**ile **c**ompare).

```bat
fc alt.txt neu.txt
```

```text
Vergleiche Dateien alt.txt und neu.txt
***** alt.txt
Hallo Welt
***** neu.txt
Hallo Noemi
*****
```

| Teil | Bedeutung |
| :---: | :--- |
| `***** alt.txt` | Zeilen, die in der **ersten** Datei stehen |
| `***** neu.txt` | Zeilen, die in der **zweiten** Datei stehen |
| `*****` | Ende des Unterschieds |

In PowerShell zeigt `Compare-Object` die Unterschiede mit Pfeilen:

```powershell
Compare-Object (Get-Content alt.txt) (Get-Content neu.txt)
```

| Symbol | Bedeutung |
| :---: | :--- |
| `<=` | Zeile steht nur in der **ersten** Datei |
| `=>` | Zeile steht nur in der **zweiten** Datei |

```{tip}
Mit `fc /n` werden die Zeilennummern angezeigt. Praktisch für Konfigurationsdateien und Quellcode. Für Code ist `git diff` übersichtlicher.
```

(windows-info-tar)=
### tar

Fasst Dateien zu einem **Archiv** zusammen oder entpackt es. `tar` ist ab Windows 10 eingebaut und funktioniert wie unter Linux.

Archiv erstellen:

```bat
tar -czf projekt.tar.gz Projekt
```

Archiv entpacken:

```bat
tar -xzf projekt.tar.gz
```

Inhalt anzeigen, ohne zu entpacken:

```bat
tar -tzf projekt.tar.gz
```

| Option | Bedeutung |
| :---: | :--- |
| `c` | Archiv erstellen (**c**reate) |
| `x` | Archiv entpacken (e**x**tract) |
| `t` | Inhalt anzeigen (lis**t**) |
| `z` | Mit gzip komprimieren (`.gz`) |
| `f` | Dateiname folgt (**f**ile) |
| `v` | Ausführliche Ausgabe (**v**erbose) |

```{warning}
`f` muss direkt vor dem Archivnamen stehen. Und beim Erstellen kommt der Archivname **zuerst**, danach, was archiviert wird. Sonst kann ein falsches Ziel überschrieben werden (siehe {ref}`Überschreiben verhindern <windows-dateien-ueberschreiben>`).
```

Zielordner beim Entpacken angeben:

```bat
tar -xzf projekt.tar.gz -C Zielordner\
```

Typisch für Windows sind ZIP-Dateien. In PowerShell:

```powershell
Compress-Archive -Path Projekt -DestinationPath projekt.zip
Expand-Archive projekt.zip -DestinationPath Zielordner
```

---

(windows-info-terminal)=
## Ausgabe im Terminal

(windows-info-echo)=
### echo

Gibt Text im Terminal aus.

```bat
echo Hallo Noemi
```

```text
Hallo Noemi
```

Text in eine Datei schreiben:

```bat
echo Erste Zeile > notizen.txt      REM Datei neu schreiben
echo Zweite Zeile >> notizen.txt    REM am Ende anhängen
```

```{warning}
`>` **überschreibt** die Datei ohne Rückfrage, `>>` hängt nur an. In CMD brauchst du für `echo` keine Anführungszeichen, sie würden sonst mit ausgegeben. Mehr zu Dateien: {doc}`dateien`.
```

(windows-info-cls)=
### cls

Leert das Terminalfenster.

```bat
cls
```

In PowerShell funktioniert auch `Clear-Host`.

```{tip}
In PowerShell geht es schneller mit `Strg + L`. In CMD funktioniert diese Tastenkombination nicht.
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Hilfe zu einem Befehl: `<befehl> /?` oder `Get-Help <befehl>`.
2. `doskey /history` und `Get-History` zeigen den Verlauf, `F3` wiederholt den letzten Befehl (CMD).
3. `Get-PSDrive` = ganzes Laufwerk, `dir /s` = ein Ordner.
4. `where` zeigt, wo ein Programm liegt.
5. `fc`: erste Datei oben, zweite Datei unten.
6. `tar`: `c` erstellen, `x` entpacken, `t` anzeigen, `z` komprimieren, `f` Dateiname.
7. `>` überschreibt, `>>` hängt an.
```

---

## Weiterführend (offizielle Dokumentation)

- [Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands): `echo`, `cls`, `where`, `fc`, `systeminfo`
- [tar (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tar): alle Optionen und Formate
- [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help): Hilfe in PowerShell
- [Compare-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/compare-object): Dateien in PowerShell vergleichen
- [Compress-Archive](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/compress-archive): ZIP-Dateien erstellen
- [doskey](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/doskey): Verlauf und Makros in CMD

Zurück zu den Grundlagen: {doc}`basics`
