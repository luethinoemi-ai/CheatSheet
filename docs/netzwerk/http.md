(netzwerk-http)=
# HTTP

HTTP (*HyperText Transfer Protocol*) sind die Regeln, nach denen Browser und Server Daten austauschen. Der Client schickt eine **Anfrage** (Request), der Server antwortet mit einer **Antwort** (Response).

```{admonition} Auf einen Blick
:class: tip

- Anfrage und Antwort → [](#http-ablauf)
- Aufbau einer URL → [](#http-url)
- Methoden: `GET`, `POST`, `PUT`, `DELETE` → [](#http-methoden)
- Statuscodes: `200`, `404`, `500` → [](#http-status)
- Header und Body → [](#http-aufbau)
- Testen mit `curl` und DevTools → [](#http-testen)
```

---

(http-ablauf)=
## Anfrage und Antwort

HTTP funktioniert wie eine Bestellung im Restaurant: Du bestellst (Request), du bekommst dein Essen oder eine Absage (Response). Danach ist die Sache für den Server erledigt, er merkt sich nichts.

```{mermaid}
sequenceDiagram
    participant C as Client (Browser)
    participant S as Server
    C->>S: Request: GET /users/1
    S-->>C: Response: 200 OK + Daten
```

| Begriff | Bedeutung |
| :--- | :--- |
| Client | Wer fragt, z. B. Browser oder App |
| Server | Wer antwortet |
| Request | Die Anfrage |
| Response | Die Antwort |

```{note}
Vorher muss DNS den Namen in eine IP-Adresse übersetzen (siehe {doc}`dns`).
```

---

(http-url)=
## Aufbau einer URL

```text
https://api.beispiel.ch:443/users?sort=name#top
```

| Teil | Beispiel | Bedeutung |
| :--- | :--- | :--- |
| Schema | `https` | Protokoll |
| Host | `api.beispiel.ch` | Server (wird per DNS aufgelöst) |
| Port | `443` | Eingang am Server (`80` bei HTTP, `443` bei HTTPS) |
| Pfad | `/users` | Welche Ressource |
| Query | `?sort=name` | Zusatzangaben, mehrere mit `&` |
| Fragment | `#top` | Stelle auf der Seite (bleibt im Browser) |

```{tip}
HTTPS ist HTTP mit Verschlüsselung. Niemand kann mitlesen. Benutze immer HTTPS, wenn möglich.
```

---

(http-methoden)=
## Methoden

Die Methode sagt dem Server, **was** er tun soll.

| Methode | Zweck | Hat Body? | Beispiel |
| :--- | :--- | :---: | :--- |
| `GET` | Daten lesen | nein | Seite oder Liste laden |
| `POST` | Neue Daten senden | ja | Neuen Benutzer anlegen |
| `PUT` | Daten komplett ersetzen | ja | Benutzer vollständig ändern |
| `PATCH` | Daten teilweise ändern | ja | Nur die E-Mail ändern |
| `DELETE` | Daten löschen | nein | Benutzer löschen |

```{note}
Ein Link im Browser löst immer `GET` aus. Formulare nutzen meist `POST`.
```

---

(http-status)=
## Statuscodes

Der Server sagt mit einer dreistelligen Zahl, wie es gelaufen ist. Die **erste Ziffer** zeigt die Gruppe.

| Gruppe | Bedeutung | Merkhilfe |
| :---: | :--- | :--- |
| {bdg-success}`2xx` | Erfolg | alles gut |
| {bdg-info}`3xx` | Weiterleitung | geh woanders hin |
| {bdg-warning}`4xx` | Fehler beim Client | **du** hast etwas falsch gemacht |
| {bdg-danger}`5xx` | Fehler beim Server | **der Server** hat ein Problem |

| Code | Name | Bedeutung |
| :---: | :--- | :--- |
| `200` | OK | Hat geklappt |
| `201` | Created | Neu erstellt (nach `POST`) |
| `204` | No Content | Hat geklappt, keine Daten zurück (nach `DELETE`) |
| `301` | Moved Permanently | Adresse hat dauerhaft gewechselt |
| `304` | Not Modified | Nichts Neues, Cache nutzen |
| `400` | Bad Request | Anfrage ist falsch aufgebaut |
| `401` | Unauthorized | Nicht angemeldet |
| `403` | Forbidden | Angemeldet, aber nicht erlaubt |
| `404` | Not Found | Gibt es nicht |
| `500` | Internal Server Error | Fehler im Server |
| `503` | Service Unavailable | Server gerade nicht verfügbar |

