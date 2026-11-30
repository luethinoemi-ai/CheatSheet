(windows-basics)=
# Windows Basics

Kurzer Einstieg: Was Windows ist, wie es aufgebaut ist und wie du dich im Terminal zurechtfindest.

```{admonition} Auf einen Blick
:class: tip

- Windows ist ein **proprietäres** Betriebssystem von Microsoft → [](#windows-was-ist)
- Alles Wichtige steckt in **Bausteinen** wie Prozessen, Diensten und Registry → [](#windows-bausteine)
- Das Dateisystem startet bei **Laufwerken** wie `C:\` → [](#windows-verzeichnisse)
- Gesteuert wird per **Terminal** und **Shell** (CMD oder PowerShell) → [](#windows-terminal)
- Zugriff regeln die **Dateirechte** (ACL) → [](#windows-rechte)
```

---

(windows-was-ist)=
## Was ist Windows?

Windows ist ein **proprietäres Betriebssystem** von Microsoft. Der Quellcode ist nicht öffentlich und die Nutzung ist lizenzpflichtig.

Typische Einsatzgebiete:

- Desktop-PCs und Notebooks
- Unternehmensnetzwerke (Active Directory)
- Server (Windows Server)
- Softwareentwicklung (z. B. .NET, Visual Studio)

```{note}
Moderne Windows-Versionen basieren auf dem **Windows-NT-Kernel**. Zusammen mit Systemdiensten, Treibern und der grafischen Oberfläche entsteht daraus eine **Edition** wie Home, Pro, Enterprise oder Server.
```

### Aufbau eines Windows-Systems

Der Kernel sitzt zwischen Hardware und Programmen und verwaltet Speicher, Prozesse und Geräte.

```{mermaid}
flowchart TB
    U["Benutzer"] --> S["Shell / Programme"]
    S --> K["Kernel (NT)"]
    K --> H["Hardware"]

    style U fill:#dbeafe,stroke:#2563eb,color:#000
    style S fill:#dcfce7,stroke:#16a34a,color:#000
    style K fill:#fef9c3,stroke:#ca8a04,color:#000
    style H fill:#fee2e2,stroke:#dc2626,color:#000
```

| Schicht | Aufgabe |
| :--- | :--- |
| Benutzer | gibt Befehle ein oder startet Programme |
| Shell / Programme | übersetzt Eingaben und ruft den Kernel auf |
| Kernel | verwaltet {doc}`Prozesse <prozesse>`, Speicher und Geräte |
| Hardware | CPU, RAM, Festplatte, Netzwerkkarte |

---

(windows-konzepte)=
## Wichtige Konzepte

(windows-bausteine)=
### Wichtige Bausteine

Windows verwaltet viele Ressourcen über eigene Bereiche. Jeder Baustein hat dafür ein passendes Werkzeug.

