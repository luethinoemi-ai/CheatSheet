(analyse-uml)=
# UML

UML (*Unified Modeling Language*) ist eine Zeichensprache, um Software und Abläufe zu beschreiben. Mit wenigen Diagrammen erklärst du ein System, bevor du programmierst.

```{admonition} Auf einen Blick
:class: tip

- Welches Diagramm wofür? → [](#uml-uebersicht)
- Use-Case-Diagramm: Wer macht was? → [](#uml-usecase)
- Klassendiagramm: Aufbau → [](#uml-klassen)
- Sequenzdiagramm: Ablauf → [](#uml-sequenz)
- Aktivitätsdiagramm: Schritte → [](#uml-aktivitaet)
```

---

(uml-uebersicht)=
## Welches Diagramm wofür?

| Diagramm | Frage | Zeigt | Gruppe |
| :--- | :--- | :--- | :---: |
| Use Case | Wer kann was mit dem System tun? | Akteure und Funktionen | {bdg-info}`Verhalten` |
| Aktivität | Wie läuft ein Vorgang ab? | Schritte und Entscheidungen | {bdg-info}`Verhalten` |
| Sequenz | Wer sendet wann was an wen? | Nachrichten über die Zeit | {bdg-info}`Verhalten` |
| Klassen | Woraus besteht das System? | Klassen und Beziehungen | {bdg-success}`Struktur` |

```{tip}
Als Faustregel: Für Kunden zeichnest du **Use Case** und **Aktivität**, für Entwickler **Klassen** und **Sequenz**.
```

---

(uml-usecase)=
## Use-Case-Diagramm

Zeigt, **wer** (Akteur) **was** (Funktion) mit dem System tun kann.

```{mermaid}
flowchart LR
    F(["Motorradfahrer"])
    A(["Administrator"])

    subgraph System["Wartungs-App"]
        U1["Wartung erfassen"]
        U2["Wartungen ansehen"]
        U3["Benutzer sperren"]
    end

    F --> U1
    F --> U2
    A --> U3
    A --> U2
```

| Element | Bedeutung |
| :--- | :--- |
| Akteur | Person oder System ausserhalb (z. B. Fahrer, Admin) |
| Use Case | Eine Funktion des Systems (Oval) |
| Systemgrenze | Was gehört zum System, was nicht |

```{note}
Jeder Use Case lässt sich als {doc}`User Story <anforderungen>` formulieren.
```

---

(uml-klassen)=
## Klassendiagramm

Zeigt Klassen mit **Attributen** und **Methoden** und wie sie zusammenhängen. Es passt direkt zu {doc}`../programmierung/oop`.

```{mermaid}
classDiagram
    class Fahrzeug {
        -String marke
        -int baujahr
        +fahren()
    }
    class Motorrad {
        -int hubraum
        +wheelie()
    }
    class Auto {
        -int tueren
        +hupen()
    }
    class Besitzer {
        -String name
    }

    Fahrzeug <|-- Motorrad
    Fahrzeug <|-- Auto
    Besitzer "1" --> "*" Fahrzeug : besitzt
```

| Teil | Bedeutung |
| :--- | :--- |
| Oberer Block | Name der Klasse |
| Mittlerer Block | Attribute (Daten) |
| Unterer Block | Methoden (Funktionen) |
| `+` | public (überall sichtbar) |
| `-` | private (nur in der Klasse sichtbar) |
| `#` | protected (Klasse und Unterklassen) |

### Beziehungen

| Beziehung | Mermaid | Bedeutung | Beispiel |
| :--- | :---: | :--- | :--- |
| Vererbung | `<\|--` | "ist ein" | Motorrad **ist ein** Fahrzeug |
| Assoziation | `-->` | "kennt / nutzt" | Besitzer besitzt Fahrzeuge |
| Aggregation | `o--` | "hat", Teil kann allein existieren | Garage hat Fahrzeuge |
| Komposition | `*--` | "besteht aus", Teil stirbt mit | Motorrad hat einen Motor |

