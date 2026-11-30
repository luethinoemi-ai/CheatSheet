
(windows-navigation)=
# Navigation

Navigation ist die wichtigste Grundlage im Terminal. Mit wenigen Befehlen siehst du, wo du bist, was im Ordner liegt und wie du in andere Verzeichnisse wechselst.

```{admonition} Auf einen Blick
:class: tip

- Wo bin ich? `cd` (ohne Argument) → [](#windows-nav-pwd)
- Was liegt hier? `dir` → [](#windows-nav-ls)
- Wohin will ich? `cd` → [](#windows-nav-cd)
- Wie schreibe ich den Weg? Absolut oder relativ → [](#windows-nav-pfade)
```

---

(windows-nav-uebersicht)=
## Übersicht

| Befehl | Bedeutung |
| :--- | :--- |
| `cd` | Aktuelles Verzeichnis anzeigen (CMD) |
| `dir` | Inhalt anzeigen |
| `dir /a` | Alles anzeigen, auch versteckte Dateien |
| `cd Ordner` | In einen Ordner wechseln |
| `cd ..` | Eine Ebene nach oben |
| `cd %USERPROFILE%` | Ins Home-Verzeichnis |
| `cd /d D:\Ordner` | Auch das Laufwerk wechseln |

Als Karte, ausgehend vom Home-Verzeichnis `C:\Users\noemi`:

```{mermaid}
flowchart TD
    R["C: (Laufwerk)"] --> U["Users"]
    U --> N["noemi (du bist hier)"]
    N --> P["Projects"]
    N --> D["Downloads"]
    P --> W["webseite"]

    style R fill:#f3f4f6,stroke:#6b7280,color:#000
    style U fill:#f3f4f6,stroke:#6b7280,color:#000
    style N fill:#dcfce7,stroke:#16a34a,color:#000
    style P fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dbeafe,stroke:#2563eb,color:#000
    style W fill:#fef9c3,stroke:#ca8a04,color:#000
```

