# Netzwerk

Wie Computer miteinander sprechen: Namen werden in Adressen übersetzt, Daten werden über Protokolle ausgetauscht und in Formaten wie JSON verpackt.

```{admonition} Auf einen Blick
:class: tip

- {doc}`dns`: übersetzt Domains in IP-Adressen
- {doc}`http`: Regeln, wie Browser und Server Daten austauschen
- {doc}`json`: das Datenformat für den Austausch
- {doc}`rest`: wie man eine Schnittstelle (API) über HTTP aufbaut
- {doc}`websockets`: dauerhafte Verbindung für Live-Daten
```

Der Weg einer Webseite vom Tippen bis zur Anzeige:

```{mermaid}
flowchart LR
    A["Du tippst<br>google.ch"] --> B["DNS<br>Domain → IP"]
    B --> C["HTTP<br>Anfrage senden"]
    C --> D["Server<br>antwortet"]
    D --> E["JSON / HTML<br>Daten kommen an"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style C fill:#fef9c3,stroke:#ca8a04,color:#000
    style D fill:#f3f4f6,stroke:#6b7280,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
```

Befehle zum Testen von Netzwerk-Problemen: {doc}`../betriebssysteme/linux/netzwerk`, {doc}`../betriebssysteme/windows/netzwerk`.

```{toctree}
:maxdepth: 1

dns
http
json
rest
websockets
```
