(analyse-methoden)=
# Methoden

Kleine Werkzeuge, mit denen du Probleme verstehst, Beteiligte einschätzt und Entscheidungen begründest. Sie sind einfach, aber in jedem Projekt nützlich.

```{admonition} Auf einen Blick
:class: tip

- Lage einschätzen: SWOT → [](#meth-swot)
- Beteiligte einordnen: Stakeholder-Matrix → [](#meth-stakeholder)
- Ursache finden: 5-Why → [](#meth-5why)
- Zahlen bewerten: KPI, ROI, Kosten-Nutzen → [](#meth-kpi)
- Optionen vergleichen: Nutzwertanalyse → [](#meth-nutzwert)
```

---

(meth-uebersicht)=
## Übersicht

| Methode | Frage | Ergebnis |
| :--- | :--- | :--- |
| SWOT | Wie ist die Ausgangslage? | Stärken, Schwächen, Chancen, Risiken |
| Stakeholder-Matrix | Wer ist wie wichtig? | Plan zur Kommunikation |
| 5-Why | Was ist die wahre Ursache? | Grundproblem statt Symptom |
| KPI / ROI | Hat sich es gelohnt? | Messbare Zahlen |
| Nutzwertanalyse | Welche Option ist die beste? | Rangliste mit Punkten |

---

(meth-swot)=
## SWOT-Analyse

Teilt die Lage in **innere** und **äussere** Faktoren, positiv und negativ.

| | Hilfreich | Schädlich |
| :--- | :--- | :--- |
| **Intern** (Firma, Team, Produkt) | **S**trengths (Stärken) | **W**eaknesses (Schwächen) |
| **Extern** (Markt, Umfeld) | **O**pportunities (Chancen) | **T**hreats (Risiken) |

Beispiel: Wartungs-App für Motorräder

| Faktor | Beispiel |
| :--- | :--- |
| Stärke | Einfache Bedienung, Fokus auf eine Zielgruppe |
| Schwäche | Kleines Team, wenig Budget |
| Chance | Viele Fahrer führen Wartungen noch auf Papier |
| Risiko | Grosse Konkurrenz-Apps mit mehr Funktionen |

```{tip}
Aus der SWOT-Analyse leitest du Massnahmen ab: Stärken nutzen, Schwächen beheben, Chancen ergreifen, Risiken absichern.
```

---

(meth-stakeholder)=
## Stakeholder-Analyse

Stakeholder sind alle, die vom Projekt betroffen sind oder es beeinflussen. Die **Macht-Interesse-Matrix** hilft, sie einzuordnen.

| | Wenig Interesse | Viel Interesse |
| :--- | :--- | :--- |
| **Viel Macht** | {bdg-warning}`Zufriedenstellen` | {bdg-danger}`Eng einbinden` |
| **Wenig Macht** | {bdg-secondary}`Beobachten` | {bdg-info}`Informieren` |

| Gruppe | Beispiel | Umgang |
| :--- | :--- | :--- |
| Eng einbinden | Auftraggeber, Projektleiter | Regelmässig abstimmen, mitentscheiden lassen |
| Zufriedenstellen | Geschäftsleitung | Bei wichtigen Punkten informieren |
| Informieren | Endbenutzer | Updates und Schulungen |
| Beobachten | Andere Abteilungen | Gelegentlich informieren |

---

(meth-5why)=
## 5-Why-Methode

Frage mehrmals **Warum?**, bis du die Ursache hinter dem Problem findest.

```{mermaid}
flowchart TD
    P["Problem: Kunde bekommt Ware zu spät"] --> W1["Warum? Versand startet verspätet"]
    W1 --> W2["Warum? Rechnung wird zu spät erstellt"]
    W2 --> W3["Warum? Bestellung wird von Hand geprüft"]
    W3 --> W4["Warum? Daten kommen per E-Mail statt ins System"]
    W4 --> W5["Ursache: Kein Online-Bestellformular"]

    style P fill:#fee2e2,stroke:#dc2626,color:#000
    style W5 fill:#dcfce7,stroke:#16a34a,color:#000
```

```{note}
Fünf ist eine Richtgrösse. Hör auf, wenn du eine Ursache gefunden hast, die du **beheben** kannst.
```

---

(meth-kpi)=
## Kennzahlen: KPI, ROI, Kosten-Nutzen

