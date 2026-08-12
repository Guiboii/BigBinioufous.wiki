# Contribuer à BigBinioufous

> Section [[Developpeurs/Structure-du-projet|Développeurs]].

## Installation

Voir [[Developpeurs/Stack-et-Installation]] pour l'installation complète (PHP, Node, base de données).

## Conventions

- Style de code : PHP-CS-Fixer (`@Symfony`), Twig-CS-Fixer, ESLint/Prettier. `make lint` pour vérifier, `make lint-fix` pour corriger automatiquement.
- Commits : messages courts en français, à l'impératif, préfixés d'un [gitmoji](https://gitmoji.dev/) :

  | Emoji | Usage |
  |---|---|
  | ✨ | feature |
  | 🐛 | fix |
  | 🔒️ | sécurité |
  | 👷 | CI/build |
  | 📝 | doc |
  | ♻️ | refacto |
  | 🎨 | style |
  | ✅ | tests |
  | 🔧 | config |
  | ⬆️ | mise à jour de dépendance |
  | 🔥 | suppression de code/fichier |

  `🚧` (work in progress) peut se **combiner** avec l'emoji principal (`🚧✨`, `🚧🐛`...) plutôt que le remplacer, quand un commit apporte un vrai fix/feature mais que l'ensemble n'est pas encore considéré fini/validé.

  Un template de commit est configuré localement (`.gitmessage`), affiché automatiquement à chaque `git commit`.

- Roadmap et priorités : voir [[Developpeurs/Roadmap]].
- Branches : `main_2026` sert de branche principale de travail (pas de droits de push direct sur `master` pour tou·te·s les contributeur·rice·s) ; la CI cible `main_2026` **et** `master`.

## Contributeurs

- **Guillaume Hamet** ([@Guiboii](https://github.com/Guiboii)) : développement initial (backend Symfony, frontend, mise en place du projet)
- **Marine Gonnord** ([@MarineG404](https://github.com/MarineG404)) : remise à niveau 2026 (CI/CD, migration dépendances, nettoyage, nouvelles fonctionnalités)
- **Fabien Soudière** : début du projet, modèles 3D (mascotte, décors) sous `assets/mascotte/`, `assets/story/`, `assets/schedule/`, `assets/music/`.
