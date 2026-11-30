
(windows-suche)=
# Suche

Windows bietet verschiedene Werkzeuge, um Dateien, Ordner, Programmpfade und Textinhalte schnell zu finden – egal ob direkt im Dateisystem oder über die Windows-Suche.

```{admonition} Kurzcheck: Was willst du finden?
:class: tip

- Bestimmte Datei oder Ordner nach Namen suchen? `dir /s` / `Get-ChildItem -Recurse` → [](#windows-suche-dateien)
- Nach einem Wort oder Fehler in Dateien suchen? `findstr` / `Select-String` → [](#windows-suche-inhalt)
- Herausfinden, wo ein Programm installiert ist? `where` / `Get-Command` → [](#windows-suche-programme)
```

(windows-suche-uebersicht)=
## Übersicht

| Befehl | Sucht nach | Besonderheit |
| :--- | :--- | :--- |
| `dir /s /b datei` | Dateien und Ordnern | Durchsucht das Dateisystem live und exakt |
| `Get-ChildItem -Recurse -Filter datei` | Dateien (PowerShell) | Live, flexibel filterbar |
| `findstr "text" datei` | Text in einer Datei | Filtert Zeilen mit passendem Suchbegriff |
| `findstr /i "text" datei` | Text (Gross/Klein egal) | Findet z. B. `Noemi`, `noemi` und `NOEMI` |
| `findstr /s "text" *.*` | Text in ganzen Ordnern | Durchsucht alle Unterordner rekursiv |
| `where programm` | Ausführbarem Befehl | Zeigt den Pfad im `PATH` (z. B. `C:\Windows\System32\ssh.exe`) |
| `Get-Command programm` | Programm (PowerShell) | Zeigt Typ, Quelle und Pfad |

Welches Suchwerkzeug passt zu deiner Aufgabe?

```{mermaid}
flowchart LR
    A["Was suchst du?"] --> B{"Dateiname, Textinhalt<br>oder Programm?"}
    B -->|Dateiname / Ordner| C{"CMD oder<br>PowerShell?"}
    C -->|CMD| D["dir /s /b ..."]
    C -->|PowerShell| E["Get-ChildItem -Recurse ..."]
    B -->|Text in Dateien| F["findstr / Select-String"]
    B -->|Installationsort| G["where / Get-Command"]

    style A fill:#f3f4f6,stroke:#6b7280,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
    style E fill:#dcfce7,stroke:#16a34a,color:#000
    style F fill:#dbeafe,stroke:#2563eb,color:#000
    style G fill:#f3f4f6,stroke:#6b7280,color:#000
```

(windows-suche-dateien)=
## Dateien & Ordner finden

(windows-suche-dir)=
### `dir /s`

Durchsucht ein Verzeichnis und alle Unterordner live nach Dateien oder Ordnern anhand von Namen oder Attributen.

```bat
dir /s /b <name>
```

**Häufige Beispiele:**

```bat
dir /s /b station_table.json       REM Exakten Dateinamen ab aktuellem Ordner suchen
dir /s /b *.json                   REM Alle JSON-Dateien suchen (Wildcard *)
dir /s /b /a-d                     REM Nur Dateien auflisten (ohne Ordner)
dir /s /b /ad                      REM Nur Ordner auflisten (directories)
dir /s /b *.txt                    REM Nur Textdateien suchen
```

| Option | Bedeutung |
| :--- | :--- |
| `/s` | Durchsucht auch alle Unterordner (siehe {doc}`navigation`) |
| `/b` | Nur Pfade ausgeben, ohne Datum und Grösse |
| `/a-d` | Filtert ausschliesslich nach Dateien ({doc}`dateien`) |
| `/ad` | Filtert ausschliesslich nach Verzeichnissen ({doc}`ordner`) |
| `*` / `?` | Wildcards für beliebig viele / ein Zeichen |

```{admonition} Tipp: Gross-/Kleinschreibung
:class: tip

Windows unterscheidet bei Dateinamen **nicht** zwischen Gross- und Kleinschreibung. Ein `-iname` wie bei Linux ist deshalb nicht nötig.
```

(windows-suche-get-childitem)=
### `Get-ChildItem`

