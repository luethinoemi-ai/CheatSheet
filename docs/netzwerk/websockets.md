(netzwerk-websockets)=
# WebSockets

Ein WebSocket ist eine **dauerhafte Verbindung** zwischen Browser und Server. Beide Seiten können jederzeit Nachrichten senden, ohne dass der Client jedes Mal neu anfragen muss. Ideal für Chat, Live-Kurse oder Spiele.

```{admonition} Auf einen Blick
:class: tip

- Unterschied zu HTTP → [](#ws-unterschied)
- Wie baut sich die Verbindung auf? → [](#ws-handshake)
- In JavaScript nutzen: `new WebSocket` → [](#ws-js)
- Testen mit den DevTools → [](#ws-testen)
```

---

(ws-unterschied)=
## Unterschied zu HTTP

Bei {doc}`HTTP <http>` fragt immer der Client, der Server antwortet nur. Bei WebSockets bleibt die Leitung offen, und beide können jederzeit senden.

```{mermaid}
sequenceDiagram
    participant C as Client (Browser)
    participant S as Server
    C->>S: Verbindung aufbauen (Handshake)
    S-->>C: Verbindung steht
    C->>S: Nachricht: Hallo
    S-->>C: Nachricht: Willkommen
    S-->>C: Nachricht: Neue Chat-Nachricht
    C->>S: Nachricht: Tschüss
    C-xS: Verbindung schliessen
```

| Eigenschaft | HTTP | WebSocket |
| :--- | :--- | :--- |
| Verbindung | Für jede Anfrage neu | Bleibt offen |
| Wer sendet? | Nur der Client fragt | Beide Seiten jederzeit |
| Geeignet für | Seiten, APIs, Daten laden | Chat, Live-Daten, Spiele |
| Aufwand pro Nachricht | Höher (viele Header) | Gering |
| Protokoll in der URL | `http://` / `https://` | `ws://` / `wss://` |

```{note}
`wss://` ist die verschlüsselte Variante, wie `https://` bei HTTP. Benutze `wss://`, wenn deine Seite über HTTPS läuft, sonst blockiert der Browser die Verbindung.
```

### Und ohne WebSockets?

Ohne WebSockets müsste der Client ständig nachfragen (*Polling*):

| Variante | Ablauf | Nachteil |
| :--- | :--- | :--- |
| Polling | Alle paar Sekunden `GET` senden | Viele unnötige Anfragen, Verzögerung |
| WebSocket | Server meldet sich selbst, wenn es etwas Neues gibt | Etwas mehr Aufwand beim Server |

---

(ws-handshake)=
## Verbindungsaufbau (Handshake)

Eine WebSocket-Verbindung startet als normale HTTP-Anfrage. Der Client bittet den Server, auf WebSocket **umzuschalten** (*Upgrade*).

Request:

```text
GET /chat HTTP/1.1
Host: localhost:8080
Upgrade: websocket
Connection: Upgrade
```

Response:

```text
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

| Teil | Bedeutung |
| :--- | :--- |
| `Upgrade: websocket` | Client möchte auf WebSocket wechseln |
| `101 Switching Protocols` | Server stimmt zu, ab jetzt gilt WebSocket |

Danach läuft alles über dieselbe Verbindung, ohne weitere HTTP-Anfragen.

---

(ws-js)=
## WebSocket in JavaScript

Der Browser hat WebSockets eingebaut:

```javascript
const socket = new WebSocket("ws://localhost:8080");

socket.onopen = () => {
  console.log("Verbunden");
  socket.send("Hallo Server");
};

socket.onmessage = (event) => {
  console.log("Nachricht:", event.data);
};

socket.onerror = (error) => {
  console.error("Fehler:", error);
};

socket.onclose = () => {
  console.log("Verbindung geschlossen");
};
```

