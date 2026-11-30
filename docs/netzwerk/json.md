(netzwerk-json)=
# JSON

JSON (*JavaScript Object Notation*) ist ein einfaches Textformat, um Daten zu speichern und zwischen Programmen auszutauschen. Fast jede Schnittstelle (API) nutzt JSON.

```{admonition} Auf einen Blick
:class: tip

- Wie sieht JSON aus? → [](#json-aufbau)
- Welche Datentypen gibt es? → [](#json-typen)
- Welche Regeln muss ich beachten? → [](#json-regeln)
- JSON in JavaScript nutzen: `parse` / `stringify` → [](#json-js)
```

---

(json-aufbau)=
## Aufbau

JSON besteht aus **Schlüssel-Wert-Paaren** in geschweiften Klammern.

```json
{
  "name": "Noemi",
  "alter": 18,
  "azubi": true,
  "hobbys": ["Motorrad", "Programmieren"],
  "adresse": {
    "ort": "Bern",
    "land": "Schweiz"
  },
  "handy": null
}
```

```{mermaid}
flowchart TD
    A["Objekt { }"] --> B["name: Text"]
    A --> C["alter: Zahl"]
    A --> D["azubi: true / false"]
    A --> E["hobbys: Liste [ ]"]
    A --> F["adresse: Objekt { }"]
    F --> G["ort: Text"]
    F --> H["land: Text"]

    style A fill:#fef9c3,stroke:#ca8a04,color:#000
    style E fill:#dbeafe,stroke:#2563eb,color:#000
    style F fill:#fef9c3,stroke:#ca8a04,color:#000
    style B fill:#f3f4f6,stroke:#6b7280,color:#000
    style C fill:#f3f4f6,stroke:#6b7280,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
    style G fill:#f3f4f6,stroke:#6b7280,color:#000
    style H fill:#f3f4f6,stroke:#6b7280,color:#000
```

| Zeichen | Bedeutung |
| :---: | :--- |
| `{ }` | Objekt (Sammlung von Schlüssel-Wert-Paaren) |
| `[ ]` | Liste (Array) |
| `:` | Trennt Schlüssel und Wert |
| `,` | Trennt Einträge |
| `"..."` | Text und Schlüssel stehen immer in Anführungszeichen |

---

(json-typen)=
## Datentypen

| Typ | Beispiel | Bedeutung |
| :--- | :--- | :--- |
| String | `"Noemi"` | Text |
| Number | `18`, `3.14` | Zahl (ohne Anführungszeichen) |
| Boolean | `true`, `false` | Ja oder Nein |
| Null | `null` | Kein Wert |
| Array | `[1, 2, 3]` | Liste von Werten |
| Object | `{"a": 1}` | Verschachtelte Sammlung |

```{note}
`"18"` (mit Anführungszeichen) ist ein **Text**, `18` ist eine **Zahl**.
```

### Liste von Objekten

Sehr häufig bei APIs:

```json
[
  { "id": 1, "name": "Noemi" },
  { "id": 2, "name": "Lukas" }
]
```

---

(json-regeln)=
## Regeln

```{admonition} Diese Regeln musst du einhalten
:class: warning

- Schlüssel und Texte nur mit **doppelten** Anführungszeichen `"`.
- **Kein Komma** nach dem letzten Eintrag.
- **Keine Kommentare** erlaubt.
- Werte sind nur String, Number, Boolean, Null, Array oder Object.
```

| Falsch | Richtig |
| :--- | :--- |
| `{'name': 'Noemi'}` | `{"name": "Noemi"}` |
| `{name: "Noemi"}` | `{"name": "Noemi"}` |
| `{"a": 1,}` | `{"a": 1}` |
| `{"a": 1} // Kommentar` | `{"a": 1}` |

---

(json-js)=
## JSON in JavaScript

JSON ist Text. In JavaScript wandelst du ihn in ein Objekt um und zurück.

```javascript
const text = '{"name": "Noemi", "alter": 18}';

const objekt = JSON.parse(text);     // Text → Objekt
console.log(objekt.name);            // Noemi

const zurueck = JSON.stringify(objekt);  // Objekt → Text
console.log(zurueck);                // {"name":"Noemi","alter":18}
```

| Funktion | Richtung | Wann? |
| :--- | :--- | :--- |
| `JSON.parse(text)` | Text → Objekt | Antwort vom Server verarbeiten |
| `JSON.stringify(objekt)` | Objekt → Text | Daten an den Server senden |

Daten von einer Schnittstelle laden:

```javascript
const antwort = await fetch("https://jsonplaceholder.typicode.com/users/1");
const daten = await antwort.json();   // macht das parse automatisch
console.log(daten.name);
```

Mehr zu `fetch` und HTTP: {doc}`http`.

---

(json-tools)=
## JSON prüfen und lesen

| Aufgabe | Werkzeug |
| :--- | :--- |
| Prüfen, ob JSON gültig ist | [jsonlint.com](https://jsonlint.com) oder VS Code (rote Markierung) |
| Schön formatieren | VS Code: `Shift + Alt + F` |
| Im Terminal formatieren (Linux) | `curl ... \| jq` |
| Im Browser ansehen | DevTools → Network → Reiter **Response** oder **Preview** ({doc}`../tools/devtools`) |

---

(json-fehler)=
## Häufige Fehler

| Meldung | Ursache | Lösung |
| :--- | :--- | :--- |
| `Unexpected token ' in JSON` | Einfache Anführungszeichen | Durch `"` ersetzen |
| `Unexpected token } in JSON` | Komma nach dem letzten Eintrag | Komma entfernen |
| `Unexpected end of JSON input` | Leere oder abgeschnittene Antwort | Antwort prüfen, ist sie leer? |
| `Unexpected token < in JSON` | Server hat HTML statt JSON geschickt (oft eine Fehlerseite) | URL und Statuscode prüfen |
| `undefined` beim Zugriff | Schlüssel falsch geschrieben (Gross-/Kleinschreibung zählt) | Schlüssel mit `console.log` prüfen |

---

## Beispiel: Ein kleiner Ablauf

```javascript
const benutzer = { name: "Noemi", hobbys: ["Motorrad"] };

const text = JSON.stringify(benutzer);   // fürs Senden: Objekt → Text
const wieder = JSON.parse(text);         // beim Empfangen: Text → Objekt

console.log(wieder.hobbys[0]);           // Motorrad
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. JSON = Text im Format **Schlüssel: Wert**.
2. `{ }` = Objekt, `[ ]` = Liste.
3. Immer **doppelte** Anführungszeichen, **kein** Komma am Ende, **keine** Kommentare.
4. `JSON.parse` = Text → Objekt, `JSON.stringify` = Objekt → Text.
5. JSON ist der Standard für den Datenaustausch bei APIs (siehe {doc}`rest`).
```

---

## Weiterführend (offizielle Dokumentation)

- [JSON (json.org)](https://www.json.org/json-de.html): offizielle Beschreibung der Syntax
- [JSON (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON): `parse` und `stringify`
- [Fetch API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API): Daten laden
- [jq Manual](https://jqlang.github.io/jq/manual/): JSON im Terminal bearbeiten

Zurück zu: {doc}`http`. Weiter mit: {doc}`rest`. Übersicht: {doc}`index`
