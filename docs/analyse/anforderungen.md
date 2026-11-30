(analyse-anforderungen)=
# Anforderungen

Eine Anforderung beschreibt, was ein System können oder erfüllen muss. Gute Anforderungen sind klar, überprüfbar und verständlich für Kunden **und** Entwickler.

```{admonition} Auf einen Blick
:class: tip

- Arten: funktional und nicht-funktional → [](#anf-arten)
- User Stories: "Als ... möchte ich ..., damit ..." → [](#anf-stories)
- Akzeptanzkriterien: Wann ist es fertig? → [](#anf-kriterien)
- Priorisieren mit MoSCoW → [](#anf-prio)
- Lastenheft und Pflichtenheft → [](#anf-hefte)
```

---

(anf-ablauf)=
## Wie entstehen Anforderungen?

```{mermaid}
flowchart LR
    A["Stakeholder<br>befragen"] --> B["Anforderungen<br>sammeln"]
    B --> C["Analysieren und<br>priorisieren"]
    C --> D["Dokumentieren"]
    D --> E["Mit Kunde<br>prüfen"]
    E -->|"unklar"| B
    E -->|"ok"| F["Freigeben"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style C fill:#fef9c3,stroke:#ca8a04,color:#000
    style F fill:#dcfce7,stroke:#16a34a,color:#000
```

| Begriff | Bedeutung |
| :--- | :--- |
| Stakeholder | Alle, die vom System betroffen sind: Kunden, Benutzer, Chef, Support |
| Anforderung | Was das System können oder erfüllen soll |
| Erheben | Durch Interviews, Workshops, Beobachten, Fragebögen sammeln |

---

(anf-arten)=
## Arten von Anforderungen

| Art | Frage | Beispiel (Wartungs-App für Motorräder) |
| :--- | :--- | :--- |
| {bdg-success}`funktional` | **Was** soll das System tun? | Der Benutzer kann eine Wartung mit Datum und Kilometerstand erfassen |
| {bdg-info}`nicht-funktional` | **Wie gut** soll es das tun? | Die Liste lädt in unter 2 Sekunden |
| {bdg-warning}`Rahmenbedingung` | Was ist vorgegeben? | Die App läuft auf Android und iOS |

Typische nicht-funktionale Anforderungen:

| Kategorie | Beispiel |
| :--- | :--- |
| Leistung | Antwortzeit unter 2 Sekunden |
| Sicherheit | Passwörter werden verschlüsselt gespeichert |
| Bedienbarkeit | Neue Benutzer finden die Hauptfunktion ohne Anleitung |
| Verfügbarkeit | Das System läuft zu 99 % der Zeit |
| Datenschutz | Daten werden nach DSGVO / Schweizer DSG behandelt |

---

(anf-stories)=
## User Stories

Eine **User Story** beschreibt eine Anforderung aus Sicht des Benutzers, in einem Satz.

```text
Als <Rolle>
möchte ich <Funktion>,
damit <Nutzen>.
```

Beispiele:

```text
Als Motorradfahrer
möchte ich meine letzte Wartung eintragen,
damit ich weiss, wann die nächste fällig ist.

Als Administrator
möchte ich Benutzer sperren können,
damit Missbrauch verhindert wird.
```

| Teil | Bedeutung |
| :--- | :--- |
| Rolle | **Wer** braucht es? |
| Funktion | **Was** soll möglich sein? |
| Nutzen | **Warum** ist das wichtig? |

### Gute Stories: INVEST

| Buchstabe | Bedeutung | Frage |
| :---: | :--- | :--- |
| `I` | Independent (unabhängig) | Kann sie allein umgesetzt werden? |
| `N` | Negotiable (verhandelbar) | Gibt es Spielraum bei der Lösung? |
| `V` | Valuable (wertvoll) | Bringt sie dem Benutzer etwas? |
| `E` | Estimable (schätzbar) | Kann das Team den Aufwand einschätzen? |
| `S` | Small (klein) | Passt sie in einen Sprint? |
| `T` | Testable (testbar) | Kann man prüfen, ob sie erfüllt ist? |

---

(anf-kriterien)=
## Akzeptanzkriterien

Sie legen fest, **wann** eine Story fertig ist. Beliebt ist das Format **Given / When / Then**:

