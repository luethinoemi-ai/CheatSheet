(windows-netzwerk)=
# Netzwerk

Wichtige Befehle zur Analyse, Überprüfung und Verwaltung von Netzwerkverbindungen unter Windows.

```{admonition} Kurzcheck: Was willst du tun?
:class: tip

- Bin ich im Netz? `ipconfig` / `hostname` → [](#windows-net-eigen)
- Ist der Server online? `ping` / `nslookup` / `tracert` → [](#windows-net-testen)
- Welche Ports sind offen? `netstat` / `Get-NetTCPConnection` → [](#windows-net-ports)
- Verbinden & Daten laden? `ssh` / `curl` / `Invoke-WebRequest` → [](#windows-net-transfer)
```

(windows-net-uebersicht)=
## Übersicht

| Befehl | Bedeutung |
| :--- | :--- |
| `ipconfig` | Eigene Netzwerkkarten und IP-Adressen anzeigen |
| `hostname` | Gerätenamen des Systems anzeigen |
| `ping 8.8.8.8` | Erreichbarkeit eines Ziels testen |
| `nslookup domain` | Domain in eine IP-Adresse auflösen (DNS) |
| `tracert ziel` | Weg der Datenpakete bis zum Ziel verfolgen |
| `netstat -ano` | Offene Ports und aktive Verbindungen anzeigen |
| `ssh user@host` | Verschlüsselt auf einen anderen Server verbinden |
| `curl url` | Webseiten oder APIs im Terminal abrufen |
| `Invoke-WebRequest url -OutFile datei` | Dateien aus dem Internet herunterladen (PowerShell) |

Als Ablauf bei der Fehlersuche – von deinem System aus nach aussen:

```{mermaid}
flowchart LR
    A["1. Eigene IP<br>ipconfig / hostname"] --> B["2. Erreichbarkeit<br>ping"]
    B --> C{"DNS klappt?"}
    C -->|Nein| D["3. Namen prüfen<br>nslookup"]
    C -->|Ja| E["4. Route & Ports<br>tracert / netstat"]
    E --> F["5. Verbinden & Laden<br>ssh / curl / iwr"]

    style A fill:#dcfce7,stroke:#16a34a,color:#000
    style B fill:#dbeafe,stroke:#2563eb,color:#000
    style C fill:#fef9c3,stroke:#ca8a04,color:#000
    style D fill:#fee2e2,stroke:#dc2626,color:#000
    style E fill:#dbeafe,stroke:#2563eb,color:#000
    style F fill:#f3f4f6,stroke:#6b7280,color:#000
```

(windows-net-eigen)=
## Eigene Netzwerkkonfiguration

(windows-net-ipconfig)=
### `ipconfig`

Zeigt Netzwerkinformationen, Adapter und IP-Adressen an. Das Windows-Gegenstück zu `ip a` unter Linux.

```bat
ipconfig
```

**Alle Details (MAC-Adresse, DNS, DHCP):**

```bat
ipconfig /all
```

| Befehl | Zeigt |
| :--- | :--- |
| `ipconfig` | Alle Netzwerkadapter und IP-Adressen |
| `ipconfig /all` | Zusätzlich MAC-Adresse, DNS-Server, DHCP |
| `ipconfig /flushdns` | DNS-Zwischenspeicher leeren |
| `route print` | Routing-Tabelle anzeigen |

```{admonition} Tipp
:class: tip

Das **Standardgateway** (dein Router) steht unter dem aktiven Adapter bei `Standardgateway`. In PowerShell zeigt `Get-NetIPAddress` die Adressen übersichtlicher.
```

(windows-net-hostname)=
### `hostname`

Zeigt den Hostnamen (Gerätenamen) des aktuellen Systems an.

```bat
hostname
```

```text
NOEMI-PC
```

```{admonition} Tipp
:class: tip

Windows hat kein `hostname -I`. Die IPv4-Adresse allein bekommst du in PowerShell mit `(Get-NetIPAddress -AddressFamily IPv4).IPAddress`.
```