| Ziel | Befehl von `C:\Users\noemi` aus |
| :--- | :--- |
| `Projects` | `cd Projects` |
| `webseite` | `cd Projects\webseite` |
| eine Ebene hoch (`Users`) | `cd ..` |
| ganz nach oben (`C:\`) | `cd \` |

Den Aufbau des Baums erklärt die {ref}`Verzeichnisstruktur <windows-verzeichnisse>`.

---

(windows-nav-pwd)=
## Aktuelles Verzeichnis (pwd)

Windows hat in CMD kein `pwd`. Ohne Argument gibt `cd` das aktuelle Arbeitsverzeichnis aus.

```bat
cd
```

```text
C:\Users\noemi\Projects
```

In PowerShell gibt es `pwd` (Alias für `Get-Location`):

```powershell
pwd
```

```{tip}
Bist du unsicher, wo du gerade bist, tippe `cd` bzw. `pwd`. Das lohnt sich besonders vor gefährlichen Befehlen wie `rmdir /s` oder `icacls /T` (siehe {ref}`Rekursiv anwenden <windows-dr-rekursiv>`).
```

---

(windows-nav-ls)=
## dir

Zeigt den Inhalt eines Verzeichnisses (**dir**ectory).

```bat
dir
```

```text
 Verzeichnis von C:\Users\noemi

18.11.2026  09:12    <DIR>          Dokumente
18.11.2026  09:12    <DIR>          Downloads
18.11.2026  09:12    <DIR>          Projects
```

### Die wichtigsten Optionen

| Befehl | Zeigt |
| :--- | :--- |
| `dir` | Liste mit Datum, Grösse und Namen |
| `dir /b` | Nur Namen |
| `dir /a` | Auch versteckte Dateien |
| `dir /a:h` | **Nur** versteckte Dateien |
| `dir /q` | Liste mit Besitzer |
| `dir /s` | Auch alle Unterordner |
| `dir Ordner` | Inhalt eines anderen Ordners, ohne hinzuwechseln |

### dir /a

```bat
dir /a /b
```

```text
.git
.gitignore
README.md
```

```{note}
In Windows ist eine Datei **nicht** versteckt, nur weil sie mit einem Punkt beginnt. Versteckt ist sie nur, wenn das Attribut `H` gesetzt ist (siehe `attrib` unter {ref}`icacls <windows-dr-icacls>`). Ordner wie `.git` werden von Git automatisch als versteckt markiert.
```

In PowerShell zeigst du versteckte Dateien mit `-Force`:

```powershell
Get-ChildItem -Force
```

---

(windows-nav-cd)=
## cd

Wechselt in ein anderes Verzeichnis (**c**hange **d**irectory).

```bat
cd Projects
```

### Wichtige Varianten

| Befehl | Ziel |
| :--- | :--- |
| `cd Projects` | In den Ordner `Projects` |
| `cd ..` | Eine Ebene nach oben |
| `cd ..\..` | Zwei Ebenen nach oben |
| `cd %USERPROFILE%` | Ins Home-Verzeichnis (CMD) |
| `cd ~` | Ins Home-Verzeichnis (PowerShell) |
| `cd \` | Ins Root-Verzeichnis des Laufwerks |
| `cd /d D:\Daten` | Laufwerk **und** Ordner wechseln |
| `D:` | Nur das Laufwerk wechseln |

```text
Vorher:  C:\Users\noemi\Projects
cd ..
Nachher: C:\Users\noemi
```

### Zurück zum vorherigen Ordner

Windows hat kein `cd -` (nur PowerShell 7 kennt es). Dafür gibt es `pushd` und `popd`:

```bat
pushd C:\Windows      REM merkt sich den aktuellen Ordner und wechselt
popd                  REM springt zurück
```

```{tip}
- **Tab** vervollständigt Ordnernamen. Tippe `cd Pro` und drücke Tab.
- Bei Namen mit Leerzeichen setzt du Anführungszeichen: `cd "Meine Dokumente"`.
- Ein Laufwerkswechsel klappt mit `cd` allein nicht, du brauchst `cd /d` oder `D:`.
```

---

(windows-nav-pfade)=
## Absolute und relative Pfade

Ein **Pfad** beschreibt den Weg zu einer Datei oder einem Ordner. Es gibt zwei Arten.

| Art | Beginnt mit | Hängt vom Standort ab? |
| :--- | :--- | :---: |
| {bdg-success}`absolut` | Laufwerk (`C:\`) oder `\` | nein |
| {bdg-primary}`relativ` | Ordnername, `.` oder `..` | ja |

### Absoluter Pfad

Beginnt immer beim Laufwerk, z. B. `C:\`, und funktioniert von überall.

```bat
cd C:\Users\noemi\Projects
```

### Relativer Pfad

Bezieht sich auf das aktuelle Verzeichnis.

```bat
cd Projects
```

```{note}
Ein absoluter Pfad führt von überall zum selben Ziel. Ein relativer Pfad führt je nach Standort woandershin.
```

### Pfad-Kürzel

| Kürzel | Bedeutung |
| :---: | :--- |
| `\` | Trenner zwischen Ordnern (oder Root des Laufwerks) |
| `%USERPROFILE%` | Home-Verzeichnis des Benutzers (CMD) |
| `~` | Home-Verzeichnis des Benutzers (PowerShell) |
| `.` | Aktuelles Verzeichnis |
| `..` | Übergeordnetes Verzeichnis |

Beispiel: Von `C:\Users\noemi\Projects` aus zeigen diese drei Befehle auf denselben Ort:

```bat
cd C:\Users\noemi\Downloads      REM absolut
cd ..\Downloads                  REM relativ
cd %USERPROFILE%\Downloads       REM über das Home-Verzeichnis
```

```{warning}
`C:\` ist das Root-Verzeichnis eines Laufwerks, `C:\Users\noemi` dein Home. Das ist nicht dasselbe (siehe {ref}`Verzeichnisstruktur <windows-verzeichnisse>`). Windows nutzt `\`, die meisten Programme und PowerShell akzeptieren aber auch `/`.
```

---

(windows-nav-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Das System kann den angegebenen Pfad nicht finden.` | Tippfehler oder falscher Standort | `cd` und `dir` prüfen, Tab nutzen |
| `Zugriff verweigert` | Fehlendes Recht auf dem Ordner | Rechte prüfen, siehe {ref}`Rechte <windows-dr-rechte>` |
| `Die Syntax für den Dateinamen, Verzeichnisnamen oder die Datenträgerbezeichnung ist falsch.` | Ungültige Zeichen im Pfad (z. B. `"`, `?`, `*`) | Pfad prüfen, Anführungszeichen richtig setzen |
| `Das System kann das angegebene Laufwerk nicht finden.` | Laufwerk existiert nicht | Laufwerksbuchstabe prüfen |
| Ordner wechselt nicht | Anderes Laufwerk, `cd` ohne `/d` | `cd /d D:\Ordner` nutzen |

```{warning}
Windows unterscheidet **nicht** zwischen Gross- und Kleinschreibung. `Downloads` und `downloads` sind derselbe Ordner. Das ist der Unterschied zu Linux.
```

---

## Beispiel: Ein kleiner Ablauf

```bat
cd                   REM C:\Users\noemi
dir                  REM Downloads  Projects
cd Projects          REM in den Ordner wechseln
dir /a               REM alles anzeigen, auch Versteckte
cd ..                REM zurück nach oben
cd /d D:\Daten       REM Laufwerk und Ordner wechseln
cd /d %USERPROFILE%  REM zurück ins Home-Verzeichnis
```

Weiter mit Dateien und Ordnern: {doc}`dateien`, {doc}`ordner`. Dateien finden: {doc}`suche`.

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. `cd` (ohne Argument) = wo bin ich, `dir` = was liegt hier, `cd Ordner` = wohin.
2. `dir /a` zeigt auch versteckte Dateien (Attribut `H`, nicht der Punkt).
3. `..` = eine Ebene hoch, `%USERPROFILE%` = Home, `pushd`/`popd` = zurück.
4. Absolut beginnt mit `C:\` (Laufwerk), relativ nicht.
5. Gross- und Kleinschreibung zählt **nicht**.
6. Tab vervollständigt, `cd /d` wechselt das Laufwerk.
```

---

## Weiterführend (offizielle Dokumentation)

- [cd (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd): Verzeichnis wechseln, `/d` und Optionen
- [dir (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir): alle Optionen
- [pushd (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pushd): Ordner merken und zurückspringen
- [Set-Location (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-location): `cd` in PowerShell
- [Get-ChildItem (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem): `dir` in PowerShell
- [Dateien, Pfade und Namespaces (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file): wie Windows Pfade aufbaut

Zurück zu den Grundlagen: {doc}`basics`