**KPI** (*Key Performance Indicator*) ist eine Kennzahl, die zeigt, ob ein Ziel erreicht wird.

| Bereich | Beispiel-KPI |
| :--- | :--- |
| Support | Durchschnittliche Antwortzeit |
| Software | Anzahl Fehler pro Release |
| Verkauf | Umsatz pro Monat |
| Prozess | Durchlaufzeit einer Bestellung |
| Benutzer | Anzahl aktiver Benutzer pro Woche |

```{tip}
Gute KPIs sind **SMART**: spezifisch, messbar, attraktiv, realistisch, terminiert. Beispiel: "Antwortzeit im Support bis Ende Q2 unter 4 Stunden."
```

### ROI

Der **ROI** (*Return on Investment*) zeigt, wie viel eine Investition bringt:

```text
ROI = (Gewinn − Kosten) / Kosten × 100 %
```

Beispiel: Ein Tool kostet 10 000 CHF und spart im Jahr 15 000 CHF.

```text
ROI = (15 000 − 10 000) / 10 000 × 100 % = 50 %
```

### Kosten-Nutzen

| | Kosten | Nutzen |
| :--- | :--- | :--- |
| Einmalig | Entwicklung, Einführung, Schulung | Weniger Fehler |
| Laufend | Betrieb, Lizenzen, Wartung | Zeitersparnis, höhere Zufriedenheit |

---

(meth-nutzwert)=
## Nutzwertanalyse

Vergleicht mehrere Optionen anhand gewichteter Kriterien.

**So geht es:** Kriterien wählen, gewichten (Summe 100 %), Optionen mit 1 bis 5 bewerten, Punkte mal Gewicht rechnen, addieren.

| Kriterium | Gewicht | Option A | Option B |
| :--- | :---: | :---: | :---: |
| Kosten | 40 % | 3 | 5 |
| Bedienbarkeit | 35 % | 5 | 3 |
| Sicherheit | 25 % | 4 | 4 |
| **Summe** | 100 % | **4.0** | **4.0** |

Rechnung für Option A: `0.40 × 3 + 0.35 × 5 + 0.25 × 4 = 1.2 + 1.75 + 1.0 = 3.95`

```{tip}
Bei knappem Ergebnis die Gewichte nochmals prüfen: Sie bestimmen das Resultat stärker als die einzelnen Noten.
```

---

(meth-fehler)=
## Häufige Fehler

| Fehler | Problem | Besser |
| :--- | :--- | :--- |
| SWOT ohne Massnahmen | Bleibt eine Liste | Pro Punkt eine Konsequenz festhalten |
| Stakeholder vergessen | Widerstand später | Früh alle Beteiligten sammeln |
| 5-Why endet bei Schuldigen | "Weil Person X einen Fehler machte" | Nach dem **Prozess** fragen, nicht nach Schuld |
| KPI nicht messbar | Kein Beleg für Erfolg | Zahl und Zeitraum festlegen |
| Gewichte erst nach dem Ergebnis | Ergebnis wird passend gemacht | Gewichte **vorher** festlegen |

---

## Merksätze

```{admonition} Das Wichtigste in Kürze
:class: important

1. **SWOT**: Stärken, Schwächen, Chancen, Risiken.
2. **Stakeholder-Matrix**: Macht und Interesse bestimmen den Umgang.
3. **5-Why**: Mehrmals "Warum?" fragen, bis die Ursache klar ist.
4. **KPI** sind messbare Ziele, **ROI** = (Gewinn − Kosten) / Kosten.
5. **Nutzwertanalyse**: Kriterien gewichten, Optionen bewerten, Punkte addieren.
```

---

## Weiterführend (offizielle Dokumentation)

- [SWOT-Analyse (Atlassian)](https://www.atlassian.com/work-management/project-management/swot-analysis): Anleitung mit Vorlage
- [5 Whys (Atlassian)](https://www.atlassian.com/team-playbook/plays/5-whys): Methode mit Beispiel
- [BABOK Guide (IIBA)](https://www.iiba.org/business-analysis-body-of-knowledge/): Standardwerk der Business-Analyse
- [KPI (Atlassian)](https://www.atlassian.com/agile/project-management/kpis): Kennzahlen im Projekt

Zurück zu: {doc}`agile`. Übersicht: {doc}`index`
