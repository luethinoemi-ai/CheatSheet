(netzwerk-dns)=
# DNS

DNS (*Domain Name System*) ist das Telefonbuch des Internets. Es übersetzt Namen wie `google.ch` in IP-Adressen, weil Computer nur mit Zahlen arbeiten.

```{admonition} Auf einen Blick
:class: tip

- Was macht DNS? Domain → IP-Adresse → [](#dns-aufgabe)
- Wie läuft eine Anfrage ab? → [](#dns-ablauf)
- Welche Eintragsarten gibt es? `A`, `AAAA`, `CNAME`, `MX` → [](#dns-records)
- Wie teste ich DNS? `nslookup` → [](#dns-testen)
```

---

(dns-aufgabe)=
## Was macht DNS?

Menschen merken sich Namen, Computer brauchen IP-Adressen. DNS verbindet beides.

```{mermaid}
flowchart LR
    A["google.ch<br>(Name)"] --> B["DNS"]
    B --> C["142.250.185.99<br>(IP-Adresse)"]
    C --> D["Browser verbindet<br>zum Server"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
```

| Begriff | Bedeutung |
| :--- | :--- |
| Domain | Der Name, z. B. `google.ch` |
| IP-Adresse | Die Zahlenadresse des Servers, z. B. `142.250.185.99` |
| DNS-Server (Resolver) | Der Server, den du fragst, z. B. dein Router oder `8.8.8.8` |
| Record | Ein Eintrag im DNS (z. B. "Domain → IP") |
| TTL | Wie lange ein Eintrag zwischengespeichert werden darf |

```{note}
Die IP-Adresse im Beispiel kann sich ändern. Grosse Firmen haben viele Server und DNS liefert je nach Standort andere Adressen.
```

### Aufbau einer Domain

Eine Domain wird **von rechts nach links** gelesen:

| Teil | Beispiel | Bedeutung |
| :--- | :--- | :--- |
| Top-Level-Domain (TLD) | `ch` | Endung, z. B. `ch`, `com`, `org` |
| Domain | `beispiel` | Der eigentliche Name |
| Subdomain | `www` | Unterbereich, z. B. `www`, `api`, `mail` |

Zusammen: `www.beispiel.ch`

---

(dns-ablauf)=
## Wie läuft eine Anfrage ab?

Dein Computer fragt zuerst im **Cache** nach. Weiss er die Antwort nicht, wird die Frage von Server zu Server weitergegeben.

```{mermaid}
flowchart TD
    A["Du tippst<br>google.ch"] --> B{"Im Cache?<br>Browser / System"}
    B -->|Ja| H["IP-Adresse bekannt"]
    B -->|Nein| C["Resolver<br>(Router oder 8.8.8.8)"]
    C --> D["Root-Server<br>Wer kennt .ch?"]
    D --> E["TLD-Server .ch<br>Wer kennt google.ch?"]
    E --> F["Autoritativer Server<br>google.ch = IP"]
    F --> H

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
    style E fill:#f3f4f6,stroke:#6b7280,color:#000
    style F fill:#f3f4f6,stroke:#6b7280,color:#000
    style H fill:#dcfce7,stroke:#16a34a,color:#000
```

| Station | Aufgabe |
| :--- | :--- |
| Cache | Merkt sich frühere Antworten, damit es schneller geht |
| Resolver | Fragt für dich die anderen Server ab |
| Root-Server | Weiss, welcher Server für die Endung (`.ch`) zuständig ist |
| TLD-Server | Weiss, welcher Server für die Domain zuständig ist |
| Autoritativer Server | Kennt die echte IP-Adresse der Domain |

```{tip}
Wegen des Caches geht die zweite Anfrage auf dieselbe Domain fast sofort.
```

---

(dns-records)=
## Eintragsarten (Records)

| Record | Bedeutung | Beispiel |
| :---: | :--- | :--- |
| `A` | Domain → IPv4-Adresse | `google.ch → 142.250.185.99` |
| `AAAA` | Domain → IPv6-Adresse | `google.ch → 2a00:1450:...` |
| `CNAME` | Domain ist ein Alias für eine andere Domain | `www.beispiel.ch → beispiel.ch` |
| `MX` | Mailserver der Domain | `beispiel.ch → mail.beispiel.ch` |
| `NS` | Zuständiger DNS-Server der Domain | `beispiel.ch → ns1.anbieter.ch` |
| `TXT` | Freier Text, z. B. für Bestätigungen | `v=spf1 ...` |

