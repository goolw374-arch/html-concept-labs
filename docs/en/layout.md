# What's inside & repository layout

Currently there is one theme — **convex optimization** — with **8 interactive experiments**: a 5-stop micro series on convexity (convex sets → convex functions → 3-D epigraphs → sublevel sets → properties of convex sets), 2 2-D/3-D lab suites (Geometry Lab, Gradient Descent Lab), and a zero-dependency "lite" gradient-iteration demo.

**The full list, usage notes, and recommended learning path live in the theme folder** — go take a look:

- [**convex-optimization/**](../../convex-optimization/) — the theme folder (GitHub renders its README automatically)
- [Convex Optimization in detail · convex-optimization/README.md](../../convex-optimization/README.md)

## Repository layout

```
html-concept-labs/
├── index.html                        Landing page (GitHub Pages entry, cards link to all experiments)
├── README.md                         This guide (Chinese main version)
├── README.en.md / README.ja.md / README.de.md / README.fr.md   Translations (summary)
├── LICENSE                           CC BY-NC 4.0 licence
├── CONTRIBUTING.md                   Contributing guide (Chinese main version)
├── CONTRIBUTING.en.md / .ja.md / .de.md / .fr.md   Translations of the contributing guide
├── docs/                             Extra docs by language: about · vision · layout · wishlist · FAQ · license
├── .nojekyll                         Skip Jekyll build, serve static files as-is
├── assets/
│   ├── demo.gif                      Hero demo animation for README / homepage
│   ├── demo.en.gif                   English hero demo used by README.en.md
│   ├── annas-archive-farewell.jpg    Anna's Archive farewell notice screenshot (vision section)
│   ├── zlibrary-tribute.jpg          Z-Library memorial banner for Anna's Archive (vision section)
│   ├── anna-never-dies.jpg         Vision illustration in README: Anna's Archive “Anna never dies, anyone can be Anna.”
│   └── social-preview.png            Social preview cover (1280×640)
├── .github/
│   ├── ISSUE_TEMPLATE/               Issue forms: concept idea / correction / new experiment claim
│   └── PULL_REQUEST_TEMPLATE.md      PR self-check list
└── convex-optimization/              Theme: convex optimization
    ├── README.md                     Theme guide and detailed listing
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

**Convention**: one folder in the root = one theme (`convex-optimization/` today; `physics/`, `computer-science/`, … tomorrow). A theme may contain sub-folders for a series; its detailed listing lives in its own `README.md` (see [`convex-optimization/README.md`](../../convex-optimization/README.md)). **Adding a theme needs no configuration change** — after a push, GitHub Pages publishes automatically; just add an entry in `index.html` and the root README, and complete the theme's `README.md`.


---

[← Back to README](../../README.en.md)
