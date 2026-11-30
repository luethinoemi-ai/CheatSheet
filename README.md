# Noemi CheatSheets

![Sphinx](https://img.shields.io/badge/built%20with-Sphinx-blue)
![Theme](https://img.shields.io/badge/theme-Furo-ff69b4)
![Markdown](https://img.shields.io/badge/written%20in-MyST%20Markdown-informational)

Personal knowledge base created during and after my apprenticeship as an application developer.

Notes, cheat sheets, summaries and explanations of concepts I learned in projects, at school and at work. Every page is short, practical and copy-paste friendly.

**📖 Read online:** https://luethinoemi-ai.github.io/Noemi-CheatSheets/

## Topics

| Topic | Content |
| :--- | :--- |
| **Operating Systems** | Linux and Windows: basics, files, folders, permissions, processes, search, navigation, networking, system info |
| **Networking** | DNS, HTTP, REST, JSON, WebSockets |
| **Programming** | OOP, Git |
| **Tools** | DevTools, VS Code, KIS Web Simulator |
| **Web Development** | HTML, CSS, JavaScript, DOM, Canvas, Vue.js |
| **Glossary** | Short definitions of common IT terms |

## Page structure

Pages of the same topic follow the same layout, so everything is easy to find and compare. For example, `linux/` and `windows/` contain the same files:

`basics`, `dateien`, `dateirechte`, `informationen`, `navigation`, `netzwerk`, `ordner`, `prozesse`, `suche`

Each page has the same sections:

1. Short intro and "at a glance" box
2. Overview table and diagram
3. Commands with examples
4. Common errors
5. Small example workflow
6. Key takeaways and links to the official documentation

## Build locally

You only need this if you want to work on the docs yourself.

```bash
git clone https://github.com/luethinoemi-ai/Noemi-CheatSheets.git
cd Noemi-CheatSheets/docs
pip install sphinx furo myst-parser sphinx-design sphinxcontrib-mermaid
make html
```

The result is in `docs/_build/html/index.html`.

To reload the page automatically while editing:

```bash
pip install sphinx-autobuild
sphinx-autobuild . _build/html
```

## Project structure

```text
Noemi-CheatSheets/
├── _alt/                    old notes (archive)
├── docs/
│   ├── betriebssysteme/     operating systems
│   │   ├── linux/
│   │   └── windows/
│   ├── netzwerk/            networking
│   ├── programmierung/      programming
│   ├── tools/               tools
│   ├── web/                 HTML, CSS, JavaScript, DOM, Canvas, Vue.js
│   ├── conf.py              Sphinx configuration
│   ├── glossar.md           glossary
│   └── index.md             start page
└── README.md
```

## Adding a cheat sheet

1. Create a new `.md` file in the matching topic folder (copy an existing page as a template).
2. Make sure it appears in the `toctree` of that folder's `index.md` (folders using `:glob:` pick it up automatically).
3. Run `make html` in `docs` and check the result.
4. Commit and push. The website is rebuilt automatically.

## Roadmap

- [ ] Comparison page Linux / Windows / macOS
- [ ] macOS section
- [ ] More networking and security topics

## Author

Noemi, application development apprentice.
GitHub: [@luethinoemi-ai](https://github.com/luethinoemi-ai)
