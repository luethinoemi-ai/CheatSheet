
(windows-ordner)=
# Ordner

Verzeichnisse (Ordner) strukturieren deine Dateien unter Windows. Mit wenigen Grundbefehlen kannst du Ordner erstellen, kopieren, verschieben, umbenennen und sicher wieder löschen.

```{admonition} Kurzcheck: Was willst du tun?
:class: tip

- Neuen Ordner anlegen? `mkdir` → [](#windows-ord-erstellen)
- Ordner kopieren, verschieben oder umbenennen? `xcopy` / `move` / `ren` → [](#windows-ord-verwalten)
- Leeren oder vollen Ordner löschen? `rmdir` / `rmdir /s` → [](#windows-ord-loeschen)
```

(windows-ord-uebersicht)=
## Übersicht

| Befehl | Bedeutung |
| :--- | :--- |
| `mkdir Ordner` | Neuen Ordner erstellen |
| `mkdir A\B\C` | Ganze Ordnerstruktur inklusive Unterordner erstellen |
| `xcopy Quelle Ziel /e /i` | Ordner inklusive Inhalt kopieren (`/e` = auch Unterordner) |
| `move Quelle Ziel` | Ordner verschieben |
| `ren Alt Neu` | Ordner umbenennen |
| `rmdir Ordner` | Nur einen **leeren** Ordner löschen |
| `rmdir /s Ordner` | Ordner **samt gesamtem Inhalt** unwiderruflich löschen |

Welcher Löschbefehl passt zu deiner Situation?

```{mermaid}
flowchart LR
    A["Ordner löschen"] --> B{"Ist der Ordner<br>komplett leer?"}
    B -->|Ja| C["rmdir Ordner<br>(sicher, löscht nur leere Ordner)"]
    B -->|Nein| D{"Standort mit<br>cd geprüft?"}
    D -->|Nein| E["Zuerst cd & dir<br>ausführen!"]
    D -->|Ja| F["rmdir /s Ordner<br>(unwiderruflich!)"]

    style A fill:#f3f4f6,stroke:#6b7280,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#dbeafe,stroke:#2563eb,color:#000
    style E fill:#fef9c3,stroke:#ca8a04,color:#000
    style F fill:#fee2e2,stroke:#dc2626,color:#000
```

(windows-ord-erstellen)=
## Ordner erstellen

(windows-ord-mkdir)=
### `mkdir`

Erstellt ein oder mehrere neue Verzeichnisse (*make directory*). Die Kurzform `md` funktioniert ebenfalls.

```bat
mkdir Projekte
```

**Verschachtelte Unterordner auf einmal erstellen:**

```bat
mkdir Schule\Windows\Befehle
```

| Eigenschaft | Verhalten |
| :--- | :--- |
| Mit CMD-Erweiterungen (Standard) | Fehlende übergeordnete Ordner werden automatisch miterstellt |
| Ordner existiert schon | Fehlermeldung, es wird nichts verändert |
| Mehrere Ordner | Mehrere Namen hintereinander angeben, durch Leerzeichen getrennt |

```{admonition} Tipp: Mehrere Ordner gleichzeitig
:class: tip

In CMD gibst du mehrere Namen hintereinander an: `mkdir src docs tests`. In PowerShell geht auch `New-Item -ItemType Directory -Path Projekt\src, Projekt\docs -Force`. Das `-Force` verhindert einen Fehler bei bestehenden Ordnern.
```

(windows-ord-verwalten)=
## Kopieren, Verschieben & Umbenennen

(windows-ord-xcopy)=
### `xcopy`

Kopiert Dateien oder ganze Verzeichnisse. Für Ordner brauchst du die Option `/e` (auch Unterordner und leere Ordner), sonst werden Unterordner übersprungen.

**Einzelne Datei kopieren (siehe auch {doc}`dateien`):**

```bat
copy bericht.txt kopie.txt
```

**Ganzen Ordner inklusive Unterordner kopieren:**

```bat
xcopy Projekte Backup /e /i
```

| Befehl | Ergebnis |
| :--- | :--- |
| `xcopy Projekte Backup /e /i` | Kopiert `Projekte` nach `Backup` (`/i` erstellt `Backup` als Ordner, falls nicht vorhanden) |
| `xcopy Projekte Backup /e /i /k /o` | Kopiert zusätzlich Attribute und Berechtigungen (siehe {doc}`dateirechte`) |
| `robocopy Projekte Backup /e` | Modernere Alternative, robuster bei grossen Ordnern |

```{admonition} Hinweis
:class: note

`copy` kopiert nur Dateien, keine Ordner. In PowerShell geht es mit `Copy-Item Projekte Backup -Recurse`.
```

(windows-ord-move)=
### `move` und `ren`

