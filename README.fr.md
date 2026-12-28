# Steer - We ship with AI

**Un framework de product engineering pour construire des produits avec l'IA, sans perdre de vue le besoin et la valeur pour l'utilisateur.**

[🇬🇧 English version](README.md)

![Framework Steer](assets/Steer_FR.png)

> L'IA sait construire. Mais qui écoute l'utilisateur, décide et en porte la responsabilité ? **Nous.**

---

## Pourquoi Steer ?

Les agents IA écrivent du code plus vite que jamais. Construire n'est plus le goulot d'étranglement. Le plus dur, c'est de construire **la bonne chose**.

Steer garde l'humain aux commandes. L'IA a le moteur, nous tenons le cap.

Il s'appuie sur deux approches éprouvées :

- **Lean Startup** : partir du problème, tester des hypothèses, apprendre vite.
- **Spec-Driven Development (SDD)** : écrire la spec avant le code, et laisser la spec guider les agents IA.

## Les 5 blocs

| Bloc | Question | Ce qu'on fait |
|---|---|---|
| **What** | Quel problème, pour qui ? | Définir le problème utilisateur et la valeur à créer. |
| **How** | Comment le résoudre ? | Écrire la spec avant la moindre ligne de code. |
| **Build** | On construit. | Construire avec des agents IA, guidés par la spec. |
| **Evaluation** | Est-ce que ça marche vraiment ? | Mesurer par rapport à la spec et à la valeur pour l'utilisateur. |
| **Ship** | Qu'a-t-on appris ? | Livrer, apprendre de l'usage réel et continuer à découvrir (continuous discovery). |

Steer est une boucle, pas une ligne droite. Selon ce qu'on apprend, on revient au **Build**, au **How** ou au **What**.

## Pour commencer

1. Lis l'article [Introducing Steer](https://sethlawson.fr/2026/12/03/introducing-steer-we-ship-together-with-ai/).
2. Commence ta prochaine fonctionnalité par le **What** : écris le problème et pour qui il se pose, avant d'ouvrir ton éditeur.
3. Écris la spec (**How**), puis donne-la à ton agent IA (**Build**).
4. Évalue, livre, apprends, recommence.

## L'utiliser avec Claude Code

Steer est un plugin pour [Claude Code](https://code.claude.com/docs/fr/overview). Tu l'installes une seule fois, au choix dans le terminal ou dans VS Code : il est ensuite disponible dans les deux.

### Dans le terminal

1. Ouvre un terminal dans le dossier de ton projet et lance Claude Code :

   ```
   claude
   ```

2. Installe Steer (la première fois seulement) :

   ```
   /plugin install steer --marketplace SethLawson07/steer
   ```

3. Lance-le avec ton idée :

   ```
   /steer:go <ton idée>
   ```

### Dans VS Code

1. Installe l'extension **Claude Code**, ouvre ton projet, puis clique sur l'icône Claude en haut à droite de l'éditeur.
2. Tape `/plugins`. Dans l'onglet **Marketplaces**, ajoute `SethLawson07/steer`, puis installe **steer** dans l'onglet **Plugins**.
3. Tape `/steer:go <ton idée>` dans la zone de message.

### Et ensuite ?

Steer te pose quelques questions sur le problème, puis s'arrête pour te demander ton accord. Réponds dans la conversation, avec tes mots : « ok », « change ceci », « on abandonne ». Pour reprendre plus tard, tape `/steer:go` tout seul.

Idées pour tester :

```
/steer:go je paie des abonnements que je n'utilise plus
```

```
/steer:go nos clients posent toujours les mêmes questions au support
```

### Mettre à jour

Dans un terminal, depuis le dossier de ton projet, puis relance Claude Code :

```
claude plugin marketplace update steer
claude plugin update steer@steer
```

Le terminal et VS Code partagent le plugin : une seule mise à jour suffit.

Tes fichiers de suivi restent en place. S'ils viennent de la version 0.2.0 (dossier `.claude/steer/`), `/steer:go` les copie tout seul dans `.steer/`, sans toucher à l'ancien dossier.

### Comment ça marche

Six agents se partagent le travail : l'un propose la solution, un autre écrit les tests fonctionnels avant le code, un autre code en TDD, puis d'autres relisent, vérifient la sécurité si c'est sensible, et essaient le résultat. Le code ajouté ou modifié vise 100 % de couverture.

Si ta demande est trop grande, comme une appli entière, Steer la découpe en petites fonctionnalités et garde la suite dans `.steer/backlog.md`.

**Tu décides** au What, au How et à l'Évaluation : rien n'avance sans ton accord. Chaque fonctionnalité garde ses décisions dans `.steer/01_<nom>.md`, et `/steer:go` seul montre où en est chaque fonctionnalité et reprend là où tu en étais.

Livrer ne suffit pas : après le Ship, `/steer:go` revient te demander ce que l'usage réel a montré. Une fonctionnalité n'est terminée qu'une fois sa valeur vérifiée, ou close sans mesure si tu le décides.

**En équipe :** chaque dev a sa fonctionnalité et sa branche. Évitez de travailler à plusieurs sur la même fonctionnalité en même temps : la relecture entre collègues se fait sur la pull request.

Ces validations sont des consignes données à l'agent, pas un verrou technique : garde ta branche principale protégée.

## Contribuer

Steer est un framework qui évolue. Les retours, cas d'usage et idées sont les bienvenus : ouvre une issue ou une pull request.

## Auteur

Créé par **Seth Lawson** · [sethlawson.fr](https://sethlawson.fr)

## Licence

[![CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.fr)

Steer est sous licence [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).

Tu peux le partager et l'adapter, y compris pour un usage commercial, à condition de citer l'auteur :

> Steer, par Seth Lawson - https://sethlawson.fr
