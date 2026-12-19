# Inhalt & Repository-Struktur

Derzeit gibt es ein Thema — **konvexe Optimierung** — mit **8 interaktiven Experimenten**: eine 5-stationige Mikro-Reihe zur Konvexität (konvexe Mengen → konvexe Funktionen → 3-D-Epigraph → Subniveaumengen → Eigenschaften konvexer Mengen), 2 2-D/3-D-Laborreihen (Geometrie-Labor, Gradientenabstieg-Labor) und eine abhängigkeitsfreie „Lite“-Demo des Gradientenverfahrens.

**Die vollständige Liste, Bedienhinweise und der empfohlene Lernpfad stehen im Themenordner** — schau dort vorbei:

- [**convex-optimization/**](../../convex-optimization/) — der Themenordner (GitHub zeigt dessen README automatisch an)
- [Konvexe Optimierung im Detail · convex-optimization/README.md](../../convex-optimization/README.md)

## Repository-Struktur

```
html-concept-labs/
├── index.html                        Startseite (GitHub-Pages-Einstieg, Karten führen zu allen Experimenten)
├── README.md                         Diese Anleitung (chinesische Hauptversion)
├── README.en.md / README.ja.md / README.de.md / README.fr.md   Übersetzungen (Zusammenfassung)
├── LICENSE                           CC BY-NC 4.0 Lizenz
├── CONTRIBUTING.md                   Leitfaden zum Mitmachen (chinesische Hauptversion)
├── CONTRIBUTING.en.md / .ja.md / .de.md / .fr.md   Übersetzungen des Leitfadens
├── docs/                             Weitere Dokus pro Sprache: Was ist das? · Vision · Struktur · Wunschliste · FAQ · Lizenz
├── .nojekyll                         Jekyll-Build überspringen, statische Dateien unverändert ausliefern
├── assets/
│   ├── demo.gif                      Demo-Animation für README / Startseite
│   ├── annas-archive-farewell.jpg    Screenshot der Abschiedsmitteilung von Anna's Archive (Vision-Kapitel)
│   ├── zlibrary-tribute.jpg          Z-Library-Gedenkbanner für Anna's Archive (Vision-Kapitel)
│   ├── anna-never-dies.jpg         Vision-Illustration in der README: Anna’s Archive „Anna never dies, anyone can be Anna.“
│   └── social-preview.png            Vorschaubild fürs Teilen (1280×640)
├── .github/
│   ├── ISSUE_TEMPLATE/               Issue-Formulare: Konzeptidee / Korrektur / neues Experiment
│   └── PULL_REQUEST_TEMPLATE.md      PR-Selbstcheckliste
└── convex-optimization/              Thema: Konvexe Optimierung
    ├── README.md                     Themenbeschreibung und ausführliche Liste
    ├── 凸性实验/
    │   ├── 01-凸集.html
    │   ├── 02-凸函数.html
    │   ├── 03-三维上图集.html
    │   ├── 04-下水平集.html
    │   └── 05-凸集性质.html
    ├── 凸集与凸函数实验室.html
    ├── 梯度下降实验室.html
    └── 梯度迭代法.html
```

**Konvention**: ein Ordner im Wurzelverzeichnis = ein Thema (`convex-optimization/` heute; `physics/`, `computer-science/` … morgen). Innerhalb eines Themas sind Unterordner für Reihen möglich; die ausführliche Liste steht in der `README.md` des Themas (siehe [`convex-optimization/README.md`](../../convex-optimization/README.md)). **Ein neues Thema braucht keine Konfigurationsänderung** — nach dem Push veröffentlicht GitHub Pages automatisch; bitte nur in `index.html` und im Wurzel-README je einen Eintrag ergänzen und die `README.md` im Themenordner vervollständigen.


---

[← Zurück zur README](../../README.de.md)