```text
Given  der Benutzer ist angemeldet
When   er eine Wartung mit Datum und Kilometerstand speichert
Then   erscheint die Wartung in der Liste
And    die nächste Fälligkeit wird berechnet
```

| Teil | Bedeutung |
| :--- | :--- |
| `Given` | Ausgangslage |
| `When` | Aktion |
| `Then` | Erwartetes Ergebnis |

```{tip}
Frage dich bei jedem Kriterium: Kann ich es mit **Ja** oder **Nein** prüfen? Wenn nicht, ist es zu unklar.
```

---

(anf-prio)=
## Priorisieren mit MoSCoW

Nicht alles ist gleich wichtig. Mit **MoSCoW** teilst du Anforderungen in vier Gruppen:

| Stufe | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| {bdg-danger}`Must` | Muss sein, sonst ist das System unbrauchbar | Wartung erfassen |
| {bdg-warning}`Should` | Sollte sein, wichtig aber nicht zwingend | Erinnerung per Benachrichtigung |
| {bdg-info}`Could` | Kann sein, wenn Zeit bleibt | Fotos zur Wartung hinzufügen |
| {bdg-secondary}`Won't` | Wird diesmal **nicht** umgesetzt | Anbindung an Werkstatt-Termine |

---

(anf-hefte)=
## Lastenheft und Pflichtenheft

| | Lastenheft | Pflichtenheft |
| :--- | :--- | :--- |
| Von wem? | Auftraggeber (Kunde) | Auftragnehmer (Entwickler) |
| Inhalt | **Was** wird gewünscht? | **Wie** wird es umgesetzt? |
| Detailgrad | Grob, aus Kundensicht | Detailliert, technisch |
| Frage | "Was brauche ich?" | "Wie erfülle ich das?" |

```{mermaid}
flowchart LR
    A["Kunde schreibt<br>Lastenheft"] --> B["Entwickler schreibt<br>Pflichtenheft"]
    B --> C["Kunde prüft<br>und genehmigt"]
    C --> D["Umsetzung"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef9c3,stroke:#ca8a04,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
```

---

(anf-fehler)=
## Häufige Fehler

| Fehler | Beispiel | Besser |
| :--- | :--- | :--- |
| Zu vage | "Die App soll schnell sein." | "Die Liste lädt in unter 2 Sekunden." |
| Lösung statt Problem | "Wir brauchen eine rote Taste." | "Der Benutzer muss den Vorgang abbrechen können." |
| Nicht testbar | "Die Bedienung soll einfach sein." | "90 % der Testpersonen finden die Funktion in 30 Sekunden." |
| Mehrere Dinge in einer Anforderung | "Erfassen, bearbeiten und exportieren." | In drei Anforderungen aufteilen |
| Stakeholder vergessen | Support wurde nie gefragt | Alle Betroffenen früh einbeziehen |

---

## Beispiel: Ein kleiner Ablauf

```text
1. Stakeholder: Motorradfahrer wollen Wartungen im Blick behalten.
2. Story:       Als Motorradfahrer möchte ich eine Wartung eintragen, damit ich die nächste Fälligkeit kenne.
3. Kriterium:   Given angemeldet, When Wartung gespeichert, Then erscheint sie in der Liste.
4. Priorität:   Must.
5. Umsetzung:   Im nächsten Sprint (siehe agile).
```

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. Anforderung = was das System können (**funktional**) oder wie gut es sein soll (**nicht-funktional**).
2. User Story: **Als** Rolle **möchte ich** Funktion, **damit** Nutzen.
3. Akzeptanzkriterien (Given / When / Then) sagen, wann eine Story fertig ist.
4. Gute Anforderungen sind klar, klein und **testbar** (INVEST).
5. MoSCoW priorisiert: Must, Should, Could, Won't.
6. Lastenheft = was der Kunde will, Pflichtenheft = wie der Entwickler es umsetzt.
```

---

## Weiterführend (offizielle Dokumentation)

- [User Stories (Atlassian)](https://www.atlassian.com/agile/project-management/user-stories): Aufbau und Beispiele
- [Gherkin / Given-When-Then (Cucumber)](https://cucumber.io/docs/gherkin/reference/): Schreibweise für Akzeptanzkriterien
- [BABOK Guide (IIBA)](https://www.iiba.org/business-analysis-body-of-knowledge/): Standardwerk der Business-Analyse

Weiter mit: {doc}`prozesse`. Übersicht: {doc}`index`
