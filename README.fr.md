# HTML Concept Labs

**Mettre les concepts abstraits dans le navigateur — et les manipuler soi-même.**

**简体中文** · [English](README.en.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

[![Essayer en ligne](https://img.shields.io/badge/GitHub%20Pages-online-2058cf?style=flat-square)](https://goolw374-arch.github.io/html-concept-labs/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-00806f?style=flat-square)](CONTRIBUTING.fr.md)
[![Any Field](https://img.shields.io/badge/concepts-any%20field-e0561a?style=flat-square)](docs/fr/wishlist.md)
[![Single File](https://img.shields.io/badge/single--file-HTML-2b4668?style=flat-square)](CONTRIBUTING.fr.md#checklist)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-00806f?style=flat-square)](LICENSE)
[![Any Discipline](https://img.shields.io/badge/disciplines-all%20welcome-7c3aed?style=flat-square)](docs/fr/wishlist.md)

[Essayer en ligne](https://goolw374-arch.github.io/html-concept-labs/) · [Notre vision](#notre-vision) · [Utilisation](#utilisation) · [Pour aller plus loin](#more)

> **En une phrase :** une collection ouverte de **démos interactives de concepts, pour toutes et tous** — chaque idée « difficile à saisir par le texte seul » mérite une démo HTML que l'on peut tirer et faire tourner soi-même.
>
> On y trouve aujourd'hui **8 expériences d'optimisation convexe**, mais ce n'est **pas réservé à l'optimisation convexe**. Maths, physique, chimie, biologie, médecine, informatique, économie, ingénierie, psychologie, linguistique, art… les concepts de **tous les domaines** sont bienvenus, et vous êtes invité·e à participer à leur maintenance et à leur amélioration.

![Démo d'HTML Concept Labs : on fait glisser les points A et B pour voir si le segment reste dans l'ensemble ; un clic sur « cercle » montre aussitôt un contre-exemple](assets/demo.gif)

---

## Notre vision

Le 16 décembre 2026, **Anna's Archive** — à un pas de devenir « la plus grande bibliothèque véritablement ouverte de l'histoire humaine » — a annoncé sa fin : après une série d'injonctions et de jugements, l'équipe ne pouvait plus accéder même à ses propres serveurs et n'a laissé qu'une lettre d'adieu sur sa page d'accueil. Elle avait offert un refuge à d'innombrables étudiants fauchés, chercheurs et livres épuisés — et elle est devenue inaccessible en une nuit.

<figure>
  <img src="assets/annas-archive-farewell.jpg" alt="Capture d'écran de la lettre d'adieu sur la page d'accueil d'Anna's Archive (traduction chinoise) : The end of Anna's Archive" width="380">
  <figcaption>La lettre d'adieu qu'Anna's Archive a laissée sur sa page d'accueil (16 décembre 2026 ; traduction chinoise)</figcaption>
</figure>

<figure>
  <img src="assets/zlibrary-tribute.jpg" alt="Bannière commémorative sur la page d'accueil de Z-Library : Anna never dies, anyone can be Anna." width="340">
  <figcaption>La bannière que Z-Library a affichée sur sa page d'accueil en hommage à Anna's Archive : « Anna never dies, anyone can be Anna. » (décembre 2026)</figcaption>
</figure>

Cette fin rend triste et lucide à la fois : **dès que le savoir est enfermé derrière un paywall, un abonnement ou les serveurs d'une entreprise, il n'appartient plus vraiment à celles et ceux qui en ont besoin.** Le « pouvoir lire » que nous tenons pour acquis repose sur d'innombrables gestes de bonne volonté et sur des licences ouvertes ; qu'on les retire, et le savoir redevient le privilège de quelques-uns.

La vision de ce dépôt est donc simple — **le partage des savoirs** ; et un pas plus loin, les **communs du savoir (知识共产, Knowledge Commons)** que nous voulons promouvoir :

- **Le savoir appartient à toutes et tous.** Il ne doit pas être hiérarchisé selon l'origine, l'école ou l'épaisseur du portefeuille — un élève de la montagne et un chercheur d'un grand laboratoire méritent un égal accès au même concept.
- **Le savoir doit être copiable, emportable, transmissible.** Le meilleur moyen de le préserver est de lui donner d'innombrables copies, vivant entre les mains de toutes les personnes qui veulent bien le garder.
- **La valeur du savoir réside dans sa circulation, pas dans son enclos payant.** Un concept prend vie quand plus de gens le comprennent, l'utilisent et l'expliquent à la personne suivante.
- **Chacune et chacun peut être cocréateur et gardien du savoir.** Experts, éditeurs ou plateformes ne sont pas les seuls habilités à organiser et diffuser le savoir.

Anna's Archive voulait **conserver** les livres existants ; nous voulons **rendre clairs** les concepts difficiles — et rendre ces explications **légales, ouvertes et librement copiables** : chaque expérience est un fichier HTML unique sous licence CC BY-NC 4.0 (attribution, non commercial), s'ouvre d'un double-clic, fonctionne hors ligne, et peut être envoyé à un camarade, collé dans une discussion de groupe ou glissé dans une diapositive. Sans inscription, sans frais — et elle ne peut pas disparaître parce qu'un site a été fermé, car elle est déjà entre les mains de toutes celles et tous ceux qui l'ont ouverte.

> **Le savoir ne doit pas être verrouillé. Chaque personne qui le comprend en est une de plus à le posséder.**

---

## Utilisation

### Essayer en ligne

**<https://goolw374-arch.github.io/html-concept-labs/>**

Ouvrez la page d'accueil et entrez par une carte d'expérience. Le pied de page des cinq micro-expériences sur la convexité permet d'enchaîner directement sur la suivante.

### En local

- **En local** : double-cliquer sur n'importe quel `.html`. Les cinq expériences sur la convexité et la version allégée de l'itération du gradient fonctionnent entièrement hors ligne ; les deux laboratoires chargent three.js 0.160.0 (jsDelivr) et les polices Noto (CDN miaoda) depuis Internet, et la page invite à recharger si le réseau est indisponible.

---

<a id="more"></a>

## Pour aller plus loin

- 📖 **[Présentation](docs/fr/about.md)** — pourquoi ce projet existe : quatre questions sans « image en tête » et trois convictions
- 📂 **[Contenu actuel et structure du dépôt](docs/fr/layout.md)** — les 8 expériences d'optimisation convexe, le dossier du thème et toute l'arborescence
- 🤝 **[Contribuer](CONTRIBUTING.fr.md)** — comment participer, les quatre étapes, les critères de sélection (auto-contrôle), qui maintient le projet
- 💡 **[Liste de souhaits de concepts](docs/fr/wishlist.md)** — tous les domaines sont bienvenus
- ❓ **[FAQ](docs/fr/faq.md)**
- 📜 **[Licence](docs/fr/license.md)** — CC BY-NC 4.0 (attribution, non commercial)
- 🙏 **[Contributeurs et remerciements](CONTRIBUTING.fr.md#credits)**
