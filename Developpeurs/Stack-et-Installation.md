# Stack technique & installation

> Section [[Developpeurs/Structure-du-projet|Développeurs]]. Voir aussi [[Developpeurs/Contribuer]] pour les conventions de contribution.

Application web Symfony pour la gestion d'un orchestre/fanfare (les "Binioufous") : inscriptions des membres, validation des adhésions, gestion des rôles (admin, comptable, membre...), gestion des instruments, bibliothèque musicale (morceaux/artistes) et pages vitrines (accueil, histoire, planning).

## Backend

- **PHP** `^8.1` (requis par Symfony 6.3+)
- **Symfony** `7.4.*` LTS (framework-bundle, security-bundle, form, validator, twig, orm-pack, serializer-pack...) : upgradé depuis Symfony 5.4 (via 6.4), routes/entités en attributs PHP natifs
- **Doctrine ORM/DBAL** + **Doctrine Migrations** : persistance des données
- **MySQL** `5.7` (voir `DATABASE_URL` dans `.env`)
- **Symfony Flex** : gestion des recettes de bundles
- Bibliothèques notables : `cocur/slugify` (slugs), `fakerphp/faker` (fixtures)

## Frontend

- **Symfony AssetMapper** (natif, zéro build Node en prod) : remplace Webpack Encore depuis la migration du 2026-08-05. Dépendances JS déclarées dans `importmap.php`, installées via `php bin/console importmap:require`, servies avec URL versionnée (hash) directement par Symfony.
- **jQuery** `~3.6`, **Bootstrap** `^4.6` (+ `popper.js` `^1.16`), versions **épinglées explicitement** : `importmap:require bootstrap` résout par défaut la dernière version (Bootstrap 5, incompatible avec le code existant en syntaxe `data-toggle`/v4)
- **Three.js** `0.128.0`, épinglé aussi : le code utilise des API anciennes (`PlaneBufferGeometry`, `sRGBEncoding`...) supprimées dans les versions récentes. Rendu 3D pour la mascotte et les pages story/schedule (modèles `.gltf`)
- **wavesurfer.js** `6.6.4` (épinglé, chargé en CDN), pas géré par AssetMapper. Même piège que Bootstrap/Three.js : sans version, unpkg résout la dernière release (7.x, réécriture complète en modules ES). Détail dans [[Developpeurs/Notes-Techniques]]
- **Font Awesome** retiré le 2026-08-11, **Remixicon** (icônes navbar + desk/admin). Voir [[Developpeurs/Style-UI]]
- **Google Fonts** : `Bungee` pour la navbar principale ; `VT323` + `IBM Plex Mono` pour le thème terminal rétro de la minisite Histoire, propre à cette page
- Fichiers binaires (`.gltf`, `.mp4`, `.png`) référencés depuis du JS vanilla via `window.BB_ASSETS` (objet injecté dans `base.html.twig`) : AssetMapper ne sert que les URLs hashées exactes, pas les chemins logiques bruts

## Outils / environnement

- **Node.js** `24` (version pinnée dans `.nvmrc`) : utilisé uniquement pour l'outillage de lint (ESLint/Prettier), plus aucun build JS en prod
- **PHP** CLI système compatible `^8.1`
- Gestion de version des deps : `composer.lock`, `package-lock.json` (devDependencies de lint uniquement), `symfony.lock`
- **CI** : GitHub Actions (`.github/workflows/pipeline.yml`), un seul fichier, jobs enchaînés (lint → sécurité → déploiement) : lint PHP/Twig/JS, puis `npm audit` sur push ou `dependency-review-action` sur PR vers `main_2026`/`master`, seuil `high`

## Structure du projet

