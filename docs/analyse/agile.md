(analyse-agile)=
# Agile und Scrum

Agil heisst: in kleinen Schritten arbeiten, oft Rückmeldung holen und flexibel bleiben. **Scrum** und **Kanban** sind die bekanntesten Methoden. Fast jedes Entwicklungsteam arbeitet damit.

```{admonition} Auf einen Blick
:class: tip

- Klassisch oder agil? → [](#agile-vergleich)
- Scrum: Rollen, Ereignisse, Artefakte → [](#agile-scrum)
- Kanban: Board mit Spalten → [](#agile-kanban)
- Aufwand schätzen: Story Points → [](#agile-schaetzen)
```

---

(agile-vergleich)=
## Klassisch oder agil?

| | Klassisch (Wasserfall) | Agil |
| :--- | :--- | :--- |
| Ablauf | Phase für Phase, einmal durch | In kurzen Runden, immer wieder |
| Planung | Alles am Anfang | Laufend anpassen |
| Änderungen | Schwierig und teuer | Willkommen |
| Kunde sieht Ergebnis | Erst am Ende | Nach jeder Runde |
| Gut für | Klare, feste Anforderungen | Unklare oder sich ändernde Anforderungen |

```{mermaid}
flowchart LR
    subgraph Wasserfall
        W1["Anforderungen"] --> W2["Entwurf"] --> W3["Umsetzung"] --> W4["Test"] --> W5["Betrieb"]
    end
```

---

(agile-scrum)=
## Scrum

Scrum arbeitet in **Sprints**: feste Zeitabschnitte von 1 bis 4 Wochen, am Ende steht ein nutzbares Ergebnis.

```{mermaid}
flowchart LR
    A["Product Backlog<br>alle Wünsche"] --> B["Sprint Planning<br>Was machen wir?"]
    B --> C["Sprint<br>1-4 Wochen<br>mit Daily Scrum"]
    C --> D["Sprint Review<br>Ergebnis zeigen"]
    D --> E["Retrospektive<br>Wie arbeiten wir besser?"]
    E --> A

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
```

### Rollen

| Rolle | Aufgabe |
| :--- | :--- |
| Product Owner | Vertritt den Kunden, pflegt und priorisiert das Product Backlog |
| Scrum Master | Hilft dem Team, Scrum richtig zu leben, und räumt Hindernisse weg |
| Developers | Setzen die Arbeit um (Entwicklung, Test, Design) |

### Ereignisse

| Ereignis | Wann? | Zweck |
| :--- | :--- | :--- |
| Sprint | Ganze Runde (1-4 Wochen) | Ein nutzbares Inkrement erstellen |
| Sprint Planning | Zu Beginn | Sprint-Ziel und Aufgaben festlegen |
| Daily Scrum | Täglich, max. 15 Minuten | Kurz abstimmen: Was lief? Was kommt? Was blockiert? |
| Sprint Review | Am Ende | Ergebnis den Stakeholdern zeigen |
| Retrospektive | Nach der Review | Zusammenarbeit verbessern |

### Artefakte

| Artefakt | Bedeutung |
| :--- | :--- |
| Product Backlog | Geordnete Liste **aller** Anforderungen (siehe {doc}`anforderungen`) |
| Sprint Backlog | Aufgaben, die im aktuellen Sprint erledigt werden |
| Inkrement | Das fertige, nutzbare Ergebnis des Sprints |
| Definition of Done | Gemeinsame Liste: Wann gilt etwas als fertig? |

```{note}
Beispiel für eine **Definition of Done**: Code geschrieben, Tests grün, Code-Review gemacht, in Git eingecheckt (siehe {doc}`../programmierung/git`).
```

---

(agile-kanban)=
## Kanban

Kanban zeigt die Arbeit auf einem **Board** mit Spalten. Jede Aufgabe ist eine Karte, die von links nach rechts wandert.

```{mermaid}
flowchart LR
    A["To Do"] --> B["In Arbeit<br>WIP-Limit: 3"] --> C["Review"] --> D["Fertig"]

    style A fill:#f3f4f6,stroke:#6b7280,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style C fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

| Prinzip | Bedeutung |
| :--- | :--- |
| Arbeit sichtbar machen | Alles steht auf dem Board |
| WIP-Limit | Maximale Anzahl Karten pro Spalte, damit nichts liegen bleibt |
| Fluss verbessern | Engpässe erkennen und beseitigen |

### Scrum oder Kanban?

| | Scrum | Kanban |
| :--- | :--- | :--- |
| Rhythmus | Feste Sprints | Laufender Fluss |
| Rollen | Product Owner, Scrum Master, Team | Keine festen Rollen |
| Änderungen | Meist erst im nächsten Sprint | Jederzeit |
| Gut für | Produktentwicklung | Support, Wartung, wechselnde Aufgaben |

```{tip}
Tools für beides: Jira, Trello, GitHub Projects.
```

---

(agile-schaetzen)=
## Aufwand schätzen

Statt Stunden schätzt man oft den **relativen Aufwand** in **Story Points** (meist Fibonacci: 1, 2, 3, 5, 8, 13).

| Punkte | Bedeutung | Beispiel |
| :---: | :--- | :--- |
| `1` | Sehr klein | Text auf einer Seite ändern |
| `3` | Klein bis mittel | Neues Eingabefeld mit Prüfung |
| `5` | Mittel | Neue Liste mit Filter |
| `8` | Gross | Login mit Registrierung |
| `13` | Sehr gross, besser aufteilen | Ganzes Benutzer-Modul |

**Planning Poker:** Jeder im Team wählt verdeckt eine Karte. Weichen die Werte stark ab, wird diskutiert, bis das Team sich einig ist.

```{note}
Die **Velocity** ist die Anzahl Story Points, die ein Team pro Sprint schafft. Damit lässt sich die nächste Planung realistisch machen.
```

---

(agile-fehler)=
## Häufige Fehler

| Fehler | Problem | Besser |
| :--- | :--- | :--- |
| Daily dauert 45 Minuten | Wird zur Sitzung | Maximal 15 Minuten, Details danach |
| Sprint wird mitten drin geändert | Ziel geht verloren | Neue Wünsche ins Backlog, nächster Sprint |
| Keine Definition of Done | Jeder versteht "fertig" anders | Gemeinsam festlegen und aufschreiben |
| Stories zu gross | Passen nicht in einen Sprint | In kleinere Stories aufteilen |
| Retrospektive ausfallen lassen | Das Team lernt nichts | Immer durchführen, 1 bis 2 konkrete Verbesserungen |

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Agil = kleine Schritte, oft Feedback, flexibel bleiben.
2. Scrum: **Sprint** (1-4 Wochen) mit Planning, Daily, Review und Retrospektive.
3. Rollen: **Product Owner** (was), **Scrum Master** (wie), **Developers** (Umsetzung).
4. Das **Product Backlog** enthält alle Wünsche, das **Sprint Backlog** nur die des Sprints.
5. Kanban: Board mit Spalten und **WIP-Limit**.
6. Aufwand schätzt man relativ in **Story Points**.
```

---

## Weiterführend (offizielle Dokumentation)

- [Scrum Guide](https://scrumguides.org/scrum-guide.html): die offizielle Beschreibung von Scrum
- [Agiles Manifest](https://agilemanifesto.org/iso/de/manifesto.html): die Grundwerte
- [Kanban (Atlassian)](https://www.atlassian.com/agile/kanban): Einstieg mit Beispielen
- [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects): Boards direkt im Repo

Zurück zu: {doc}`uml`. Weiter mit: {doc}`methoden`. Übersicht: {doc}`index`
