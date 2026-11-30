(windows-dateien)=
# Dateien

Dateien speichern Informationen wie Texte, Programme, Konfigurationen oder Logs. Hier lernst du, sie zu erstellen, anzuzeigen, zu kopieren, zu verschieben und zu löschen.

```{admonition} Auf einen Blick
:class: tip

- Erstellen und bearbeiten: `type nul >`, `notepad` → [](#windows-dateien-erstellen)
- Anzeigen: `type`, `more`, `Get-Content` → [](#windows-dateien-anzeigen)
- Kopieren, verschieben, löschen: `copy`, `move`, `del` → [](#windows-dateien-verwalten)
- Ordner statt Dateien? Siehe {doc}`ordner`
```

---

(windows-dateien-uebersicht)=
## Übersicht

| Befehl | Bedeutung | Risiko |
| :--- | :--- | :---: |
| `type nul >` | Erstellt eine leere Datei | {bdg-success}`harmlos` |
| `notepad` | Bearbeitet eine Datei im Editor | {bdg-success}`harmlos` |
| `type` | Zeigt den ganzen Inhalt an | {bdg-success}`harmlos` |
| `more` | Zeigt den Inhalt seitenweise an | {bdg-success}`harmlos` |
| `Get-Content -TotalCount` | Zeigt die ersten Zeilen (PowerShell) | {bdg-success}`harmlos` |
| `Get-Content -Tail` | Zeigt die letzten Zeilen (PowerShell) | {bdg-success}`harmlos` |
| `copy` | Kopiert Dateien | {bdg-warning}`überschreibt` |
| `move` | Verschiebt oder benennt um | {bdg-warning}`überschreibt` |
| `del` | Löscht Dateien | {bdg-danger}`endgültig` |

```{note}
Welche Rechte du für diese Befehle brauchst, steht unter {doc}`dateirechte`. Pfade und Wechsel zwischen Ordnern: {doc}`navigation`.
```

---

(windows-dateien-erstellen)=
## Dateien erstellen und bearbeiten

(windows-dateien-nul)=
### type nul

Erstellt eine neue, leere Datei.

```bat
type nul > test.txt
```

In PowerShell geht es auch so:

```powershell
New-Item test.txt
```

```{note}
Existiert die Datei schon, wird sie mit `type nul >` **überschrieben** (der Inhalt ist danach leer). `New-Item` meldet stattdessen einen Fehler.
```

(windows-dateien-notepad)=
### notepad

Öffnet eine Datei im Editor zur Bearbeitung.

```bat
notepad test.txt
```

| Tastenkombination | Bedeutung |
| :--- | :--- |
| `Strg + S` | Speichern |
| `Strg + F` | Suchen |
| `Alt + F4` | Beenden |

```{tip}
Existiert die Datei noch nicht, fragt Notepad, ob sie erstellt werden soll. Im Terminal selbst gibt es keinen eingebauten Editor wie `nano`, dafür kannst du `code test.txt` nutzen, falls VS Code installiert ist.
```

---

(windows-dateien-anzeigen)=
## Dateien anzeigen

Welcher Befehl passt?

```{mermaid}
flowchart TD
    A["Datei anzeigen"] --> B{"Wie gross ist<br/>die Datei?"}
    B -->|"kurz"| C["type"]
    B -->|"gross"| D{"Was brauchst du?"}
    D -->|"alles durchblättern"| E["more"]
    D -->|"nur den Anfang"| F["Get-Content -TotalCount"]
    D -->|"nur das Ende"| G["Get-Content -Tail"]
    G -->|"live mitlesen"| H["Get-Content -Wait"]

    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style E fill:#dbeafe,stroke:#2563eb,color:#000
    style F fill:#fef9c3,stroke:#ca8a04,color:#000
    style G fill:#fef9c3,stroke:#ca8a04,color:#000
    style H fill:#fee2e2,stroke:#dc2626,color:#000
```

(windows-dateien-type)=
### type

Gibt den gesamten Inhalt einer Datei aus.

```bat
type test.txt
```

```{note}
`type` eignet sich für **kurze** Dateien. Bei langen Dateien scrollt alles an dir vorbei, dann nimmst du [](#windows-dateien-more).
```

(windows-dateien-more)=
### more

Zeigt eine Datei seitenweise an.

```bat
more test.txt
```

| Taste | Bedeutung |
| :--- | :--- |
| `Enter` | Eine Zeile vor |
| `Leertaste` | Eine Seite vor |
| `Q` | Beenden |

