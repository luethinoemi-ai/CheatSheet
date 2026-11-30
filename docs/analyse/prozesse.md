(analyse-prozesse)=
# Prozesse

Ein Geschäftsprozess ist eine Abfolge von Schritten, die ein Ziel erreicht, z. B. "Bestellung bearbeiten". Wer Prozesse beschreibt, erkennt Schwachstellen und weiss, was Software übernehmen soll.

```{admonition} Auf einen Blick
:class: tip

- Ist- und Soll-Prozess → [](#proz-ist-soll)
- BPMN: die Bausteine → [](#proz-bpmn)
- Ein Beispiel zeichnen → [](#proz-beispiel)
- Prozesse verbessern → [](#proz-verbessern)
```

---

(proz-ist-soll)=
## Ist- und Soll-Prozess

| Begriff | Bedeutung | Frage |
| :--- | :--- | :--- |
| {bdg-warning}`Ist-Prozess` | So läuft es **heute** | Was passiert wirklich? |
| {bdg-success}`Soll-Prozess` | So soll es **künftig** laufen | Wie wäre es besser? |
| Schwachstelle | Stelle mit Verzögerung, Fehlern oder Doppelarbeit | Wo hakt es? |

```{mermaid}
flowchart LR
    A["Ist-Prozess<br>aufnehmen"] --> B["Schwachstellen<br>finden"]
    B --> C["Soll-Prozess<br>entwerfen"]
    C --> D["Umsetzen<br>(z. B. mit Software)"]

    style A fill:#fef9c3,stroke:#ca8a04,color:#000
    style B fill:#fee2e2,stroke:#dc2626,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#dbeafe,stroke:#2563eb,color:#000
```

```{tip}
Zeichne zuerst den Ist-Prozess, bevor du Verbesserungen planst. Sonst löst du das falsche Problem.
```

---

(proz-bpmn)=
## BPMN: Die Bausteine

**BPMN** (*Business Process Model and Notation*) ist die Standardschrift für Prozesse. Wer sie kennt, versteht Prozessbilder in jeder Firma.

| Baustein | Form | Bedeutung |
| :--- | :--- | :--- |
| Start-Ereignis | Kreis mit dünnem Rand | Hier beginnt der Prozess |
| End-Ereignis | Kreis mit dickem Rand | Hier endet der Prozess |
| Aufgabe (Task) | Abgerundetes Rechteck | Ein Arbeitsschritt |
| Gateway | Raute | Entscheidung oder Verzweigung |
| Sequenzfluss | Pfeil | Reihenfolge der Schritte |
| Pool / Lane | Bahn | Wer ist zuständig (Rolle oder Abteilung) |

### Gateways

| Gateway | Symbol | Bedeutung |
| :--- | :---: | :--- |
| Exklusiv (XOR) | `X` | Es wird **genau ein** Weg gewählt (ja oder nein) |
| Parallel (AND) | `+` | **Alle** Wege laufen gleichzeitig |
| Inklusiv (OR) | `O` | **Ein oder mehrere** Wege sind möglich |

```{note}
Mermaid kann kein echtes BPMN. Die Beispiele hier sind Flussdiagramme mit denselben Ideen. Für echtes BPMN nutzt du Tools wie *bpmn.io* oder *Camunda Modeler*.
```

---

(proz-beispiel)=
## Beispiel: Bestellung bearbeiten

```{mermaid}
flowchart TD
    S(["Bestellung eingegangen"]) --> A["Bestellung prüfen"]
    A --> B{"Artikel<br>verfügbar?"}
    B -->|"ja"| C["Rechnung erstellen"]
    B -->|"nein"| D["Kunde informieren"]
    D --> E(["Ende: abgebrochen"])
    C --> F["Ware versenden"]
    F --> G(["Ende: abgeschlossen"])

    style S fill:#dcfce7,stroke:#16a34a,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
    style G fill:#dcfce7,stroke:#16a34a,color:#000
```

### Mit Zuständigkeiten (Lanes)

```{mermaid}
flowchart LR
    subgraph Kunde
        K1["Bestellt"]
        K2["Erhält Ware"]
    end
    subgraph Verkauf
        V1["Prüft Bestellung"]
        V2["Erstellt Rechnung"]
    end
    subgraph Lager
        L1["Packt und versendet"]
    end

    K1 --> V1 --> V2 --> L1 --> K2
```

| Schritt | Wer? | Was? |
| :--- | :--- | :--- |
| 1 | Kunde | Bestellt |
| 2 | Verkauf | Prüft, ob die Bestellung vollständig ist |
| 3 | Verkauf | Erstellt die Rechnung |
| 4 | Lager | Verpackt und versendet |
| 5 | Kunde | Erhält die Ware |

---

(proz-verbessern)=
## Prozesse verbessern

Fragen, die du bei jedem Prozess stellen kannst:

| Problem | Frage | Mögliche Lösung |
| :--- | :--- | :--- |
| Doppelte Arbeit | Wird dieselbe Information zweimal eingetragen? | Eine gemeinsame Datenquelle |
| Wartezeit | Wo wartet jemand auf jemand anderen? | Automatische Benachrichtigung |
| Handarbeit | Welche Schritte sind immer gleich? | Automatisieren (Skript, Software) |
| Fehler | Wo entstehen Fehler? | Prüfung oder Pflichtfelder einbauen |
| Medienbruch | Wechselt die Information zwischen Papier, Excel und Mail? | Ein System für alles |

---

(proz-fehler)=
## Häufige Fehler

| Fehler | Problem | Besser |
| :--- | :--- | :--- |
| Zu viele Details | Diagramm wird unlesbar | Auf wichtige Schritte beschränken |
| Kein klares Ende | Prozess läuft ins Leere | Immer Start **und** Ende zeichnen |
| Entscheidung ohne Beschriftung | Pfeile nach der Raute sind unklar | Jeden Ausgang beschriften (ja / nein) |
| Zuständigkeit fehlt | Niemand fühlt sich verantwortlich | Lanes nutzen |
| Soll vor Ist | Man verbessert etwas, das man nicht kennt | Erst den Ist-Prozess aufnehmen |

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Ein Prozess hat **Start**, **Schritte**, **Entscheidungen** und **Ende**.
2. Zuerst den **Ist-Prozess** aufnehmen, dann den **Soll-Prozess** entwerfen.
3. BPMN: Kreis = Ereignis, Rechteck = Aufgabe, Raute = Entscheidung, Pfeil = Ablauf.
4. Lanes zeigen, **wer** für einen Schritt zuständig ist.
5. Gute Prozessdiagramme sind einfach und beschriftet.
```

---

## Weiterführend (offizielle Dokumentation)

- [BPMN (OMG)](https://www.omg.org/spec/BPMN/): offizielle Spezifikation
- [bpmn.io](https://bpmn.io/): kostenloser BPMN-Editor im Browser
- [Mermaid Flowchart](https://mermaid.js.org/syntax/flowchart.html): Flussdiagramme in Markdown

Zurück zu: {doc}`anforderungen`. Weiter mit: {doc}`uml`. Übersicht: {doc}`index`