(windows-net-testen)=
## Verbindung & DNS testen

(windows-net-ping)=
### `ping`

Prüft über Testpakete (ICMP), ob ein Host oder Server erreichbar ist.

```bat
ping 8.8.8.8
```

**Endlos pingen (Gegenstück zum Linux-Standard):**

```bat
ping -t google.ch
```

```{admonition} Achtung: Unterschied zu Linux
:class: warning

Unter Windows sendet `ping` **standardmässig 4 Pakete** und stoppt von selbst. Mit `-t` läuft es endlos, dann beendest du mit `Strg + C` (mehr dazu unter {doc}`prozesse`). Die Anzahl setzt du mit `-n`, z. B. `ping -n 10 google.ch`.
```

(windows-net-nslookup)=
### `nslookup`

Fragt DNS-Informationen zu einem Hostnamen ab und zeigt die zugehörige IP-Adresse. Funktioniert wie unter Linux.

```bat
nslookup github.com
```

Funktioniert [](#windows-net-ping) auf eine IP (`8.8.8.8`), aber nicht auf eine Domain (`google.ch`), liegt ein DNS-Problem vor.

(windows-net-tracert)=
### `tracert`

Zeigt den genauen Weg (alle Zwischenstationen / Hops) der Netzwerkpakete bis zum Zielsystem.

```bat
tracert 8.8.8.8
```

```{admonition} Hinweis
:class: note

`tracert` ist unter Windows immer vorinstalliert. Der Linux-Name `traceroute` funktioniert hier nicht. In PowerShell gibt es zusätzlich `Test-NetConnection ziel -TraceRoute`.
```

(windows-net-ports)=
## Ports & aktive Verbindungen

(windows-net-netstat)=
### `netstat`

Zeigt offene Ports und aktive Netzwerkverbindungen an. Unter Windows ist `netstat` weiterhin der Standard und fest eingebaut.

```bat
netstat -ano
```

| Option | Bedeutung |
| :--- | :--- |
| `-a` | Alle Verbindungen und wartende Ports anzeigen |
| `-n` | Numerisch (Portnummern statt Dienstnamen anzeigen) |
| `-o` | Prozess-ID (PID) der zugehörigen Anwendung anzeigen |
| `-b` | Namen des Programms anzeigen (nur als Administrator) |

```{admonition} Tipp
:class: tip

Mit der PID aus `-o` findest du den Prozess im Task-Manager oder mit `tasklist /fi "PID eq 1234"` (siehe {doc}`prozesse`).
```

(windows-net-get-nettcp)=
### `Get-NetTCPConnection`

Die moderne PowerShell-Variante von [](#windows-net-netstat). Die Ausgabe lässt sich filtern und sortieren.

```powershell
Get-NetTCPConnection -State Listen
```

| Befehl | Status | Empfehlung |
| :--- | :--- | :--- |
| `netstat -ano` | {bdg-success}`aktuell` | Schnell und überall verfügbar (CMD) |
| `Get-NetTCPConnection` | {bdg-success}`aktuell` | Flexibel, filterbar (PowerShell) |

(windows-net-transfer)=
## Fernzugriff & Datentransfer

(windows-net-ssh)=
### `ssh`

Stellt eine verschlüsselte Verbindung zu einem entfernten System her. Der OpenSSH-Client ist ab Windows 10 eingebaut.

```bat
ssh noemi@192.168.1.100
```

**Abweichenden Port angeben (Standard ist Port 22):**

```bat
ssh -p 2222 noemi@192.168.1.100
```

(windows-net-curl)=
### `curl`

Ruft Daten von Webseiten oder APIs ab und gibt die Antwort direkt im Terminal aus. `curl.exe` ist ab Windows 10 eingebaut.

```bat
curl https://api.github.com
```

**Nur HTTP-Header und Statuscode prüfen:**

```bat
curl -I https://google.ch
```

```{admonition} Achtung: PowerShell
:class: warning

In PowerShell ist `curl` ein Alias für `Invoke-WebRequest` und verhält sich anders. Schreibe dort `curl.exe`, damit das echte Programm läuft.
```

(windows-net-iwr)=
### `Invoke-WebRequest`

Windows hat kein `wget`. Dateien lädst du in PowerShell herunter und speicherst sie im aktuellen Verzeichnis (siehe {doc}`navigation`).

```powershell
Invoke-WebRequest https://example.com/setup.zip -OutFile setup.zip
```

**Kurzform (Alias):**

```powershell
iwr https://example.com/setup.zip -OutFile setup.zip
```

**Alternative mit `curl.exe`:**

```bat
curl.exe -O https://example.com/setup.zip
```

- [](#windows-net-curl) eignet sich zum Testen von APIs und Weiterverarbeiten im Terminal.
- [](#windows-net-iwr) ist die PowerShell-Variante für das direkte Herunterladen von Dateien.

(windows-net-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Ping-Anforderung konnte Host nicht finden` | Tippfehler in der Domain oder kein DNS | Domain prüfen und mit [](#windows-net-nslookup) testen |
| `Zeitüberschreitung der Anforderung` | Ziel antwortet nicht oder blockiert Ping | Ziel prüfen, Firewall beachten |
| `Zielhost nicht erreichbar` | Keine Route zum Ziel / kein Gateway | Eigene IP und Gateway mit [](#windows-net-ipconfig) prüfen |
| `Verbindung abgelehnt` | Server erreichbar, aber Dienst/Port läuft nicht | Auf dem Zielserver offene Ports mit [](#windows-net-netstat) prüfen |
| `wird nicht als Name eines Cmdlets ... erkannt` | Befehl existiert nicht (z. B. `wget`, `ifconfig`) | Windows-Variante nutzen (`iwr`, `ipconfig`) |

(windows-net-ablauf)=
## Beispiel: Ein kleiner Ablauf

```bat
ipconfig                      REM Eigene IP-Adresse prüfen
ping -n 3 8.8.8.8             REM Internetverbindung testen
nslookup github.com           REM DNS-Auflösung testen
netstat -ano                  REM Eigene offene Ports checken
ssh noemi@192.168.1.100       REM Auf Zielserver verbinden
```

Laufende Netzwerkdienste und Prozesse verwalten: {doc}`prozesse`.

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. `ipconfig` zeigt deine eigene IP, `ipconfig /all` alle Details.
2. `ping` testet Erreichbarkeit – unter Windows sind es 4 Pakete, mit `-t` endlos (stoppen mit `Strg + C`).
3. Klappt `ping 8.8.8.8`, aber `ping google.ch` nicht, liegt es am DNS (`nslookup`).
4. `netstat -ano` zeigt offene Ports samt PID, `tracert` den Weg zum Ziel.
5. `ssh` verbindet auf fremde Server, `curl.exe` testet APIs, `Invoke-WebRequest` lädt Dateien herunter.
```

---

## Weiterführend (offizielle Dokumentation)

- [ipconfig (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig): Netzwerkkonfiguration anzeigen und erneuern
- [hostname (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/hostname): Computernamen anzeigen
- [ping (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping): ICMP-Echo-Anfragen senden
- [nslookup (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup): DNS-Server abfragen
- [tracert (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert): Paketweg im Netzwerk verfolgen
- [netstat (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netstat): Verbindungen und offene Ports untersuchen
- [Get-NetTCPConnection (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection): TCP-Verbindungen in PowerShell
- [OpenSSH unter Windows (Microsoft)](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview): SSH-Client und -Server
- [Invoke-WebRequest (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest): Dateien und Webseiten abrufen
- [curl (curl.se)](https://curl.se/docs/manpage.html): Datenübertragung über URLs

Zurück zu den Grundlagen: {doc}`basics`