```{tip}
Ideal für grosse Dateien und Logs. Mehr zum Suchen in Dateien: {doc}`suche`.
```

(windows-dateien-head)=
### Anfang anzeigen (head)

Windows hat kein `head`. In PowerShell zeigst du die **ersten** Zeilen so an:

```powershell
Get-Content test.txt -TotalCount 10    # erste 10 Zeilen
Get-Content test.txt -TotalCount 5     # erste 5 Zeilen
```

(windows-dateien-tail)=
### Ende anzeigen (tail)

Windows hat kein `tail`. In PowerShell zeigst du die **letzten** Zeilen so an:

```powershell
Get-Content test.txt -Tail 10                       # letzte 10 Zeilen
Get-Content test.txt -Tail 5                        # letzte 5 Zeilen
Get-Content C:\Windows\Logs\CBS\CBS.log -Wait       # live mitlesen
```

```{note}
`-Wait` zeigt neue Zeilen sofort an und wird oft für Logs genutzt. Beenden mit `Strg + C`. Zum Ordner `C:\Windows` siehe {ref}`Verzeichnisstruktur <windows-verzeichnisse>`.
```

---

(windows-dateien-verwalten)=
## Dateien kopieren, verschieben und löschen

(windows-dateien-copy)=
### copy

Kopiert eine Datei. Das Original bleibt bestehen.

```bat
copy test.txt kopie.txt
```

```text
Vorher:  test.txt
Nachher: test.txt  kopie.txt
```

```{note}
Ganze Ordner kopierst du mit `xcopy /e /i`. Details dazu in {doc}`ordner`.
```

(windows-dateien-move)=
### move

Verschiebt eine Datei **oder** benennt sie um.

```bat
move test.txt Dokumente\     REM verschieben
move test.txt neu.txt        REM umbenennen
```

```{tip}
Zum Umbenennen gibt es zusätzlich `ren test.txt neu.txt`. Verschieben und Umbenennen klappt aber auch hier mit `move`.
```

(windows-dateien-del)=
### del

Löscht eine Datei.

```bat
del test.txt
```

```{danger}
Mit `del` gelöschte Dateien landen **nicht** im Papierkorb und lassen sich normalerweise nicht wiederherstellen.
```

Mit Rückfrage vor dem Löschen:

```bat
del /p test.txt
```

(windows-dateien-ueberschreiben)=
### Überschreiben verhindern

```{warning}
`move` überschreibt vorhandene Dateien ohne Warnung. `copy` fragt in CMD bei einer vorhandenen Zieldatei meist nach, in Skripten aber nicht. Mit Optionen steuerst du das Verhalten.
```

```bat
copy /-Y test.txt ziel\
move /-Y test.txt ziel\
```

| Option | Bedeutung | Gilt für |
| :---: | :--- | :--- |
| `/-Y` | Vor dem Überschreiben nachfragen | `copy`, `move` |
| `/Y` | Ohne Nachfrage überschreiben | `copy`, `move` |
| `/p` | Vor dem Löschen nachfragen | `del` |

---

## Beispiel: Ein kleiner Ablauf

```bat
type nul > notizen.txt          REM Datei erstellen
notepad notizen.txt             REM Text schreiben und speichern
type notizen.txt                REM Inhalt prüfen
copy notizen.txt backup.txt     REM Sicherung anlegen
move notizen.txt Dokumente\     REM in einen Ordner verschieben
del backup.txt                  REM Sicherung wieder löschen
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. `type nul >` erstellt, `notepad` bearbeitet.
2. Kurz = `type`, lang = `more`, Anfang = `Get-Content -TotalCount`, Ende = `Get-Content -Tail`.
3. `Get-Content -Wait` liest Logs live mit.
4. `move` verschiebt **und** benennt um.
5. `del` ist endgültig, im Zweifel `del /p`.
6. `/-Y` schützt vor Überschreiben.
```

---

## Weiterführend (offizielle Dokumentation)

- [Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands): `type`, `more`, `copy`, `move`, `del`
- [Get-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content): Anfang, Ende und Live-Ansicht in PowerShell
- [New-Item](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item): Dateien und Ordner in PowerShell erstellen
- [Notepad (Microsoft)](https://support.microsoft.com/de-de/windows/verwenden-von-notepad): Editor und Tastenkombinationen

Zurück zu den Grundlagen: {doc}`basics`
