
# Analyse & Projekte

Wie IT-Projekte entstehen: Anforderungen verstehen, Abläufe beschreiben, Lösungen modellieren und im Team umsetzen. Dieses Wissen verbindet Technik mit dem, was ein Unternehmen wirklich braucht.

```{admonition} Auf einen Blick
:class: tip

- {doc}`anforderungen`: Was soll das System können? User Stories, Akzeptanzkriterien
- {doc}`prozesse`: Wie läuft ein Ablauf heute und künftig? BPMN, Ist/Soll
- {doc}`uml`: Wie zeichne ich ein System? Use Case, Klassen, Sequenz
- {doc}`agile`: Wie arbeitet ein Team? Scrum, Kanban
- {doc}`methoden`: Werkzeuge für Analyse und Entscheidungen: SWOT, Stakeholder, KPI
```

Der Weg von der Idee zur fertigen Lösung:

```{mermaid}
flowchart LR
    A["1. Problem<br>verstehen"] --> B["2. Anforderungen<br>sammeln"]
    B --> C["3. Prozesse und<br>System modellieren"]
    C --> D["4. Umsetzen<br>im Team (agil)"]
    D --> E["5. Prüfen und<br>abnehmen"]
    E -->|"Feedback"| B

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style C fill:#fef9c3,stroke:#ca8a04,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
```

| Phase | Frage | Seite |
| :--- | :--- | :--- |
| Problem verstehen | Was ist das eigentliche Problem? | {doc}`methoden` |
| Anforderungen sammeln | Was braucht der Kunde? | {doc}`anforderungen` |
| Modellieren | Wie läuft es ab, wie ist es aufgebaut? | {doc}`prozesse`, {doc}`uml` |
| Umsetzen | Wie organisiert sich das Team? | {doc}`agile` |
| Prüfen | Ist es so geworden, wie gewünscht? | {doc}`anforderungen` |

```{note}
Die Technik dazu findest du in {doc}`../programmierung/index` und {doc}`../web/index`.
```

```{toctree}
:maxdepth: 1

anforderungen
prozesse
uml
agile
methoden
```
