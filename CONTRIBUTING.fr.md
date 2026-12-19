# Contribuer

> Ici, on **construit ouvertement, ensemble** : les expériences existantes ne sont pas un point d'arrivée, et le dépôt n'appartient pas qu'à son fondateur. Si vous pouvez expliquer un concept plus clairement, concevoir une meilleure interaction ou corriger une coquille — **une simple idée ou un simple signalement compte déjà**.

## Comment participer

| Façon de participer | Pour qui | Comment |
|---|---|---|
| **Proposer une idée de concept** | Tout le monde | Ouvrir une [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) et écrire en une ou deux phrases : « quel concept + pourquoi il est difficile maintenant + comment il pourrait bouger » |
| **Signaler erreurs et suggestions** | Toute personne ayant étudié le cours | Formule fausse, conclusion erronée, interaction saccadée, inutilisable sur mobile — ouvrez une Issue ou envoyez directement une PR |
| **Améliorer les expériences existantes** | Front-end / design / enseignant·e | Ressenti de l'interaction, visuels, accessibilité, performances, hors ligne, davantage de préréglages et de contre-exemples, démonstrations supplémentaires… |
| **Contribuer une nouvelle expérience** | Tout le monde | Suivre les quatre étapes ci-dessous pour soumettre un fichier HTML unique et devenir le premier ambassadeur d'un domaine |
| **Faire circuler et enseigner** | Enseignant·e / moniteur·trice / étudiant·e | L'utiliser en cours, pour réviser ou partager, et nous dire « quel concept n'est pas passé » |

**Vous ne codez pas ? Aucun problème.** Expliquer clairement un concept, trouver un contre-exemple, signaler une erreur, traduire une notice : tout cela est une vraie contribution.

## Améliorer en continu — les expériences existantes sont ouvertes aux modifications

Les 8 expériences actuelles ont encore beaucoup de marge — n'hésitez pas à vous porter volontaire :

- **Pédagogie** : plus de préréglages et de contre-exemples ; des phrases « Essaie / Réfléchis » ; des explications intuitives des théorèmes
- **Expérience** : tactile sur mobile, clavier et ARIA, mode sombre, performances sur appareils modestes, mode projection en classe
- **Ingénierie** : mises à jour des dépendances, réduction de la taille, repli hors ligne pour les dépendances CDN optionnelles, commentaires de code plus clairs
- **Partage** : liens partageables de l'état courant, export en image ou GIF, interface multilingue

> Petites modifications : une PR directement. Grosses modifications (refonte, changement de bibliothèque, réorganisation des dossiers) : ouvrez d'abord une Issue pour en parler et éviter les doublons.

## Proposer une nouvelle expérience

1. **Forker** ce dépôt et le cloner en local ;
2. **Créer un dossier** : un dossier de thème à la racine, nommé en anglais minuscule avec des tirets (ex. `thermodynamics/`, `game-theory/`, `linear-algebra/`) ; les noms de fichiers restent lisibles, avec préfixe numéroté pour les séries comme `01-极限与连续.html`. Ajoutez aussi dans ce dossier un `README.md` décrivant le thème en détail — voir le format dans [`convex-optimization/README.md`](./convex-optimization/README.md) ;
3. **Écrire l'expérience + l'enregistrer** : déposez un fichier HTML unique (CSS / JS en ligne), ajoutez une carte dans `index.html` à la racine et une ligne dans le `README.md` du dossier du thème (le « Contenu actuel » du README racine n'est qu'un index bref ; pour un nouveau thème, ajoutez-y un résumé en une phrase et un lien) ;
4. **Ouvrir une PR** : un titre comme `feat(physique) : démo interactive de la transformée de Fourier` convient bien ; décrivez le concept, l'interaction et joignez des captures (un GIF, c'est encore mieux).

**Vous n'êtes pas à l'aise avec Git ?** Vous pouvez aussi coller le fichier HTML ou un lien de stockage dans une [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) ; la personne qui maintient le projet fera la fusion et ajoutera votre nom.

<a id="checklist"></a>

## Critères de sélection (auto-contrôle avant envoi)

- [ ] **Fichier unique** : un double-clic sur le `.html` l'ouvre ; CSS / JS entièrement en ligne
- [ ] **Sans dépendance de préférence** : aucune bibliothèque externe ; si un CDN est vraiment nécessaire, uniquement jsDelivr, et à mentionner dans le README
- [ ] **Manipulable** : au moins une interaction par glisser / curseur / clic, avec retour immédiat
- [ ] **Juste** : énoncé exact du concept, avec définition, schéma et un ou deux contre-exemples ou cas particuliers
- [ ] **Pris en main en 10 secondes** : on voit tout de suite quoi faire ; une phrase « Essaie » et une phrase « Réfléchis »
- [ ] **Utilisable sur mobile** : mise en page adaptative, commandes tactiles
- [ ] **Interface lisible** : typographie soignée, notations mathématiques conformes (interface en chinois)
- [ ] **Fonctionne hors ligne** : s'ouvre en `file://` sans erreur (pas de fetch de fichiers locaux)
- [ ] **Propre et conforme** : aucun donnée personnelle ou de compte, aucun contenu protégé non autorisé
- [ ] **Description de PR claire** : concept, mode d'interaction, capture d'écran si possible

## Qui maintient le projet

- Fondé et actuellement maintenu par **[@goolw374-arch](https://github.com/goolw374-arch)**.
- **Contacter le fondateur** : e-mail [3201344892@qq.com](mailto:3201344892@qq.com) · QQ **3201344892** (merci de mentionner « Concept Labs » lors de l'ajout). Coopération, suggestions, idées — ou simplement une discussion sur un concept — sont les bienvenues.
- **D'autres mainteneurs sont bienvenus** : si vous contribuez régulièrement à un domaine, proposez-vous comme co-mainteneur de ce thème dans une Issue ; la personne qui contribue à un nouveau thème en est d'office le premier mainteneur.

---

<a id="credits"></a>

# Contributeurs et remerciements

- **Les 8 expériences d'optimisation convexe** : issues de fiches de révision personnelles de fin de semestre, identiques octet pour octet aux fichiers d'origine (vérifié par SHA-256), sans modification.
- **Toutes les personnes qui participent via Issue / PR** : leur nom figure ici — n'hésitez pas à laisser dans votre PR votre pseudo GitHub et le concept que vous voulez montrer.

> Si vous avez compris ici un concept — mettez une **Star ⭐** et partagez le dépôt avec un·e camarade que torture un certain concept ;
> ou faites du « concept le plus difficile à expliquer » qui vous tient à cœur la prochaine démo.
> **Pour que davantage de concepts soient vus, touchés et retenus.**

---

[← Retour au README](README.fr.md)
