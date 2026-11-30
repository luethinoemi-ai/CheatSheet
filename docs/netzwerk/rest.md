(netzwerk-rest)=
# REST

REST (*Representational State Transfer*) ist ein Stil, um Schnittstellen (APIs) über {doc}`HTTP <http>` aufzubauen. Alles ist eine **Ressource** mit einer eigenen URL. Mit den HTTP-Methoden liest, erstellt, ändert und löscht man sie. Die Daten sind meist {doc}`JSON <json>`.

```{admonition} Auf einen Blick
:class: tip

- Was ist eine Ressource? → [](#rest-ressourcen)
- Methoden und CRUD → [](#rest-crud)
- Regeln für gute URLs → [](#rest-regeln)
- Ausprobieren mit `curl` → [](#rest-testen)
```

---

(rest-ressourcen)=
## Ressourcen und URLs

Eine **Ressource** ist ein "Ding", z. B. Benutzer oder Bestellungen. Sie bekommt eine URL.

| URL | Bedeutung |
| :--- | :--- |
| `/users` | Alle Benutzer (Liste) |
| `/users/1` | Der Benutzer mit der ID 1 |
| `/users/1/posts` | Alle Beiträge von Benutzer 1 |
| `/users?sort=name&limit=10` | Liste mit Filter (Query-Parameter) |

```{mermaid}
flowchart LR
    C["Client<br>(App / Browser)"] -->|"GET /users/1"| A["API"]
    A --> D[("Datenbank")]
    D --> A
    A -->|"200 + JSON"| C

    style C fill:#dbeafe,stroke:#2563eb,color:#000
    style A fill:#fef9c3,stroke:#ca8a04,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

---

(rest-crud)=
## Methoden und CRUD

**CRUD** steht für die vier Grundaktionen mit Daten: *Create, Read, Update, Delete*. Jede hat eine HTTP-Methode.

| Aktion | Methode | URL | Statuscode bei Erfolg |
| :--- | :---: | :--- | :---: |
| Liste lesen | `GET` | `/users` | `200` |
| Einen lesen | `GET` | `/users/1` | `200` |
| Neu erstellen | `POST` | `/users` | `201` |
| Komplett ersetzen | `PUT` | `/users/1` | `200` |
| Teilweise ändern | `PATCH` | `/users/1` | `200` |
| Löschen | `DELETE` | `/users/1` | `204` |

Beispiel `POST /users` mit Body:

```json
{ "name": "Noemi", "email": "noemi@beispiel.ch" }
```

Antwort `201 Created`:

```json
{ "id": 7, "name": "Noemi", "email": "noemi@beispiel.ch" }
```

```{note}
Der Server vergibt die `id` selbst und schickt sie in der Antwort zurück.
```

---

(rest-regeln)=
## Regeln für eine gute API

| Regel | Gut | Schlecht |
| :--- | :--- | :--- |
| Nomen in der URL, keine Verben | `/users` | `/getUsers` |
| Mehrzahl verwenden | `/users/1` | `/user/1` |
| Methode sagt die Aktion | `DELETE /users/1` | `/users/1/delete` |
| Passende Statuscodes | `404` bei "nicht gefunden" | immer `200` mit Fehlertext |
| Kleinschreibung | `/blog-posts` | `/BlogPosts` |

### Stateless

Der Server merkt sich **nichts** zwischen zwei Anfragen. Jede Anfrage muss alles enthalten, was der Server braucht (z. B. den Login-Token im `Authorization`-Header).

```{tip}
Dank "stateless" können viele Server parallel arbeiten, und jede Anfrage ist einzeln testbar.
```

---

(rest-testen)=
## REST ausprobieren

Die Seite [jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com) ist eine kostenlose Test-API. Daten werden nicht wirklich gespeichert.

Einen Benutzer lesen:

```bash
curl https://jsonplaceholder.typicode.com/users/1
```

```text
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  ...
}
```

Neuen Beitrag erstellen:

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "Hallo", "body": "Mein erster Beitrag", "userId": 1}'
```

Beitrag löschen:

```bash
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

```{warning}
In Windows nutzt du `curl.exe`. In CMD müssen die Anführungszeichen im `-d` escaped werden. Mehr dazu: {doc}`http` und {doc}`../betriebssysteme/windows/netzwerk`.
```

In JavaScript:

```javascript
const antwort = await fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Hallo", userId: 1 }),
});
const daten = await antwort.json();
console.log(daten.id);
```

---

(rest-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `404 Not Found` | Ressource oder URL gibt es nicht | URL und ID prüfen |
| `405 Method Not Allowed` | Methode für diese URL nicht erlaubt | Methode prüfen (z. B. `POST` statt `GET`) |
| `400 Bad Request` | Body ist falsch aufgebaut | JSON prüfen (siehe {doc}`json`) |
| `401 Unauthorized` | Kein Login oder Token | `Authorization`-Header ergänzen |
| `415 Unsupported Media Type` | `Content-Type`-Header fehlt | `Content-Type: application/json` setzen |
| `422 Unprocessable Entity` | JSON ist gültig, aber Inhalt falsch (z. B. Pflichtfeld fehlt) | Felder prüfen |

---

## Beispiel: Ein kleiner Ablauf

```bash
curl https://jsonplaceholder.typicode.com/posts/1      # lesen (GET)
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title": "Test", "userId": 1}'                   # erstellen (POST)
curl -X DELETE https://jsonplaceholder.typicode.com/posts/1   # löschen (DELETE)
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. REST = Schnittstelle über **HTTP**, Daten meist als **JSON**.
2. Jede **Ressource** hat eine URL (`/users/1`), mit **Nomen** in der Mehrzahl.
3. Die Methode sagt die Aktion: `GET` lesen, `POST` erstellen, `PUT`/`PATCH` ändern, `DELETE` löschen.
4. Erfolgscodes: `200` OK, `201` erstellt, `204` ohne Inhalt.
5. REST ist **stateless**: Jede Anfrage enthält alles, was der Server braucht.
```

---

## Weiterführend (offizielle Dokumentation)

- [REST (MDN)](https://developer.mozilla.org/en-US/docs/Glossary/REST): kurze Erklärung
- [HTTP-Methoden (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods): alle Methoden
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/): Test-API zum Üben
- [Fetch API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch): Daten laden und senden

Zurück zu: {doc}`json`. Weiter mit: {doc}`websockets`. Übersicht: {doc}`index`