```{note}
`A` ist der wichtigste Record für Webseiten. Er enthält die IP-Adresse, die du suchst.
```

---

(dns-testen)=
## DNS testen

`nslookup` funktioniert in Linux und Windows:

```bash
nslookup google.ch
```

```text
Name:    google.ch
Address: 142.250.185.99
```

Mit einem anderen DNS-Server fragen (hier Google `8.8.8.8`):

```bash
nslookup google.ch 8.8.8.8
```

Nur Linux, mit mehr Details:

```bash
dig google.ch
dig google.ch MX
```

| Aufgabe | Linux | Windows |
| :--- | :--- | :--- |
| Domain abfragen | `nslookup google.ch` | `nslookup google.ch` |
| Cache leeren | `sudo resolvectl flush-caches` | `ipconfig /flushdns` |
| Cache anzeigen | | `ipconfig /displaydns` |

Mehr Befehle: {doc}`../betriebssysteme/linux/netzwerk`, {doc}`../betriebssysteme/windows/netzwerk`.

### Die hosts-Datei

Bevor DNS gefragt wird, schaut das System in die **hosts-Datei**. Dort kannst du Namen selbst zuweisen:

| System | Pfad |
| :--- | :--- |
| Linux | `/etc/hosts` |
| Windows | `C:\Windows\System32\drivers\etc\hosts` |

```text
127.0.0.1   meine-seite.local
```

```{warning}
Falsche Einträge in der hosts-Datei können Webseiten blockieren oder umleiten. Ändern nur mit Administrator-Rechten.
```

---

(dns-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `DNS_PROBE_FINISHED_NXDOMAIN` (Browser) | Domain existiert nicht | Tippfehler prüfen |
| `Non-existent domain` / `NXDOMAIN` | Domain existiert nicht | Schreibweise prüfen |
| `Name or service not known` (Linux) | Kein DNS oder falscher Name | Mit `nslookup` testen |
| `Ping-Anforderung konnte Host nicht finden` (Windows) | Kein DNS oder falscher Name | Mit `nslookup` testen |
| `Zeitüberschreitung` / `timed out` | DNS-Server antwortet nicht | Anderen DNS-Server testen (`8.8.8.8`) |
| Seite zeigt noch den alten Server | Alter Eintrag im Cache | Cache leeren oder TTL abwarten |

---

## Beispiel: Ein kleiner Ablauf

```bash
ping -c 2 8.8.8.8            # klappt? Dann ist das Internet da
ping -c 2 google.ch          # klappt nicht? Dann ist es ein DNS-Problem
nslookup google.ch           # DNS prüfen
nslookup google.ch 8.8.8.8   # mit anderem DNS-Server gegenprüfen
```

```{admonition} Faustregel
:class: important

`ping 8.8.8.8` klappt, aber `ping google.ch` nicht: **DNS ist das Problem**.
```

Windows: `ping -n 2` statt `ping -c 2`.

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. DNS übersetzt **Domain → IP-Adresse**.
2. Eine Domain liest man von rechts nach links: `www` . `beispiel` . `ch`.
3. Zuerst wird der Cache gefragt, dann Resolver, Root, TLD und autoritativer Server.
4. `A` = IPv4, `AAAA` = IPv6, `CNAME` = Alias, `MX` = Mail.
5. `nslookup` testet DNS, `ping 8.8.8.8` vs. `ping google.ch` zeigt DNS-Probleme.
6. Die hosts-Datei hat Vorrang vor DNS.
```

---

## Weiterführend (offizielle Dokumentation)

- [DNS (MDN)](https://developer.mozilla.org/en-US/docs/Glossary/DNS): kurze Erklärung
- [Was ist DNS? (Cloudflare)](https://www.cloudflare.com/learning/dns/what-is-dns/): verständlich mit Grafiken
- [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035): offizieller Standard

Weiter mit: {doc}`http`. Zurück zur Übersicht: {doc}`index`