Verschiebt Dateien und Ordner an einen neuen Ort (`move`) oder benennt sie um (`ren`, *rename*). Im Gegensatz zu [](#windows-ord-xcopy) braucht `move` bei Ordnern **keine** Zusatzoption.

**Ordner umbenennen (bleibt im selben Verzeichnis):**

```bat
ren Projekt Projekt_Alt
```

**Ordner in ein anderes Verzeichnis verschieben:**

```bat
move Projekt Dokumente\
```

```{admonition} Hinweis
:class: note

`ren` ändert nur den Namen, du darfst beim neuen Namen **keinen Pfad** angeben. `move` kann einen Ordner auch umbenennen, aber nur auf demselben Laufwerk. Zwischen verschiedenen Laufwerken (z. B. `C:` nach `D:`) funktioniert `move` bei Ordnern nicht, dafür nimmst du `robocopy /move`.
```

(windows-ord-loeschen)=
## Ordner löschen

(windows-ord-rmdir)=
### `rmdir`

Löscht ausschliesslich **leere** Verzeichnisse (*remove directory*). Die Kurzform `rd` funktioniert ebenfalls.

```bat
rmdir Projekte
```

| Eigenschaft | Verhalten |
| :--- | :--- |
| Ordner ist leer | Ordner wird sauber entfernt |
| Ordner enthält Dateien | Abbruch mit Fehlermeldung (`Das Verzeichnis ist nicht leer.`) |

(windows-ord-rmdir-s)=
### `rmdir /s`

Löscht Verzeichnisse inklusive aller Unterordner und Dateien.

**Einzelne Datei löschen (siehe {doc}`dateien`):**

```bat
del bericht.txt
```

**Ordner inklusive komplettem Inhalt löschen:**

```bat
rmdir /s Projekte
```

| Option | Wirkung | Gefahrenstufe |
| :--- | :--- | :--- |
| `rmdir /s Ordner` | Löscht Ordner und gesamten Inhalt, fragt einmal nach (J/N) | {bdg-warning}`hoch` |
| `rmdir /s /q Ordner` | Löscht ohne Rückfrage (`/q` = quiet) | {bdg-danger}`kritisch` |
| `Remove-Item Ordner -Recurse` | PowerShell-Variante, fragt bei vollen Ordnern nach | {bdg-warning}`hoch` |
| `Remove-Item Ordner -Recurse -Force` | PowerShell, erzwingt Löschung ohne Rückfrage | {bdg-danger}`kritisch` |

```{admonition} Achtung: Kein Papierkorb!
:class: warning

Im Terminal gibt es **keinen Papierkorb**. Mit `rmdir /s` gelöschte Daten sind sofort und dauerhaft weg. Prüfe vor dem Ausführen immer mit `cd` und `dir` (siehe {doc}`navigation`), ob du im richtigen Verzeichnis bist!
```

(windows-ord-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Das Verzeichnis ist nicht leer.` | `rmdir` auf einen Ordner mit Inhalt angewendet | Inhalt zuerst prüfen (`dir /a`, auch versteckte Dateien!) oder [](#windows-ord-rmdir-s) nutzen |
| `Ein Unterverzeichnis oder eine Datei mit dem angegebenen Namen existiert bereits.` | `mkdir` auf einen bereits vorhandenen Ordner | Name prüfen oder bestehenden Ordner verwenden |
| `Zugriff verweigert` | Fehlende Rechte im übergeordneten Ordner | Berechtigungen prüfen (siehe {doc}`dateirechte`), ggf. als Administrator starten |
| `Der Prozess kann nicht auf die Datei zugreifen, da sie von einem anderen Prozess verwendet wird.` | Ordner oder Datei darin ist in einem Programm geöffnet | Programm schliessen (siehe {doc}`prozesse`) und erneut versuchen |
| `Das System kann die angegebene Datei nicht finden.` | `ren` oder `move` mit falschem Namen oder Pfad | Tippfehler prüfen, mit `dir` kontrollieren |

(windows-ord-ablauf)=
## Beispiel: Ein kleiner Ablauf

```bat
mkdir Schule\Windows\Uebungen       REM Verschachtelte Ordner anlegen
xcopy Schule Schule_Backup /e /i    REM Komplettes Backup erstellen
move Schule\Windows\Uebungen Schule\  REM Ordner eine Ebene nach oben verschieben
rmdir Schule\Windows                REM Jetzt leeren Ordner sicher entfernen
rmdir /s Schule_Backup              REM Backup-Ordner samt Inhalt löschen
```

Weiter mit einzelnen Dateien arbeiten: {doc}`dateien`. Berechtigungen auf Ordnern verwalten: {doc}`dateirechte`.

```{admonition} Merksätze
:class: important

1. `mkdir` erstellt ganze Ordnerpfade auf einmal (mit aktivierten CMD-Erweiterungen).
2. `xcopy /e /i` braucht für Ordner immer `/e` – `move` braucht keine Zusatzoption, `copy` kopiert nur Dateien.
3. `ren` benennt um, `move` verschiebt (auf demselben Laufwerk auch umbenennen).
4. `rmdir` löscht nur komplett leere Ordner (inklusive versteckter Dateien).
5. `rmdir /s` löscht alles ohne Papierkorb – vorher immer `cd` und `dir` prüfen!
```

## Weiterführend (offizielle Dokumentation)

- [mkdir (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mkdir): Verzeichnisse erstellen
- [rmdir (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rmdir): Verzeichnisse entfernen, `/s` und `/q`
- [xcopy (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/xcopy): Dateien und Ordner kopieren
- [robocopy (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy): Robuste Kopie für grosse Datenmengen
- [move (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/move): Dateien und Ordner verschieben
- [ren (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ren): Dateien und Ordner umbenennen

Zurück zur Navigation: {doc}`navigation`
