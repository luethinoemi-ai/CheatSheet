(windows-dateirechte)=
# Dateirechte

Dateirechte legen fest, wer auf Dateien und Ordner zugreifen darf und was er damit tun darf.

```{admonition} Auf einen Blick
:class: tip

- Rechte gelten pro **Benutzer** oder **Gruppe** (ACL) → [](#windows-dr-gruppen)
- Wichtige Rechte: `R`, `W`, `RX`, `M`, `F` → [](#windows-dr-rechte)
- Rechte lesen mit `icacls` → [](#windows-dr-anzeigen)
- Rechte ändern mit `icacls /grant` → [](#windows-dr-icacls)
- Besitzer ändern mit `takeown` → [](#windows-dr-takeown)
```

---

(windows-dr-gruppen)=
## Benutzer und Gruppen

Jede Datei hat eine **ACL** (Access Control List). Das ist eine Liste von Einträgen, die pro Benutzer oder Gruppe festlegt, was erlaubt oder verboten ist.

| Ziel | Beispiel | Bedeutung |
| :--- | :--- | :--- |
| Benutzer | `noemi` | Ein einzelner Benutzer |
| Gruppe | `Users`, `Administrators` | Alle Mitglieder der Gruppe |
| Alle | `Everyone` | Jeder, auch Gäste |

Windows prüft die Einträge und **Verbote haben Vorrang**:

```{mermaid}
flowchart TD
    A["Zugriff auf Datei"] --> B{"Gibt es ein<br/>Verbot (Deny)?"}
    B -->|"ja"| C["Zugriff verweigert"]
    B -->|"nein"| D{"Gibt es eine<br/>Erlaubnis (Allow)?"}
    D -->|"ja"| E["Zugriff erlaubt"]
    D -->|"nein"| F["Zugriff verweigert"]

    style C fill:#fee2e2,stroke:#dc2626,color:#000
    style E fill:#dcfce7,stroke:#16a34a,color:#000
    style F fill:#fee2e2,stroke:#dc2626,color:#000
```

```{note}
Bist du in mehreren Gruppen, werden die Rechte **zusammengezählt**. Ein einziges Verbot (Deny) überstimmt aber alle Erlaubnisse.
```

---

(windows-dr-rechte)=
## Die wichtigsten Rechte

| Kürzel | Bedeutung |
| :---: | :--- |
| {bdg-success}`R` | Lesen (read) |
| {bdg-warning}`W` | Schreiben (write) |
| {bdg-success}`RX` | Lesen und Ausführen |
| {bdg-warning}`M` | Ändern (modify), inklusive Löschen |
| {bdg-danger}`F` | Vollzugriff (full control) |

Bei **Ordnern** bedeuten die Rechte etwas anderes:

| Recht | Bei Dateien | Bei Ordnern |
| :---: | :--- | :--- |
| `R` | Inhalt lesen | Inhalt anzeigen (`dir`) |
| `W` | Inhalt ändern | Dateien und Unterordner erstellen |
| `RX` | Datei ausführen | Ordner betreten und durchsuchen (`cd`) |
| `M` | Ändern und löschen | Inhalt ändern und löschen |

```{warning}
`F` erlaubt auch, die Rechte selbst zu ändern und den Besitz zu übernehmen. Für normale Arbeit reicht meist `M`.
```

Mehr zu Ordnern: {doc}`ordner`.

---

(windows-dr-anzeigen)=
## Rechte anzeigen

```bat
icacls skript.bat
```

```text
skript.bat NOEMI-PC\noemi:(F)
           BUILTIN\Administrators:(F)
           BUILTIN\Users:(RX)
```

### Ein Eintrag

| Teil | Bedeutung |
| :---: | :--- |
| `NOEMI-PC\noemi` | Benutzer `noemi` auf dem Rechner `NOEMI-PC` |
| `BUILTIN\Administrators` | Gruppe der Administratoren |
| `BUILTIN\Users` | Gruppe aller normalen Benutzer |
| `(F)` | Vollzugriff |
| `(RX)` | Lesen und Ausführen |

### Weitere Anzeigen

| Teil | Bedeutung |
| :--- | :--- |
| `icacls ordner` | Rechte eines Ordners |
| `dir /q` | Besitzer der Dateien anzeigen |
| `attrib datei` | Attribute wie Schreibschutz (`R`) |

```{tip}
Eigenen Benutzer und Gruppen anzeigen: `whoami`, `whoami /groups`, `net user noemi`.
```

---

(windows-dr-vererbung)=
## Vererbung statt Zahlen

Windows kennt keine Zahlenrechte wie `755`. Dafür **erben** Dateien die Rechte vom Ordner, in dem sie liegen. Gesteuert wird das mit Zusätzen hinter dem Recht:

| Zusatz | Bedeutung |
| :---: | :--- |
| `(OI)` | Object Inherit: gilt für Dateien im Ordner |
| `(CI)` | Container Inherit: gilt für Unterordner |
| `(I)` | Dieses Recht wurde **geerbt** |
| `(IO)` | Inherit Only: gilt nur für Inhalte, nicht für den Ordner selbst |

