# HTML Concept Labs

**Put abstract concepts into your browser — and play with them by hand.**

**简体中文** · [English](README.en.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

[![Try it online](https://img.shields.io/badge/GitHub%20Pages-online-2058cf?style=flat-square)](https://goolw374-arch.github.io/html-concept-labs/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-00806f?style=flat-square)](#contribute)
[![Any Field](https://img.shields.io/badge/concepts-any%20field-e0561a?style=flat-square)](#concept-wishlist-any-field-is-welcome)
[![Single File](https://img.shields.io/badge/single--file-HTML-2b4668?style=flat-square)](#submission-checklist-self-check-before-submitting)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-00806f?style=flat-square)](LICENSE)
[![Any Discipline](https://img.shields.io/badge/disciplines-all%20welcome-7c3aed?style=flat-square)](#concept-wishlist-any-field-is-welcome)

[Try it online](https://goolw374-arch.github.io/html-concept-labs/) · [Vision](#vision-knowledge-sharing-towards-a-knowledge-commons) · [How to use](#how-to-use) · [What's inside & repository layout](#whats-inside--repository-layout) · [Contribute](#contribute) · [Four-step workflow](#contributing-a-new-experiment-four-steps) · [Checklist](#submission-checklist-self-check-before-submitting) · [Concept wishlist](#concept-wishlist-any-field-is-welcome) · [FAQ](#faq)

> **In one sentence:** an open collection of **interactive concept demos for everyone** — every idea that is "hard to get from text alone" deserves an HTML demo you can drag and spin yourself.
>
> Today it holds **8 experiments on convex optimization**, but it is **not only for convex optimization**. Math, physics, chemistry, biology, medicine, computer science, economics, engineering, psychology, linguistics, art… concepts from **any discipline** are welcome — and you are invited to help maintain and improve it.

![HTML Concept Labs demo (English UI): drag points A and B and watch whether the segment stays inside the set; click "Circle" to see a counterexample instantly](assets/demo.en.gif)

---

## What is this?

Some concepts are not hard — they are just missing a "feel":

- Why is a convex set called convex? — Drag two points and see whether the segment ever leaves the set.
- Why is the derivative the slope of the tangent? — Stick a tangent line on and watch it touch the curve at one point.
- What is the Fourier transform actually doing? — Turn the frequency axis and watch a square wave split into sine waves.
- Why does gradient descent zigzag? — Turn up the step size and watch the oscillation with your own eyes.

**HTML Concept Labs** turns all of these into **single HTML files**: no setup, no sign-up, just open in a browser and play — also hosted online via GitHub Pages. Each demo is tiny and light, yet makes an abstract idea click.

We believe three things:

1. **A concept you can touch is truly yours.** Interaction adds a layer of intuition that text cannot; one drag beats three paragraphs of definitions.
2. **Good science communication should be free and accessible.** Single file, zero barrier, works offline, readable on a phone.
3. **Good content grows with the community.** No one can cover every field — but every field has someone willing to explain the concept they know best.

---

## Vision: knowledge sharing, towards a knowledge commons

On December 16, 2026, **Anna's Archive** — once a single step away from becoming "the largest truly open library in human history" — announced its end: after a wave of injunctions and judgments, the team could no longer reach even its own servers and left only a farewell letter on its homepage. It had sheltered countless students, researchers, and out-of-print books — and became unreachable overnight.

<figure>
  <img src="assets/annas-archive-farewell.jpg" alt="Screenshot of the farewell notice on Anna's Archive's homepage (Chinese translation): The end of Anna's Archive" width="380">
  <figcaption>The farewell notice Anna's Archive left on its homepage (December 16, 2026; Chinese translation)</figcaption>
</figure>

<figure>
  <img src="assets/zlibrary-tribute.jpg" alt="Memorial banner on Z-Library's homepage: Anna never dies, anyone can be Anna." width="340">
  <figcaption>The memorial banner Z-Library put on its homepage for Anna's Archive: "Anna never dies, anyone can be Anna." (December 2026)</figcaption>
</figure>

Its ending is sad, and sobering: **once knowledge is locked behind a paywall, a membership, or one company's servers, it no longer truly belongs to the people who need it.** The "ability to read" we take for granted rests on countless acts of goodwill and open licences; take those away and knowledge becomes a privilege of the few again.

So the vision of this repository is simple — **knowledge sharing**; and one step further, the **"knowledge commons" (知识共产)** we want to promote:

- **Knowledge belongs to everyone.** It should not be tiered by birth, school, or the thickness of one's wallet — a student in the mountains and a researcher in a top lab deserve equal access to the same concept.
- **Knowledge should be copyable, portable, and shareable.** The best way to preserve knowledge is to give it countless copies, living in the hands of everyone willing to keep it.
- **The value of knowledge lies in flow, not in being fenced off for profit.** A concept lives when more people understand it, use it, and explain it to the next person.
- **Everyone can be a co-creator and maintainer of knowledge.** Experts, publishers, and platforms should not be the only ones allowed to organize and spread it.

Anna's Archive tried to **keep** existing books alive; we try to **make** confusing concepts **clear** — and to make those explanations **legal, open, and freely copyable**: every experiment is a single HTML file under the CC BY-NC 4.0 licence (attribution, non-commercial), opens with a double-click, works offline, and can be sent to a classmate, pasted into a group chat, or dropped into a lecture slide. No sign-up, no fees — and it cannot vanish because some website is shut down, because it is already in the hands of everyone who has opened it.

> **Knowledge should not be locked away. Every person who understands adds a person who owns it.**

---

## How to use

### Try it online

**<https://goolw374-arch.github.io/html-concept-labs/>**

Open the homepage and pick any experiment card. The footers of the five micro experiments link straight to the next stop.

### Run locally

- **Locally**: double-click any `.html` file. The five convexity experiments and the lite gradient demo work fully offline; the two lab suites load three.js 0.160.0 (jsDelivr) and Noto fonts (miaoda CDN) from the internet, and will ask you to refresh and retry if the network is unreachable.

---

## What's inside & repository layout

Currently there is one theme — **convex optimization** — with **8 interactive experiments**: a 5-stop micro series on convexity (convex sets → convex functions → 3-D epigraphs → sublevel sets → properties of convex sets), 2 2-D/3-D lab suites (Geometry Lab, Gradient Descent Lab), and a zero-dependency "lite" gradient-iteration demo.

**The full list, usage notes, and recommended learning path live in the theme folder** — go take a look:

- [**convex-optimization/**](./convex-optimization/) — the theme folder (GitHub renders its README automatically)
- [Convex Optimization in detail · convex-optimization/README.md](./convex-optimization/README.md)

### Repository layout

```
html-concept-labs/
├── index.html                        Landing page (GitHub Pages entry, cards link to all experiments)
├── README.md                         This guide (Chinese main version)
├── README.en.md / README.ja.md / README.de.md / README.fr.md   Translations (summary)
├── LICENSE                           CC BY-NC 4.0 licence
├── .nojekyll                         Skip Jekyll build, serve static files as-is
├── assets/
│   ├── demo.gif                      Hero demo animation for README / homepage
│   ├── demo.en.gif                   English hero demo used by README.en.md
│   ├── annas-archive-farewell.jpg    Anna's Archive farewell notice screenshot (vision section)
│   ├── zlibrary-tribute.jpg          Z-Library memorial banner for Anna's Archive (vision section)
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

**Convention**: one folder in the root = one theme (`convex-optimization/` today; `physics/`, `computer-science/`, … tomorrow). A theme may contain sub-folders for a series; its detailed listing lives in its own `README.md` (see [`convex-optimization/README.md`](./convex-optimization/README.md)). **Adding a theme needs no configuration change** — after a push, GitHub Pages publishes automatically; just add an entry in `index.html` and the root README, and complete the theme's `README.md`.

---

## Contribute

> This is **open and collaborative**: the existing experiments are not the end point, and the repository does not belong to the founder alone. If you can explain a concept more clearly, design a better interaction, or fix a typo — **even a single idea or typo report counts**.

### How you can help

| Way to help | Best for | How |
|---|---|---|
| **Suggest a concept** | Anyone | Open an [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) and say in one or two sentences: "which concept + why it's confusing now + how it could move" |
| **Report errors or suggest improvements** | Anyone who has studied the course | Wrong formula, wrong conclusion, laggy interaction, unusable on mobile — open an Issue or send a PR directly |
| **Improve existing experiments** | Front-end / design / teachers | Interaction feel, visuals, accessibility, performance, offline support, more presets and counterexamples, extra derivations… |
| **Contribute a new experiment** | Everyone | Follow the four steps below and submit a single HTML file; be the first evangelist of a field |
| **Spread it and teach with it** | Teachers / TAs / students | Use it in class, for revision, or when studying together — and tell us which concept still didn't click |

**Don't write code? No problem at all.** Explaining a concept clearly, finding a counterexample, pointing out a mistake, or translating a document are all real contributions.

### Keep improving: existing experiments are open to changes

The 8 existing experiments still have plenty of room to grow — feel free to claim a task:

- **Teaching**: more presets and counterexamples; "Try it / Think about it" prompts; intuitive explanations of theorems
- **Experience**: mobile touch, keyboard operation and ARIA accessibility, dark mode, low-end performance, classroom projection mode
- **Engineering**: dependency updates, smaller file size, offline fallbacks for optional CDN dependencies, clearer code comments
- **Sharing**: shareable links for the current state, export to image or GIF, multilingual UI

> Small changes: just open a PR. Large changes (refactors, switching libraries, restructuring folders): open an Issue first so we can talk it through and avoid duplicated work.

### Contributing a new experiment: four steps

1. **Fork** this repository and clone it locally;
2. **Create a folder**: make a new theme folder in the repository root, named in lowercase English with hyphens (e.g. `thermodynamics/`, `game-theory/`, `linear-algebra/`); file names should be readable (in Chinese for the current site), with number prefixes for series like `01-极限与连续.html`. Also add a `README.md` inside that folder as the theme's detailed guide — see [`convex-optimization/README.md`](./convex-optimization/README.md) for the format;
3. **Write the experiment + register it**: put a single HTML file (CSS / JS inline) into the folder, add a card to the root `index.html`, and add a row to the folder's `README.md` (the root README's "What's inside" is only a brief index; when adding a new theme, add one overview sentence and a link there);
4. **Open a PR**: a title like `feat(physics): interactive Fourier transform demo` works well; describe the concept, how to interact with it, and screenshots (a GIF is even better).

**Not familiar with Git?** You can also paste the HTML file or a cloud-drive link into an [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new); the maintainer will merge it and credit your name.

### Submission checklist (self-check before submitting)

- [ ] **Single file**: double-click the `.html` and it opens; CSS / JS all inline
- [ ] **Zero dependency first**: no external libraries; if a CDN is really needed, only jsDelivr, and say so in the README
- [ ] **Hands-on**: at least one drag / slider / click interaction with instant feedback
- [ ] **Correct**: accurate concept statement, with definition, diagram, and one or two counterexamples or special cases
- [ ] **10-second onboarding**: obvious what to do as soon as it opens; add one "Try this" and one "Think about it"
- [ ] **Mobile-friendly**: responsive layout, touch operable
- [ ] **Readable interface**: clear typography, standard math notation
- [ ] **Works offline**: opens over `file://` without errors (no fetch of local files)
- [ ] **Clean and compliant**: no personal or account data, no unauthorized copyrighted material
- [ ] **Clear PR description**: state the concept, the interaction, and attach a screenshot if possible

### Who maintains this

- Founded and currently maintained by **[@goolw374-arch](https://github.com/goolw374-arch)**.
- **Contact the founder**: email [3201344892@qq.com](mailto:3201344892@qq.com) · QQ **3201344892** (please mention "Concept Labs" when adding). Cooperation, suggestions, ideas — or just a chat about a concept — are all welcome.
- **More maintainers welcome**: if you keep contributing to a field, volunteer as co-maintainer for that theme in an Issue; the contributor of a new theme is its first maintainer by default.

---

## Concept wishlist (any field is welcome)

> The list below is only a starting point, **not a boundary** — your major, your hobby, and that course that is tormenting you all count. Claim or extend anything in an Issue.

| Field | Concepts to make interactive (examples) |
|---|---|
| **Mathematics** | ε–δ limits and continuity, mean value theorem, Taylor expansion, Fourier series, eigenvectors and linear transformations, probability distributions, Bayes' theorem, condition numbers, duality, KKT conditions, Lagrange multipliers |
| **Physics** | Simple harmonic motion, wave superposition and interference, Doppler effect, Lorentz transformation, moment of inertia, electromagnetic induction, thermodynamic cycles, double-slit interference |
| **Chemistry** | Le Chatelier's principle, titration curves, atomic orbitals and energy levels, molecular geometry, reaction rates and activation energy |
| **Biology / Medicine** | Population growth (Logistic / Lotka–Volterra), Mendelian segregation, enzyme kinetics, SIR model, action potentials, blood pressure and cardiac output |
| **Computer Science** | Sorting and searching, hash tables, recursion and stacks, graph traversal, dynamic programming, SGD / Momentum / Adam, backpropagation, bias–variance tradeoff, information entropy, regularization |
| **Economics / Finance** | Supply–demand equilibrium, compounding and discounting, option payoff diagrams, prisoner's dilemma, auction mechanisms, marginal utility, portfolio frontier |
| **Engineering / Signals** | PID control, sampling and aliasing, modulation and demodulation, feedback and stability, beam bending, digital filters |
| **Humanities / Social Sciences / Arts** | Logical fallacies, how charts mislead, semantic spaces, musical tuning and frequency ratios, perspective projection, color mixing, Nash equilibrium |

(Your field isn't on the list? Perfect — open an Issue and add it; that's how it officially opens.)

---


## FAQ

**Q: I don't know front-end development — I only have an idea. What can I do?**
A: Open an Issue and describe it. Many great experiments began as "I want to see what happens when A is dragged onto B".

**Q: Do I have to use three.js / Canvas?**
A: No. SVG, CSS animation, and plain DOM are all fine — **zero dependency first**; use three.js (via jsDelivr) only when you need 3-D.

**Q: Can I bring in a demo I saw online?**
A: Please confirm the original author allows reposting and modification, and credit the source and author; linking to the original is also fine.

**Q: Are the conclusions in the experiments always right?**
A: We proofread carefully, but anyone is welcome to correct us — that is what collaboration is for. Please open an Issue if you spot an error.

**Q: Will there be experiments from other fields?**
A: Yes — as long as someone makes them. **That someone can be you.**

**Q: Can I use it in class, in a club, or on my blog?**
A: Welcome! This project is under the [CC BY-NC 4.0 licence](LICENSE): free to use, share, modify and redistribute for study, teaching and other non-commercial purposes (no commercial use or resale) — just keep the copyright and licence notice and credit the source.

---

## License

This project is licensed under the [CC BY-NC 4.0 licence](LICENSE): you may freely use, copy, modify and redistribute it for non-commercial purposes such as personal study, teaching and research, as long as you keep the copyright and licence notice, give appropriate credit and link back to this repository. You may not use this project or any derivative work for commercial purposes, and you may not sell it.

---

## Contributors and acknowledgements

- **The 8 convex-optimization experiments**: from the founder's personal exam revision materials, byte-for-byte identical to the originals (SHA-256 verified), unmodified.
- **Everyone who joins via Issue / PR**: your name goes here — and you are welcome to leave your GitHub nickname and the concept you want to show in your PR.

> If you understood a concept here — hit **Star ⭐**, and share the repository with a classmate who is being tortured by some concept;
> or turn the "hardest concept to explain" in your heart into the next demo.
> **Let more concepts be seen, touched, and remembered.**