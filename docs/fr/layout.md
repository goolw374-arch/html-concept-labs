# Contenu actuel et structure du dépôt

Un seul thème pour l'instant — **l'optimisation convexe** — avec **8 expériences interactives** : une micro-série de 5 étapes sur la convexité (ensembles convexes → fonctions convexes → épigraphes 3D → ensembles de sous-niveau → propriétés des ensembles convexes), 2 laboratoires 2D/3D (laboratoire de géométrie, laboratoire de descente de gradient) et une démo « allégée » de l'itération du gradient, sans aucune dépendance.

**La liste complète, les modes d'emploi et le parcours d'apprentissage recommandé sont dans le dossier du thème** — allez y jeter un œil :

- [**convex-optimization/**](../../convex-optimization/) — le dossier du thème (GitHub affiche automatiquement son README)
- [L'optimisation convexe en détail · convex-optimization/README.md](../../convex-optimization/README.md)

## Structure du dépôt

```
html-concept-labs/
├── index.html                        Page d'accueil (point d'entrée GitHub Pages, cartes vers toutes les expériences)
├── README.md                         Ce guide (version principale en chinois)
├── README.en.md / README.ja.md / README.de.md / README.fr.md   Traductions (résumé)
├── LICENSE                           Licence CC BY-NC 4.0
├── CONTRIBUTING.md                   Guide de contribution (version principale en chinois)
├── CONTRIBUTING.en.md / .ja.md / .de.md / .fr.md   Traductions du guide de contribution
├── docs/                             Docs complémentaires par langue : présentation · vision · structure · liste de souhaits · FAQ · licence
├── .nojekyll                         Sauter la compilation Jekyll, servir les fichiers statiques tels quels
├── assets/
│   ├── demo.gif                      Animation de démo pour le README / la page d'accueil
│   ├── annas-archive-farewell.jpg    Capture de la lettre d'adieu d'Anna's Archive (section vision)
│   ├── zlibrary-tribute.jpg          Bannière de Z-Library en hommage à Anna's Archive (section vision)
│   ├── anna-never-dies.jpg         Illustration de la vision dans le README : Anna's Archive « Anna never dies, anyone can be Anna. »
│   └── social-preview.png            Image de partage (1280×640)
├── .github/
│   ├── ISSUE_TEMPLATE/               Formulaires d'Issue : idée de concept / correction / nouvelle expérience
│   └── PULL_REQUEST_TEMPLATE.md      Liste d'auto-contrôle pour les PR
└── convex-optimization/              Thème : optimisation convexe
    ├── README.md                     Description du thème et liste détaillée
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

**Convention** : un dossier à la racine = un thème (`convex-optimization/` aujourd'hui ; `physics/`, `computer-science/`… demain). Un thème peut contenir des sous-dossiers pour une série ; sa liste détaillée vit dans son propre `README.md` (voir [`convex-optimization/README.md`](../../convex-optimization/README.md)). **Ajouter un thème ne demande aucune configuration** : après le push, GitHub Pages publie automatiquement ; il suffit d'ajouter une entrée dans `index.html` et dans le README racine, et de compléter le `README.md` du dossier du thème.


---

[← Retour au README](../../README.fr.md)