---

(http-aufbau)=
## Aufbau von Request und Response

Beide bestehen aus **Startzeile**, **Headern** und optional einem **Body**.

Request:

```text
GET /users/1 HTTP/1.1
Host: api.beispiel.ch
Accept: application/json
```

Response:

```text
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 1, "name": "Noemi"}
```

| Teil | Bedeutung |
| :--- | :--- |
| Startzeile | Request: Methode und Pfad. Response: Statuscode |
| Header | Zusatzinfos als `Name: Wert` |
| Leerzeile | Trennt Header und Body |
| Body | Die eigentlichen Daten (z. B. {doc}`JSON <json>`) |

### Wichtige Header

| Header | Bedeutung |
| :--- | :--- |
| `Host` | An welche Domain geht die Anfrage |
| `Content-Type` | Format des Body, z. B. `application/json` |
| `Accept` | Welches Format der Client haben möchte |
| `Authorization` | Zugangsdaten oder Token |
| `User-Agent` | Wer fragt (Browser, curl, ...) |

---

(http-testen)=
## HTTP testen

### Mit curl

```bash
curl https://api.github.com           # Antwort anzeigen
curl -i https://api.github.com        # Header und Body
curl -I https://api.github.com        # nur Header und Statuscode
```

Daten senden (`POST`):

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "Hallo", "userId": 1}'
```

```{warning}
In Windows nutzt du `curl.exe` (in PowerShell ist `curl` ein Alias). In CMD müssen die Anführungszeichen im `-d` escaped werden: `-d "{\"title\": \"Hallo\"}"`. Mehr dazu: {doc}`../betriebssysteme/windows/netzwerk`.
```

### Mit den Browser-DevTools

1. `F12` drücken und den Reiter **Network** öffnen.
2. Seite neu laden.
3. Auf eine Zeile klicken: Du siehst Methode, Statuscode, Header und Antwort.

Mehr dazu: {doc}`../tools/devtools`.

---

(http-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `404 Not Found` | Falsche URL oder Pfad | URL und Tippfehler prüfen |
| `401 Unauthorized` | Kein oder falscher Login | `Authorization`-Header prüfen |
| `403 Forbidden` | Keine Berechtigung | Rechte prüfen |
| `405 Method Not Allowed` | Falsche Methode (z. B. `GET` statt `POST`) | Methode anpassen |
| `500 Internal Server Error` | Fehler im Server-Code | Server-Log prüfen |
| `Connection refused` | Server läuft nicht oder falscher Port | Port und Server prüfen |
| `CORS error` (Browser) | Server erlaubt die Anfrage von dieser Seite nicht | `Access-Control-Allow-Origin` im Server setzen |

---

## Beispiel: Ein kleiner Ablauf

```bash
nslookup api.github.com              # 1. DNS: Welche IP?
curl -I https://api.github.com       # 2. Request senden, Statuscode ansehen
curl https://api.github.com          # 3. Antwort (JSON) lesen
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. HTTP = **Request** vom Client, **Response** vom Server.
2. `GET` liest, `POST` erstellt, `PUT` ersetzt, `PATCH` ändert, `DELETE` löscht.
3. Statuscodes: `2xx` gut, `3xx` Weiterleitung, `4xx` Client-Fehler, `5xx` Server-Fehler.
4. `404` = nicht gefunden, `401` = nicht angemeldet, `403` = nicht erlaubt.
5. HTTP merkt sich nichts zwischen zwei Anfragen (stateless).
6. HTTPS = HTTP verschlüsselt, Port `443`.
```

---

## Weiterführend (offizielle Dokumentation)

- [HTTP (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP): Übersicht und Anleitungen
- [HTTP-Methoden (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods): alle Methoden
- [HTTP-Statuscodes (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status): alle Codes
- [curl Dokumentation](https://curl.se/docs/manpage.html): alle Optionen

Zurück zu: {doc}`dns`. Weiter mit: {doc}`json`. Übersicht: {doc}`index`
