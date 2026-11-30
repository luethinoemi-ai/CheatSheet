
(windows-prozesse)=
# Prozesse

Prozesse sind laufende Programme oder Befehle. Windows weist jedem Prozess beim Start eine eindeutige Nummer zu – die **PID** (*Process ID*). Mit wenigen Befehlen kannst du laufende Prozesse anzeigen, überwachen, gezielt suchen und beenden.

```{admonition} Kurzcheck: Was willst du tun?
:class: tip

- Laufende Programme & PIDs sehen? `tasklist` / `Get-Process` → [](#windows-proz-anzeigen)
- Nach einem bestimmten Programm suchen? `tasklist | findstr` → [](#windows-proz-suchen)
- Hängenden Prozess stoppen? `taskkill` / `taskkill /f` → [](#windows-proz-beenden)
```

(windows-proz-uebersicht)=
## Übersicht

| Befehl | Bedeutung |
| :--- | :--- |
| `tasklist` | Momentaufnahme aller laufenden Prozesse anzeigen |
| `tasklist /v` | Alle Prozesse mit Benutzer, Status und Fenstertitel anzeigen |
| `tasklist \| findstr name` | Gezielt nach einem Prozessnamen und seiner PID suchen |
| `Get-Process` | Prozesse in PowerShell anzeigen (inklusive CPU und RAM) |
| `taskmgr` | Task-Manager öffnen (Prozesse und Auslastung live) |
| `taskkill /PID 1234` | Prozess sauber beenden (fragt das Programm zum Beenden auf) |
| `taskkill /F /PID 1234` | Prozess sofort erzwingen und beenden (Notfall-Stopp) |
| `Strg + C` | Aktuell im Vordergrund laufenden Terminal-Befehl abbrechen |

So gehst du vor, wenn ein Programm hängt oder beendet werden muss:

```{mermaid}
flowchart LR
    A["1. Prozess & PID finden<br>tasklist | findstr name"] --> B["2. Sauber beenden<br>taskkill /PID"]
    B --> C{"Läuft der Prozess<br>immer noch?"}
    C -->|Nein| D["Erledigt!"]
    C -->|Ja| E["3. Sofort erzwingen<br>taskkill /F /PID"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#f3f4f6,stroke:#6b7280,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
```

(windows-proz-anzeigen)=
## Prozesse anzeigen & überwachen

(windows-proz-tasklist)=
### `tasklist`

Zeigt eine statische Momentaufnahme der aktuell laufenden Prozesse (*task list*).

```bat
tasklist
```

| Befehl | Zeigt |
| :--- | :--- |
| `tasklist` | Alle Prozesse mit Name, PID, Sitzung und Speicherverbrauch |
| `tasklist /v` | Zusätzlich Benutzer, Status und Fenstertitel |
| `tasklist /fi "STATUS eq not responding"` | Nur Prozesse, die nicht mehr reagieren |
| `Get-Process` | PowerShell-Variante mit CPU-Zeit und Arbeitsspeicher |

(windows-proz-taskmgr)=
### `taskmgr` und `Get-Process`

Windows hat kein `top` im Terminal. Die Echtzeit-Ansicht ist der **Task-Manager**, den du auch per Befehl öffnest:

```bat
taskmgr
```

Tastenkürzel: `Strg + Umschalt + Esc`.

**Angezeigte Kennzahlen im Überblick:**
- **CPU-Auslastung:** Wie stark der Prozessor aktuell ausgelastet ist
- **Arbeitsspeicher (RAM):** Wie viel Speicher belegt und noch frei ist
- **PID & Benutzername:** Prozess-ID und ausführender Benutzer (siehe auch {doc}`informationen`)
- **CPU / Arbeitsspeicher:** Ressourcenverbrauch pro einzelnem Programm

Live im Terminal geht es in PowerShell so:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

```{admonition} Steuerung im Task-Manager
:class: note

Reiter **Prozesse** zeigt Programme, **Details** zeigt die PID, **Leistung** die Auslastung. Mit Klick auf die Spaltenköpfe sortierst du nach CPU oder Arbeitsspeicher. Rechtsklick → **Task beenden** stoppt einen Prozess.
```

(windows-proz-suchen)=
## Gezielt nach Prozessen suchen