Die PowerShell-Variante von [](#windows-suche-dir). Sie ist flexibler und liefert Objekte, die sich weiter filtern lassen.

```powershell
Get-ChildItem -Recurse -Filter "*.json"
Get-ChildItem -Recurse -File -Filter "*.txt"
Get-ChildItem -Recurse -Directory
```

| Vergleich | `dir /s` (CMD) | `Get-ChildItem -Recurse` (PowerShell) |
| :--- | :--- | :--- |
| Geschwindigkeit | {bdg-success}`schnell` (einfache Textausgabe) | {bdg-warning}`etwas langsamer` (liefert Objekte) |
| Aktualität | Immer zu 100 % aktuell | Immer zu 100 % aktuell |
| Filter-Möglichkeiten | Name und Attribute | Sehr viele (Typ, Grösse, Datum) |

```{admonition} Hinweis: Kein locate
:class: note

Windows hat kein `locate`. Die Suchleiste im Explorer und im Startmenü nutzt einen eigenen Index, ist aber nicht per Befehl abfragbar. Für schnelle Suchen über alle Laufwerke gibt es das Gratis-Tool *Everything*.
```

(windows-suche-inhalt)=
## Textinhalte in Dateien durchsuchen

(windows-suche-findstr)=
### `findstr`

Durchsucht Dateien Zeile für Zeile nach einem bestimmten Textmuster (*find string*).

```bat
findstr "<text>" <datei>
```

**Beispiele:**

```bat
findstr "WebSocket" datei.txt              REM Alle Zeilen mit "WebSocket" anzeigen
findstr "ERROR" logfile.log                REM Alle Fehlerzeilen in einer Log-Datei finden
```

(windows-suche-findstr-optionen)=
### `findstr /i` und `findstr /s`

Mit Optionen wird [](#windows-suche-findstr) deutlich flexibler – besonders beim Durchsuchen ganzer Projekte oder beim Ignorieren von Gross-/Kleinschreibung.

**Gross- und Kleinschreibung ignorieren (`/i`):**

```bat
findstr /i "noemi" benutzer.txt
```

```text
Noemi
NOEMI
noemi
```

**Ganze Ordner rekursiv durchsuchen (`/s`):**

```bat
findstr /s "WebSocket" *.*
```

| Option | Bedeutung |
| :--- | :--- |
| `/i` | *ignore case* – ignoriert Gross- und Kleinschreibung |
| `/s` | *subdirectories* – durchsucht alle Dateien im Ordner und in Unterordnern |
| `/n` | Zeigt zusätzlich die genaue Zeilennummer des Treffers an |
| `/v` | Kehrt die Suche um (zeigt alle Zeilen, die den Text **nicht** enthalten) |

In PowerShell macht das `Select-String`:

```powershell
Select-String -Path *.txt -Pattern "Fehler"
Get-ChildItem -Recurse -File | Select-String "WebSocket"
```

```{admonition} Kombination mit anderen Befehlen
:class: note

`findstr` wird häufig über eine Pipe (`|`) genutzt, um Ausgaben anderer Befehle zu filtern – zum Beispiel `tasklist | findstr python` (siehe {doc}`prozesse`).
```

(windows-suche-programme)=
## Programme & Befehle lokalisieren

(windows-suche-where)=
### `where`

Zeigt den genauen Speicherort der ausführbaren Datei eines Befehls an.

```bat
where python
```

```text
C:\Users\noemi\AppData\Local\Programs\Python\Python312\python.exe
```

```{admonition} Achtung: PowerShell
:class: warning

In PowerShell ist `where` ein Alias für `Where-Object`. Schreibe dort `where.exe python`.
```

(windows-suche-get-command)=
### `Get-Command`

Zeigt in PowerShell den Typ und den Speicherort eines Befehls. Funktioniert auch für Cmdlets, Aliase und Funktionen. Windows hat kein `whereis`, `Get-Command` kommt am nächsten.

```powershell
Get-Command ssh
```

```text
CommandType     Name       Version    Source
-----------     ----       -------    ------
Application     ssh.exe    9.5.5.1    C:\Windows\System32\OpenSSH\ssh.exe
```

| Befehl | Zeigt |
| :--- | :--- |
| `where` | Den Pfad des Befehls, der beim Eintippen im Terminal ausgeführt wird |
| `Get-Command` | Typ (Programm, Cmdlet, Alias), Version und Pfad |

(windows-suche-fehler)=
## Häufige Fehler

| Problem / Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Zugriff verweigert` | Kein Leserecht auf Systemordner (z. B. unter `C:\Windows`) | Terminal als Administrator starten oder Fehler ausblenden (`2>nul`) |
| `Die Datei wurde nicht gefunden` | Falscher Name oder falscher Startordner | Mit `cd` und `dir` den Standort prüfen, Wildcards nutzen |
| `findstr` findet nichts trotz Treffer | Falsche Gross-/Kleinschreibung im Suchbegriff | Option `/i` ergänzen (`findstr /i "suchwort" datei`) |
| `where` gibt nichts aus | Programm nicht installiert oder nicht im `PATH` | Installation prüfen oder [](#windows-suche-dir) verwenden |
| `where` in PowerShell zeigt Fehler | `where` ist dort ein Alias für `Where-Object` | `where.exe` schreiben |

(windows-suche-ablauf)=
## Beispiel: Ein kleiner Ablauf

```bat
dir /s /b *.txt                         REM Alle Textdateien im aktuellen Ordner finden
findstr /s /n /i "Fehler" *.*           REM Alle Ordner rekursiv mit Zeilennummer nach "Fehler" durchsuchen
where python                            REM Prüfen, welche Python-Installation aktiv ist
```

```powershell
Get-Command ssh                         # Programmpfad von ssh anzeigen (PowerShell)
```

Dateien direkt lesen und bearbeiten: {doc}`dateien`. Systeminformationen und Pfade prüfen: {doc}`informationen`.

```{admonition} Merksätze
:class: important

1. `dir /s /b` sucht Dateien live und exakt (z. B. `dir /s /b *.json`), ein `locate` gibt es nicht.
2. `/a-d` filtert bei `dir` nach Dateien, `/ad` nach Ordnern.
3. `findstr` sucht Text **in** Dateien – mit `/i` ohne Gross-/Kleinschreibung, mit `/s` über ganze Ordner.
4. `where` zeigt, wo ein Befehl liegt; `Get-Command` zeigt zusätzlich Typ und Version.
5. In PowerShell `where.exe` statt `where` schreiben.
```

## Weiterführend (offizielle Dokumentation)

- [dir (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir): Dateien und Verzeichnisse auflisten und suchen
- [findstr (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr): Textmuster in Dateien suchen
- [where (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/where): Pfad ausführbarer Befehle anzeigen
- [Get-ChildItem (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem): Dateien rekursiv suchen
- [Select-String (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-string): Text in Dateien suchen
- [Get-Command (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command): Befehle und Programme lokalisieren

Zurück zu den Grundlagen: {doc}`basics`