| Ereignis / Methode | Bedeutung |
| :--- | :--- |
| `onopen` | Verbindung steht, jetzt darf gesendet werden |
| `onmessage` | Eine Nachricht ist angekommen (`event.data`) |
| `onerror` | Ein Fehler ist aufgetreten |
| `onclose` | Verbindung wurde beendet |
| `socket.send(text)` | Nachricht senden |
| `socket.close()` | Verbindung beenden |

### Zustand der Verbindung

| `socket.readyState` | Name | Bedeutung |
| :---: | :--- | :--- |
| `0` | CONNECTING | Verbindung wird aufgebaut |
| `1` | OPEN | Verbunden, senden möglich |
| `2` | CLOSING | Wird geschlossen |
| `3` | CLOSED | Geschlossen |

### Daten als JSON senden

Meistens werden Objekte als {doc}`JSON <json>`-Text verschickt:

```javascript
socket.send(JSON.stringify({ typ: "chat", text: "Hallo" }));

socket.onmessage = (event) => {
  const daten = JSON.parse(event.data);
  console.log(daten.text);
};
```

```{warning}
Sende erst, wenn die Verbindung offen ist (`onopen`). Sonst gibt es einen Fehler, weil `readyState` noch `0` ist.
```

---

(ws-testen)=
## WebSockets testen

1. `F12` drücken und den Reiter **Network** öffnen.
2. Oben auf den Filter **WS** klicken.
3. Seite neu laden und auf die Verbindung klicken.
4. Im Reiter **Messages** siehst du alle gesendeten (grün) und empfangenen (rot) Nachrichten.

Mehr dazu: {doc}`../tools/devtools`.

---

(ws-fehler)=
## Häufige Fehler

| Meldung / Problem | Ursache | Lösung |
| :--- | :--- | :--- |
| `WebSocket connection failed` | Server läuft nicht oder falsche Adresse / Port | Server starten, URL und Port prüfen |
| `Mixed Content` | Seite mit HTTPS, aber Verbindung mit `ws://` | `wss://` verwenden |
| Close-Code `1006` | Verbindung ist ohne Meldung abgebrochen (Netzwerk oder Server) | Server-Log prüfen, Verbindung neu aufbauen |
| `InvalidStateError` | `send` vor `onopen` aufgerufen | Erst nach `onopen` senden |
| Verbindung bricht nach einiger Zeit ab | Inaktivität, Router oder Proxy trennt | Regelmässig eine Nachricht schicken (Ping) und neu verbinden |

---

## Beispiel: Ein kleiner Ablauf

```javascript
const socket = new WebSocket("ws://localhost:8080");

socket.onopen = () => {
  socket.send(JSON.stringify({ typ: "login", name: "Noemi" }));   // 1. senden
};

socket.onmessage = (event) => {
  const daten = JSON.parse(event.data);                           // 2. empfangen
  console.log(daten);
};

socket.onclose = () => console.log("Getrennt");                   // 3. aufräumen
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. WebSocket = **dauerhafte** Verbindung, beide Seiten können jederzeit senden.
2. HTTP: Client fragt, Server antwortet. WebSocket: beide sprechen frei.
3. Start mit einem HTTP-**Handshake** (`Upgrade: websocket`, Antwort `101`).
4. `ws://` unverschlüsselt, `wss://` verschlüsselt (bei HTTPS-Seiten Pflicht).
5. In JavaScript: `onopen`, `onmessage`, `onerror`, `onclose` und `send`.
6. Nachrichten meist als JSON, mit `JSON.stringify` und `JSON.parse`.
```

---

## Weiterführend (offizielle Dokumentation)

- [WebSocket API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API): Übersicht und Anleitungen
- [WebSocket (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket): alle Eigenschaften und Methoden
- [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455): offizieller Standard
- [websockets.spec.whatwg.org](https://websockets.spec.whatwg.org/): Spezifikation der Browser-API

Zurück zu: {doc}`rest`. Übersicht: {doc}`index`