```text
BUILTIN\Users:(OI)(CI)(RX)
```

Das heisst: Die Gruppe `Users` darf in diesem Ordner **und** in allen Dateien und Unterordnern lesen und ausführen.

---

(windows-dr-icacls)=
## icacls

Zeigt und ändert die Rechte einer Datei oder eines Ordners (**i**mproved **c**hange **acl**s).

### Rechte setzen

```bat
icacls skript.bat /grant noemi:(RX)
icacls daten.txt /grant noemi:(M)
icacls privat.txt /grant:r noemi:(F)
```

| Befehl | Bedeutung | Typische Verwendung |
| :--- | :--- | :--- |
| `(RX)` | Lesen und Ausführen | Skripte und Programme |
| `(R)` | Nur Lesen | Normale Dateien |
| `(M)` | Ändern | Dateien, die bearbeitet werden |
| `(F)` | Vollzugriff | Nur für Besitzer oder Admins |

### Mit Operatoren

Aufbau: **Datei** + **Operator** + **Benutzer:(Recht)**

| Operator | Bedeutung |
| :--- | :--- |
| `/grant` | Recht **hinzufügen** |
| `/grant:r` | Rechte **ersetzen** (alte Rechte des Benutzers fallen weg) |
| `/deny` | Recht **verbieten** |
| `/remove` | Alle Einträge des Benutzers **entfernen** |
| `/reset` | Rechte auf die **Vererbung** zurücksetzen |

```bat
icacls datei.txt /grant noemi:(R)       REM lesen erlauben
icacls datei.txt /deny gast:(W)         REM schreiben verbieten
icacls datei.txt /remove gast           REM Einträge von gast löschen
icacls datei.txt /reset                 REM zurück zu den geerbten Rechten
```

```{tip}
`/grant` fügt nur hinzu. Willst du die Rechte **genau** festlegen, nimm `/grant:r`.
```

### Schreibschutz mit attrib

Für einen einfachen Schreibschutz reicht `attrib`:

```bat
attrib +r datei.txt      REM schreibgeschützt
attrib -r datei.txt      REM Schreibschutz entfernen
```

---

(windows-dr-takeown)=
## takeown

Übernimmt den Besitz einer Datei (**take** **own**ership).

```bat
takeown /f dokument.txt                   REM Besitz übernehmen
icacls dokument.txt /setowner noemi       REM Besitzer bestimmen
icacls dokument.txt /grant noemi:(F)      REM danach Vollzugriff geben
```

```{note}
Den Besitz übernehmen darf normalerweise nur ein Administrator. Starte dafür das Terminal mit **Als Administrator ausführen**. Eigene Dateien liegen im {ref}`Benutzerverzeichnis <windows-verzeichnisse>` unter `C:\Users\noemi`.
```

---

(windows-dr-rekursiv)=
## Rekursiv anwenden

Mit `/T` gilt die Änderung für einen Ordner **und** alles darin.

```bat
icacls projekt /grant noemi:(OI)(CI)(M) /T
takeown /f projekt /r /d j
```

```{warning}
`/T` wirkt auf alle Dateien und Unterordner. Vorher mit `cd` und `dir` prüfen, ob du im richtigen Verzeichnis bist (siehe {doc}`navigation`). Ein falscher Pfad wie `C:\Windows` kann das System beschädigen.
```

---

(windows-dr-sicherheit)=
## Sicherheitshinweis

```bat
icacls datei.txt /grant Everyone:(F)
```

Damit dürfen **alle** Benutzer lesen, schreiben, ausführen und die Rechte ändern.

```{danger}
`Everyone:(F)` nur in Ausnahmefällen verwenden. Jeder Benutzer auf dem System bekommt vollen Zugriff. Besser ist es, die Rechte gezielt zu setzen, z. B. `(RX)` oder `(M)`.
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Rechte gelten pro **Benutzer** oder **Gruppe** (ACL), **Verbote** (Deny) gewinnen immer.
2. `R`, `W`, `RX`, `M`, `F` statt Zahlen.
3. Bei Ordnern heisst `RX`: betreten.
4. `icacls` ändert Rechte, `takeown` übernimmt den Besitz.
5. `(RX)` für Skripte, `(R)` für Dateien, `(F)` nur für Admins.
6. `/T` immer mit Vorsicht, `Everyone:(F)` meiden.
```

---

## Weiterführend (offizielle Dokumentation)

- [icacls (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls): alle Optionen und Rechte-Kürzel
- [takeown (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/takeown): Besitz übernehmen
- [attrib (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/attrib): Dateiattribute und Schreibschutz
- [Access Control Lists (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists): Hintergrund zu ACLs

Zurück zu den Grundlagen: {doc}`basics`. Dateien verwalten: {doc}`dateien`.
