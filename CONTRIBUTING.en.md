# Contribute

> This is **open and collaborative**: the existing experiments are not the end point, and the repository does not belong to the founder alone. If you can explain a concept more clearly, design a better interaction, or fix a typo — **even a single idea or typo report counts**.

## How you can help

| Way to help | Best for | How |
|---|---|---|
| **Suggest a concept** | Anyone | Open an [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) and say in one or two sentences: "which concept + why it's confusing now + how it could move" |
| **Report errors or suggest improvements** | Anyone who has studied the course | Wrong formula, wrong conclusion, laggy interaction, unusable on mobile — open an Issue or send a PR directly |
| **Improve existing experiments** | Front-end / design / teachers | Interaction feel, visuals, accessibility, performance, offline support, more presets and counterexamples, extra derivations… |
| **Contribute a new experiment** | Everyone | Follow the four steps below and submit a single HTML file; be the first evangelist of a field |
| **Spread it and teach with it** | Teachers / TAs / students | Use it in class, for revision, or when studying together — and tell us which concept still didn't click |

**Don't write code? No problem at all.** Explaining a concept clearly, finding a counterexample, pointing out a mistake, or translating a document are all real contributions.

## Keep improving: existing experiments are open to changes

The 8 existing experiments still have plenty of room to grow — feel free to claim a task:

- **Teaching**: more presets and counterexamples; "Try it / Think about it" prompts; intuitive explanations of theorems
- **Experience**: mobile touch, keyboard operation and ARIA accessibility, dark mode, low-end performance, classroom projection mode
- **Engineering**: dependency updates, smaller file size, offline fallbacks for optional CDN dependencies, clearer code comments
- **Sharing**: shareable links for the current state, export to image or GIF, multilingual UI

> Small changes: just open a PR. Large changes (refactors, switching libraries, restructuring folders): open an Issue first so we can talk it through and avoid duplicated work.

## Contributing a new experiment: four steps

1. **Fork** this repository and clone it locally;
2. **Create a folder**: make a new theme folder in the repository root, named in lowercase English with hyphens (e.g. `thermodynamics/`, `game-theory/`, `linear-algebra/`); file names should be readable (in Chinese for the current site), with number prefixes for series like `01-极限与连续.html`. Also add a `README.md` inside that folder as the theme's detailed guide — see [`convex-optimization/README.md`](./convex-optimization/README.md) for the format;
3. **Write the experiment + register it**: put a single HTML file (CSS / JS inline) into the folder, add a card to the root `index.html`, and add a row to the folder's `README.md` (the root README's "What's inside" is only a brief index; when adding a new theme, add one overview sentence and a link there);
4. **Open a PR**: a title like `feat(physics): interactive Fourier transform demo` works well; describe the concept, how to interact with it, and screenshots (a GIF is even better).

**Not familiar with Git?** You can also paste the HTML file or a cloud-drive link into an [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new); the maintainer will merge it and credit your name.

<a id="checklist"></a>

## Submission checklist (self-check before submitting)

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

## Who maintains this

- Founded and currently maintained by **[@goolw374-arch](https://github.com/goolw374-arch)**.
- **Contact the founder**: email [3201344892@qq.com](mailto:3201344892@qq.com) · QQ **3201344892** (please mention "Concept Labs" when adding). Cooperation, suggestions, ideas — or just a chat about a concept — are all welcome.
- **More maintainers welcome**: if you keep contributing to a field, volunteer as co-maintainer for that theme in an Issue; the contributor of a new theme is its first maintainer by default.

---

<a id="credits"></a>

# Contributors and acknowledgements

- **The 8 convex-optimization experiments**: from the founder's personal exam revision materials, byte-for-byte identical to the originals (SHA-256 verified), unmodified.
- **Everyone who joins via Issue / PR**: your name goes here — and you are welcome to leave your GitHub nickname and the concept you want to show in your PR.

> If you understood a concept here — hit **Star ⭐**, and share the repository with a classmate who is being tortured by some concept;
> or turn the "hardest concept to explain" in your heart into the next demo.
> **Let more concepts be seen, touched, and remembered.**

---

[← Back to README](README.en.md)