```
├── assets/                 # Sources JS/CSS/3D par page, servies par AssetMapper
│   ├── login/                # Point d'entrée "join" (login/register)
│   ├── main/                  # Point d'entrée "app" (styles/scripts globaux)
│   ├── mascotte/               # Point d'entrée "index", mascotte 3D (gltf)
│   ├── music/                  # Point d'entrée "music", lecteur wavesurfer
│   ├── schedule/                # Point d'entrée "schedule", planning + assets 3D
│   ├── story/                    # Point d'entrée "story", page histoire + minisite
│   ├── vendor/                    # Dépendances JS téléchargées par importmap:require (gitignoré)
│   └── uploads/                    # Fichiers uploadés (musique...)
│
├── config/
│   ├── packages/            # Config des bundles Symfony (security, doctrine, twig, asset_mapper, mailer...)
│   ├── routes/               # Routes (attributs PHP)
│   ├── bundles.php
│   └── services.yaml
│
├── migrations/ + src/Migrations/   # Migrations Doctrine (schéma BDD)
│
├── public/
│   ├── uploads/               # Fichiers uploadés servis publiquement (musique, photos)
│   └── index.php              # Front controller Symfony
│
├── src/
│   ├── Controller/           # HomeController, LoginController, DeskController, AdminController,
│   │                          # AccountantController, ScheduleController, StoryController, TrackController
│   ├── Entity/                # User, Role, Instrument, Artist, Track, PasswordUpdate
│   ├── Form/                  # Types de formulaires (inscription, profil, édition user, morceaux...)
│   ├── Repository/            # Repositories Doctrine associés à chaque entité
│   ├── DataFixtures/           # Jeux de données de démo (AppFixtures)
│   └── Kernel.php
│
├── templates/                # Vues Twig, une sous-arborescence par section
│   ├── home/ join/ desk/ admin/ accountant/ music/ schedule/ story/
│   ├── base.html.twig         # Layout principal (contient window.BB_ASSETS)
│   └── partials/                # Header, etc.
│
├── tests/                    # Tests PHPUnit
├── translations/
├── composer.json / composer.lock   # Dépendances PHP
├── package.json / package-lock.json # Outillage de lint JS uniquement (npm)
├── importmap.php                   # Dépendances JS AssetMapper (points d'entrée + libs)
├── symfony.lock                    # Recettes Flex installées
└── phpunit.xml.dist
```

Voir aussi [[Developpeurs/Structure-du-projet]] pour l'architecture (modèle de données, sécurité) et les gotchas transverses.

## Installation

```bash
# Dépendances PHP (installe aussi les deps JS via importmap.php, pas besoin de npm pour faire tourner le site)
composer install

# Outillage de lint JS (optionnel, pour contribuer au code JS)
nvm use
npm ci

# Base de données
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load   # jeu de données de démo
```

## Lancer le projet en local

```bash
php -S localhost:8000 -t public
```

Aucune étape de build front nécessaire : AssetMapper sert les assets directement depuis `assets/` en dev. En prod, `php bin/console asset-map:compile` (généralement joué automatiquement par la recette Flex au déploiement).

## Configuration (`.env`)

```
APP_ENV=dev
APP_SECRET=...
DATABASE_URL=mysql://root:root@127.0.0.1:3306/binioufous_4?serverVersion=5.7
```

## Tests

Tests PHPUnit via le pack Symfony `test-pack` :

```bash
php bin/phpunit
```

Aucun test réel actuellement (seulement `tests/bootstrap.php`).

## Conventions de code

PHP (PHP-CS-Fixer, ruleset `@Symfony`), Twig (Twig-CS-Fixer) et JS (ESLint + Prettier), avec un `.editorconfig` commun pour l'indentation (4 espaces PHP/Twig, 2 espaces JS/JSON/YAML). Un `Makefile` unifie les commandes des deux écosystèmes :

```bash
make lint       # vérifie tout (PHP + Twig + JS), sans rien modifier
make lint-fix   # corrige tout automatiquement
```

Commandes détaillées si besoin de cibler un seul outil : `composer cs-php` / `cs-php-fix`, `composer cs-twig` / `cs-twig-fix`, `npm run lint:js` / `lint:js:fix`.