| Was | Wo / Werkzeug | Mehr dazu |
| :--- | :--- | :--- |
| Normale Dateien | überall | {doc}`dateien` |
| Ordner | überall | {doc}`ordner` |
| Geräte | Geräte-Manager (`devmgmt.msc`) | siehe [](#windows-verzeichnisse) |
| Prozesse und Dienste | Task-Manager (`taskmgr`) | {doc}`prozesse` |
| Einstellungen | Registry (`regedit`) | {doc}`informationen` |

Beispiel: Die CPU-Infos lassen sich per PowerShell abfragen.

```powershell
Get-CimInstance Win32_Processor | Select-Object Name
```

(windows-verzeichnisse)=
### Verzeichnisstruktur

Das Dateisystem besteht aus **Laufwerken**, die je einen eigenen Baum haben. Jedes Laufwerk hat einen Buchstaben wie `C:`. Pfade werden mit `\` (Backslash) getrennt.

```{mermaid}
flowchart LR
    R["C:\"] --> win["C:\Windows"]
    R --> usr["C:\Users"]
    R --> pf["C:\Program Files"]
    R --> pf86["C:\Program Files (x86)"]
    R --> pd["C:\ProgramData"]
    usr --> me["C:\Users\noemi"]

    style R fill:#fef9c3,stroke:#ca8a04,color:#000
    style win fill:#dbeafe,stroke:#2563eb,color:#000
    style usr fill:#dcfce7,stroke:#16a34a,color:#000
    style pf fill:#dbeafe,stroke:#2563eb,color:#000
    style pf86 fill:#dbeafe,stroke:#2563eb,color:#000
    style pd fill:#f3f4f6,stroke:#6b7280,color:#000
    style me fill:#dcfce7,stroke:#16a34a,color:#000
```

| Verzeichnis | Bedeutung |
| :--- | :--- |
| `C:\` | Hauptlaufwerk, Ausgangspunkt des Dateisystems |
| `C:\Windows` | Betriebssystem und Systemdateien |
| `C:\Users` | Benutzerverzeichnisse (z. B. `C:\Users\noemi`) |
| `C:\Program Files` | Installierte 64-Bit-Programme |
| `C:\Program Files (x86)` | Installierte 32-Bit-Programme |
| `C:\ProgramData` | Gemeinsame Programmdaten für alle Benutzer |
| `%TEMP%` | Temporäre Dateien |

```{warning}
Windows nutzt `\` (Backslash) in Pfaden, Linux nutzt `/`. Die Gross-/Kleinschreibung spielt bei Dateinamen in Windows meist **keine** Rolle.
```

```{note}
`C:\Users\noemi` ist dein Home-Verzeichnis. Die Variable `%USERPROFILE%` zeigt direkt darauf.
```

---

(windows-terminal)=
## Terminal und Shell

Diese Begriffe werden oft vermischt:

| Begriff | Bedeutung |
| :--- | :--- |
| **Terminal** | Das Fenster, in dem du tippst (z. B. Windows Terminal) |
| **Shell** | Das Programm, das deine Befehle auswertet (**CMD** oder **PowerShell**) |
| **Befehl** | Die Anweisung, z. B. `dir` |

```{mermaid}
flowchart LR
    A["Du tippst<br/>dir"] --> B["Terminal"]
    B --> C["Shell (CMD / PowerShell)"]
    C --> D["Kernel"]
    D --> E["Ausgabe im Terminal"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#fef9c3,stroke:#ca8a04,color:#000
    style E fill:#f3f4f6,stroke:#6b7280,color:#000
```

### Die ersten Befehle

| Befehl | Bedeutung |
| :--- | :--- |
| `cd` | Aktuelles Verzeichnis anzeigen (ohne Argument) |
| `dir` | Dateien und Ordner anzeigen (**dir**ectory) |
| `cd Downloads` | In ein Verzeichnis wechseln (**c**hange **d**irectory) |
| `cd ..` | Eine Ebene nach oben |
| `cd %USERPROFILE%` | Zum Home-Verzeichnis |

```bat
cd                      REM C:\Users\noemi
dir                     REM Documents  Downloads
cd Downloads            REM wechselt in den Ordner
cd                      REM C:\Users\noemi\Downloads
```

Mehr zu diesen Befehlen: {doc}`navigation`, {doc}`ordner` und {doc}`dateien`.

```{tip}
- **Tab** vervollständigt Datei- und Ordnernamen.
- **Pfeil hoch** holt den letzten Befehl zurück.
- Hilfe zu jedem Befehl: `dir /?` in CMD oder `Get-Help Get-ChildItem` in PowerShell.
```

---

(windows-rechte)=
## Dateirechte

Windows nutzt **ACLs** (Access Control Lists). Jede Datei hat eine Liste, die pro **Benutzer** oder **Gruppe** festlegt, was erlaubt ist.

| Kürzel | Bedeutung |
| :---: | :--- |
| {bdg-success}`R` | Lesen (read) |
| {bdg-warning}`W` | Schreiben (write) |
| {bdg-danger}`F` | Vollzugriff (full control) |

Dazu kommen `RX` (Lesen und Ausführen) und `M` (Ändern).

### Rechte lesen

```text
icacls skript.bat
skript.bat NOEMI-PC\noemi:(F)
           BUILTIN\Users:(RX)
```

| Teil | Bedeutung |
| :---: | :--- |
| `NOEMI-PC\noemi` | Benutzer `noemi` auf dem Rechner `NOEMI-PC` |
| `(F)` | Vollzugriff |
| `BUILTIN\Users` | Gruppe aller Benutzer |
| `(RX)` | Lesen und Ausführen |

### Rechte setzen

Statt Zahlen werden Kürzel pro Benutzer oder Gruppe vergeben:

```bat
icacls skript.bat /grant noemi:(RX)
```

| Kürzel | Bedeutung | Typischer Einsatz |
| :---: | :--- | :--- |
| `R` | Lesen | normale Dateien |
| `RX` | Lesen und Ausführen | Skripte und Programme |
| `M` | Ändern | Dateien, die bearbeitet werden |
| `F` | Vollzugriff | nur für Besitzer oder Admins |

```{danger}
`Everyone:F` gibt **allen** Benutzern vollen Zugriff. Nur in Ausnahmefällen verwenden.
```

Alles Weitere (`takeown`, `attrib`, Vererbung): {doc}`dateirechte`.

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Windows = proprietäres Betriebssystem von Microsoft mit **NT-Kernel**.
2. Wichtige Bereiche: **Prozesse**, **Dienste**, **Registry**, Geräte-Manager.
3. Das Dateisystem besteht aus **Laufwerken** (`C:\`), Pfade nutzen `\`.
4. Terminal = Fenster, Shell = Interpreter (**CMD** oder **PowerShell**).
5. Rechte: `R`, `W`, `RX`, `M`, `F`, vergeben pro Benutzer oder Gruppe (ACL).
6. `icacls` für Rechte setzen, `Everyone:F` vermeiden.
```

---

## Weiterführend (offizielle Dokumentation)

- [Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands): Referenz für alle CMD-Befehle
- [PowerShell Dokumentation](https://learn.microsoft.com/en-us/powershell/): Shell und Cmdlets im Detail
- [icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls): Dateirechte setzen und anzeigen
- [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/): Terminal-Anwendung von Microsoft
- [Windows Registry](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry): Aufbau und Verwendung der Registry