Oft laufen hunderte Prozesse gleichzeitig. Mit einer Pipe (`|`) leitest du die Ausgabe von [](#windows-proz-tasklist) an `findstr` weiter, um gezielt nach einem Namen zu filtern (mehr zur Suche unter {doc}`suche`).

```bat
tasklist | findstr python
```

Alternativ direkt mit Filter:

```bat
tasklist /fi "IMAGENAME eq python.exe"
```

**Beispielausgabe:**

```text
python.exe                    4809 Console                    1     25.312 K
```

| Wert | Spalte | Bedeutung |
| :--- | :--- | :--- |
| `python.exe` | `Abbildname` | Name des Programms |
| `4809` | `PID` | Eindeutige Prozess-ID (wird für [](#windows-proz-taskkill) benötigt) |
| `Console` | `Sitzungsname` | Sitzung, in der der Prozess läuft |
| `25.312 K` | `Speicherauslastung` | Belegter Arbeitsspeicher |

```{admonition} Tipp
:class: tip

Anders als unter Linux taucht `findstr` selbst nicht in der Ausgabe auf, weil `tasklist` nur Prozesse zur Zeit des Aufrufs zeigt. Es kann aber mehrere Prozesse mit demselben Namen geben (z. B. mehrere `chrome.exe`). Achte darauf, die richtige PID zu nehmen. In PowerShell geht es mit `Get-Process python`.
```

(windows-proz-beenden)=
## Prozesse beenden

(windows-proz-taskkill)=
### `taskkill`

Sendet ein Beendigungssignal an einen laufenden Prozess anhand seiner **PID** (ermittelt über [](#windows-proz-tasklist) oder [](#windows-proz-taskmgr)).

**1. Normal und sauber beenden:**

```bat
taskkill /PID 4809
```

**2. Sofortiges Beenden erzwingen (`/F` = force):**

```bat
taskkill /F /PID 4809
```

**3. Alle Prozesse mit einem Namen beenden:**

```bat
taskkill /IM python.exe
```

| Variante | Verhalten | Empfehlung |
| :--- | :--- | :--- |
| `taskkill /PID 4809` | Bittet das Programm, sich sauber zu beenden und offene Dateien zu speichern | {bdg-success}`immer zuerst testen` |
| `taskkill /F /PID 4809` | Windows stoppt den Prozess sofort und ohne Rückfrage | {bdg-danger}`nur im Notfall` |
| `taskkill /IM name.exe` | Beendet alle Prozesse mit diesem Namen | {bdg-warning}`mit Vorsicht` |

In PowerShell:

```powershell
Stop-Process -Id 4809
Stop-Process -Id 4809 -Force
Stop-Process -Name python
```

```{admonition} Achtung: Datenverlust bei /F
:class: warning

Bei `taskkill /F` hat das Programm **keine Chance mehr**, geöffnete Dateien zu speichern, Datenbanken sauber zu schliessen oder temporäre Dateien aufzuräumen. Nutze `/F` erst, wenn ein normales `taskkill /PID` nicht funktioniert.
```

(windows-proz-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Zugriff verweigert` | Der Prozess gehört einem anderen Benutzer oder dem System | Terminal als Administrator starten (siehe {doc}`dateirechte` / {doc}`basics`) |
| `Der Prozess "1234" wurde nicht gefunden.` | Die angegebene PID existiert nicht mehr (Prozess bereits beendet) | Mit [](#windows-proz-tasklist) aktuelle PID erneut prüfen |
| `Dieser Prozess kann nur zwangsweise beendet werden (Option /F).` | Das Programm ignoriert das normale Beenden | Mit `taskkill /F /PID` das sofortige Beenden erzwingen |
| Prozess läuft nach `taskkill` weiter | Das Programm hängt fest oder startet sich selbst neu | Mit `/F` erzwingen, ggf. zugehörigen Dienst stoppen |

(windows-proz-ablauf)=
## Beispiel: Ein kleiner Ablauf

```bat
tasklist | findstr python       REM PID des laufenden Python-Skripts herausfinden (z. B. 4809)
taskkill /PID 4809              REM Prozess zuerst sauber beenden
tasklist | findstr 4809         REM Prüfen, ob der Prozess noch läuft
taskkill /F /PID 4809           REM Falls er noch hängt: sofort erzwingen
taskmgr                         REM Systemauslastung anschliessend kontrollieren
```

Systeminformationen und Auslastung genauer prüfen: {doc}`informationen`. Dateien und Texte durchsuchen: {doc}`suche`.

```{admonition} Merksätze
:class: important

1. Jeder laufende Prozess hat eine eindeutige **PID** (Process ID).
2. `tasklist | findstr name` findet die PID eines bestimmten Programms.
3. Der **Task-Manager** (`taskmgr`) zeigt Prozesse und CPU-/RAM-Last live an.
4. Immer zuerst `taskkill /PID` (sauber) versuchen, erst danach `taskkill /F /PID` (Notfall).
5. Ein direkt im Terminal laufender Befehl lässt sich meist mit `Strg + C` stoppen.
```

## Weiterführend (offizielle Dokumentation)

- [tasklist (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist): Laufende Prozesse anzeigen und filtern
- [taskkill (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/taskkill): Prozesse beenden
- [Get-Process (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process): Prozesse in PowerShell anzeigen
- [Stop-Process (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/stop-process): Prozesse in PowerShell beenden
- [findstr (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr): Text in Ausgaben und Dateien suchen

Zurück zu den Grundlagen: {doc}`basics`