### Multiplizität

| Angabe | Bedeutung |
| :---: | :--- |
| `1` | genau eins |
| `0..1` | null oder eins |
| `*` | beliebig viele |
| `1..*` | mindestens eins |

---

(uml-sequenz)=
## Sequenzdiagramm

Zeigt, **in welcher Reihenfolge** Beteiligte Nachrichten austauschen.

```{mermaid}
sequenceDiagram
    participant B as Benutzer
    participant A as App
    participant S as Server
    participant D as Datenbank

    B->>A: Wartung speichern
    A->>S: POST /wartungen
    S->>D: Wartung einfügen
    D-->>S: OK
    S-->>A: 201 Created
    A-->>B: Bestätigung anzeigen
```

| Pfeil | Bedeutung |
| :---: | :--- |
| `->>` | Anfrage / Nachricht |
| `-->>` | Antwort |
| Senkrechte Linie | Lebenslinie der Beteiligten, Zeit läuft nach unten |

Mehr zum Ablauf mit Server: {doc}`../netzwerk/http`, {doc}`../netzwerk/rest`.

---

(uml-aktivitaet)=
## Aktivitätsdiagramm

Zeigt Schritte, Entscheidungen und parallele Abläufe. Es ist dem Prozessdiagramm sehr ähnlich (siehe {doc}`prozesse`).

```{mermaid}
flowchart TD
    S(["Start"]) --> A["Anmelden"]
    A --> B{"Login<br>korrekt?"}
    B -->|"nein"| C["Fehlermeldung zeigen"]
    C --> A
    B -->|"ja"| D["Übersicht öffnen"]
    D --> E(["Ende"])

    style S fill:#dcfce7,stroke:#16a34a,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
```

| Element | Bedeutung |
| :--- | :--- |
| Start / Ende | Anfang und Ende des Ablaufs |
| Aktion | Ein Schritt |
| Entscheidung (Raute) | Verzweigung mit beschrifteten Ausgängen |

---

(uml-fehler)=
## Häufige Fehler

| Fehler | Problem | Besser |
| :--- | :--- | :--- |
| Alles in ein Diagramm packen | Unlesbar | Ein Diagramm pro Frage |
| Vererbung und Assoziation vertauschen | Falsche Aussage | Test: "A **ist ein** B" = Vererbung |
| Pfeilrichtung falsch | Beziehung zeigt in die falsche Richtung | Pfeil zeigt zur Oberklasse bzw. zur genutzten Klasse |
| Sichtbarkeit vergessen | Unklar, was privat ist | `+` und `-` angeben |
| Diagramm ohne Titel | Niemand weiss, was es zeigt | Kurzen Titel oder Erklärung dazu |

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. **Use Case**: wer macht was. **Aktivität**: wie läuft es ab. **Sequenz**: wer sendet wann was. **Klassen**: woraus besteht es.
2. Vererbung = "**ist ein**", Assoziation = "**kennt**", Komposition = "**besteht aus**".
3. `+` public, `-` private, `#` protected.
4. Ein Diagramm beantwortet **eine** Frage.
5. Für Kunden zeichnest du einfache Diagramme, für Entwickler genaue.
```

---

## Weiterführend (offizielle Dokumentation)

- [UML (OMG)](https://www.omg.org/spec/UML/): offizielle Spezifikation
- [Mermaid Klassendiagramm](https://mermaid.js.org/syntax/classDiagram.html): Klassen in Markdown zeichnen
- [Mermaid Sequenzdiagramm](https://mermaid.js.org/syntax/sequenceDiagram.html): Abläufe in Markdown zeichnen
- [PlantUML](https://plantuml.com/de/): UML-Diagramme aus Text

Zurück zu: {doc}`prozesse`. Weiter mit: {doc}`agile`. Übersicht: {doc}`index`
