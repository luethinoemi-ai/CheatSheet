(os-vergleich)=
# Vergleich Linux und Windows

Dieselbe Aufgabe, zwei Systeme. Die Tabellen zeigen die passenden Befehle nebeneinander. Details stehen auf den jeweiligen Seiten.

```{admonition} Auf einen Blick
:class: tip

- Navigation und Dateien → [](#vergleich-dateien)
- Rechte → [](#vergleich-rechte)
- Prozesse und System → [](#vergleich-system)
- Netzwerk → [](#vergleich-netzwerk)
- Suche → [](#vergleich-suche)
```

---

(vergleich-grundlagen)=
## Grundlagen

| | Linux | Windows |
| :--- | :--- | :--- |
| Kernel | Linux | Windows NT |
| Lizenz | Open Source | proprietär |
| Shell | Bash | CMD, PowerShell |
| Pfadtrenner | `/` | `\` |
| Dateisystem | ein Baum ab `/` | Laufwerke (`C:\`) |
| Home-Verzeichnis | `~` | `%USERPROFILE%` |
| Gross-/Kleinschreibung | zählt | zählt nicht |
| Administrator | `sudo` | Als Administrator ausführen |

Mehr dazu: {doc}`linux/basics`, {doc}`windows/basics`.

---

(vergleich-dateien)=
## Navigation, Dateien und Ordner

| Aufgabe | Linux | Windows (CMD) |
| :--- | :--- | :--- |
| Aktuellen Ordner anzeigen | `pwd` | `cd` |
| Inhalt anzeigen | `ls` | `dir` |
| Versteckte Dateien anzeigen | `ls -a` | `dir /a` |
| Ordner wechseln | `cd Ordner` | `cd Ordner` |
| Eine Ebene hoch | `cd ..` | `cd ..` |
| Ins Home-Verzeichnis | `cd ~` | `cd %USERPROFILE%` |
| Leere Datei erstellen | `touch datei` | `type nul > datei` |
| Datei anzeigen | `cat datei` | `type datei` |
| Seitenweise anzeigen | `less datei` | `more datei` |
| Datei kopieren | `cp` | `copy` |
| Datei verschieben | `mv` | `move` |
| Datei umbenennen | `mv` | `ren` |
| Datei löschen | `rm` | `del` |
| Ordner erstellen | `mkdir -p A/B` | `mkdir A\B` |
| Ordner kopieren | `cp -r` | `xcopy /e /i` |
| Leeren Ordner löschen | `rmdir` | `rmdir` |
| Ordner samt Inhalt löschen | `rm -r` | `rmdir /s` |

Mehr dazu: {doc}`linux/navigation`, {doc}`windows/navigation`, {doc}`linux/dateien`, {doc}`windows/dateien`, {doc}`linux/ordner`, {doc}`windows/ordner`.

---

(vergleich-rechte)=
## Rechte

| Aufgabe | Linux | Windows |
| :--- | :--- | :--- |
| Rechte anzeigen | `ls -l` | `icacls datei` |
| Rechte ändern | `chmod 755 datei` | `icacls datei /grant user:(RX)` |
| Besitzer ändern | `chown user datei` | `takeown /f datei` |
| Rekursiv anwenden | `-R` | `/T` |
| Rechtemodell | Besitzer, Gruppe, Andere | ACL pro Benutzer oder Gruppe |

Mehr dazu: {doc}`linux/dateirechte`, {doc}`windows/dateirechte`.

---

(vergleich-system)=
## Prozesse und System

| Aufgabe | Linux | Windows |
| :--- | :--- | :--- |
| Prozesse anzeigen | `ps -ef` | `tasklist` |
| Prozesse live überwachen | `top` | `taskmgr` |
| Prozess sauber beenden | `kill PID` | `taskkill /PID` |
| Prozess erzwingen | `kill -9 PID` | `taskkill /F /PID` |
| Systeminfos | `uname -a` | `systeminfo` |
| Speicher der Laufwerke | `df -h` | `Get-PSDrive` |
| Grösse eines Ordners | `du -sh` | `dir /s` |
| Hilfe zu einem Befehl | `man befehl` | `befehl /?` |
| Terminal leeren | `clear` | `cls` |
| Dateien vergleichen | `diff` | `fc` |
| Archiv erstellen | `tar -czf` | `tar -czf` |

Mehr dazu: {doc}`linux/prozesse`, {doc}`windows/prozesse`, {doc}`linux/informationen`, {doc}`windows/informationen`.

---

(vergleich-netzwerk)=
## Netzwerk

| Aufgabe | Linux | Windows |
| :--- | :--- | :--- |
| Eigene IP anzeigen | `ip a` | `ipconfig` |
| Hostname | `hostname` | `hostname` |
| Erreichbarkeit testen | `ping` (endlos) | `ping` (4 Pakete) |
| DNS abfragen | `nslookup` | `nslookup` |
| Weg zum Ziel | `traceroute` | `tracert` |
| Offene Ports | `ss -tuln` | `netstat -ano` |
| Verschlüsselt verbinden | `ssh` | `ssh` |
| Webseite abrufen | `curl` | `curl.exe` |
| Datei herunterladen | `wget` | `Invoke-WebRequest` |

Mehr dazu: {doc}`linux/netzwerk`, {doc}`windows/netzwerk`.

---

(vergleich-suche)=
## Suche

| Aufgabe | Linux | Windows |
| :--- | :--- | :--- |
| Datei nach Namen finden | `find . -name "*.txt"` | `dir /s /b *.txt` |
| Text in Dateien suchen | `grep -R "text" .` | `findstr /s "text" *.*` |
| Gross-/Kleinschreibung ignorieren | `grep -i` | `findstr /i` |
| Ort eines Programms | `which` | `where` |
| Programm, Quellen und Manpages | `whereis` | `Get-Command` |
| Schnelle Suche per Index | `locate` | nicht vorhanden |

Mehr dazu: {doc}`linux/suche`, {doc}`windows/suche`.

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Linux nutzt `/` und unterscheidet Gross-/Kleinschreibung, Windows nutzt `\` und Laufwerke.
2. Viele Befehle heissen anders, aber die Aufgabe ist gleich: `ls` / `dir`, `cp` / `copy`, `rm` / `del`.
3. Rechte: Linux mit `chmod` (Zahlen), Windows mit `icacls` (ACL).
4. `ping` läuft unter Linux endlos, unter Windows stoppt es nach 4 Paketen.
5. In PowerShell sind manche Namen Aliase (`curl`, `where`), dort `curl.exe` und `where.exe` schreiben.
```

---

## Weiterführend

- [Linux](linux/index.md)
- [Windows](windows/index.md)

Zurück zur Übersicht: {doc}`index`
