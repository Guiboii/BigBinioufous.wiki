# Stack technique & installation

> Section [[Developpeurs/Structure-du-projet|Développeurs]]. Voir aussi [[Developpeurs/Contribuer]] pour les conventions de contribution.

Application web Symfony pour la gestion d'un orchestre/fanfare (les "Binioufous") : inscription et validation des adhésions, gestion des rôles, gestion des instruments, bibliothèque musicale (setlist publique + partitions/voix), gestionnaire de fichiers façon Drive (musique, administratif, comptabilité, autre), comptabilité (devis/factures/clients/trésorerie), notes de bureau, planning, covoiturage et pages vitrines (accueil, histoire, planning). Authentification 2FA (TOTP) pour les comptes admin. Interface en français/anglais/breton.

## Backend

- **PHP** `^8.1`
- **Symfony** `7.4.*` LTS (framework-bundle, security-bundle, form, validator, twig, orm-pack, serializer-pack, mailer...) : routes/entités en attributs PHP natifs
- **Doctrine ORM/DBAL** + **Doctrine Migrations** : persistance des données (migrations dans `src/Migrations/`)
- **MySQL** `5.7` en dev (voir `DATABASE_URL` dans `.env`) ; en prod, une version MySQL plus récente convient (voir [[Developpeurs/Deploiement]])
- **scheb/2fa-bundle** + **scheb/2fa-totp** : 2FA par application d'authentification (TOTP), optionnel, réservé aux comptes `ROLE_ADMIN`
- **Symfony Flex** : gestion des recettes de bundles
- Bibliothèques notables : `cocur/slugify` (slugs), `fakerphp/faker` (fixtures)

## Frontend

- **Symfony AssetMapper** (natif, zéro build Node en prod) : remplace Webpack Encore. Dépendances JS déclarées dans `importmap.php`, installées via `php bin/console importmap:require`, servies avec URL versionnée (hash) directement par Symfony.
- **jQuery** `~3.6`, **Bootstrap** `^4.6` (+ `popper.js` `^1.16`), versions **épinglées explicitement** : `importmap:require bootstrap` résout par défaut la dernière version (Bootstrap 5, incompatible avec le code existant en syntaxe `data-toggle`/v4)
- **Three.js** `0.128.0`, épinglé aussi : le code utilise des API anciennes (`PlaneBufferGeometry`, `sRGBEncoding`...) supprimées dans les versions récentes. Rendu 3D pour la mascotte et les pages story/schedule/music (modèles `.gltf`)
- **wavesurfer.js** `6.6.4` (épinglé, chargé en CDN), pas géré par AssetMapper. Même piège que Bootstrap/Three.js : sans version, unpkg résout la dernière release (7.x, réécriture complète en modules ES)
- **EasyMDE** + **CodeMirror** (+ `codemirror-spell-checker`, `marked`, `typo-js`) : éditeur markdown avec correction orthographique pour les notes de bureau et le contenu de la page Histoire
- **Remixicon** (icônes navbar + desk/admin). Voir [[Developpeurs/Style-UI]]
- **Google Fonts** : `Bungee` pour la navbar principale ; `VT323` + `IBM Plex Mono` pour le thème terminal rétro de la minisite Histoire, propre à cette page
- Fichiers binaires (`.gltf`, `.mp4`, `.png`) référencés depuis du JS vanilla via `window.BB_ASSETS` (objet injecté dans `base.html.twig`) : AssetMapper ne sert que les URLs hashées exactes, pas les chemins logiques bruts

## Outils / environnement

- **Node.js** `24` (version pinnée dans `.nvmrc`) : utilisé uniquement pour l'outillage de lint (ESLint/Prettier), aucun build JS en prod
- **PHP** CLI système compatible `^8.1` (testé en `8.4`)
- Gestion de version des deps : `composer.lock`, `package-lock.json` (devDependencies de lint uniquement), `symfony.lock`
- **CI** : GitHub Actions (`.github/workflows/pipeline.yml`), un seul fichier, jobs enchaînés via `needs:` : lint PHP/Twig + i18n et lint JS en parallèle, puis audit des dépendances (`composer audit`, `npm audit`/`dependency-review-action`), puis déploiement SSH sur le VPS (push sur `master` uniquement, voir [[Developpeurs/Deploiement]])

## Structure du projet

```
├── assets/                    # Sources JS/CSS/3D par page, servies par AssetMapper
│   ├── accounting/               # Comptabilité (devis/factures/clients/trésorerie)
│   ├── desk/                      # Gestionnaire de fichiers, notes, admin/story, avatar...
│   ├── login/                      # Point d'entrée "join" (login/register)
│   ├── main/                        # Point d'entrée "app" (styles/scripts globaux, navbars)
│   ├── mascotte/                     # Point d'entrée "index", mascotte 3D (gltf)
│   ├── music/                         # Point d'entrée "music", setlist + lecteur wavesurfer
│   ├── schedule/                       # Point d'entrée "schedule", planning + assets 3D
│   ├── story/                           # Point d'entrée "story", page histoire + minisite
│   └── vendor/                            # Dépendances JS téléchargées par importmap:require (gitignoré)
│
├── config/
│   ├── packages/               # Config des bundles Symfony (security, doctrine, twig, asset_mapper, scheb_two_factor, mailer...)
│   ├── routes/                  # Routes (attributs PHP)
│   └── services.yaml
│
├── src/Migrations/             # Migrations Doctrine (schéma BDD)
│
├── public/
│   ├── uploads/                # Fichiers uploadés servis publiquement (musique, docs, photos ;
│   │                            # .htaccess bloque l'exécution PHP dedans)
│   └── index.php               # Front controller Symfony
│
├── src/
│   ├── Controller/             # HomeController, LoginController, DeskController, AdminController,
│   │                            # MusicController, SetlistController, FolderController,
│   │                            # DocumentController, BulkActionController, AccountingController,
│   │                            # EventController, ScheduleController, StoryController,
│   │                            # StorySectionController, NoteController, TwoFactorController,
│   │                            # ContactController, LocaleController, CarpoolController
│   ├── Entity/                  # User, Role, Instrument, Folder, Document, SetlistItem, Artist,
│   │                             # Event, Note, StorySection, Client, AccountingDocument(Line),
│   │                             # LedgerEntry, PasswordUpdate, CarpoolOffer
│   ├── Security/                 # FolderWriteVoter (droits d'écriture par espace du gestionnaire de fichiers)
│   ├── Form/                      # Types de formulaires
│   ├── Repository/                 # Repositories Doctrine associés à chaque entité
│   ├── DataFixtures/                # Jeux de données de démo (AppFixtures)
│   └── Kernel.php
│
├── templates/                  # Vues Twig, une sous-arborescence par section
├── tests/                      # Tests PHPUnit (voir "Tests" plus bas)
├── translations/                # fr/en/br (br partielle, repli implicite sur fr/en)
├── composer.json / composer.lock    # Dépendances PHP
├── package.json / package-lock.json  # Outillage de lint JS uniquement (npm)
├── importmap.php                     # Dépendances JS AssetMapper (points d'entrée + libs)
└── symfony.lock                      # Recettes Flex installées
```

Voir aussi [[Developpeurs/Structure-du-projet]] pour l'architecture (modèle de données, sécurité, vue par route).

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
php bin/console doctrine:fixtures:load   # jeu de données de démo (Faker)
```

Sur une base locale déjà existante mais dont le schéma a dérivé après un `git pull` (colonne manquante, erreur type `could not find driver`/`column not found`), préférer `php bin/console doctrine:schema:update --dump-sql` puis `--force --complete` : l'outillage `doctrine:migrations` est fragile sur ce projet (voir [[Developpeurs/Roadmap]], dette technique).

## Lancer le projet en local

```bash
php -d upload_max_filesize=200M -d post_max_size=210M -S localhost:8000 -t public
```

Les options `-d` sont nécessaires : le `php.ini` CLI système par défaut limite `upload_max_filesize` à `2M`/`post_max_size` à `8M`, insuffisant pour les fichiers audio/vidéo de l'espace musique (sinon échec silencieux de l'upload, sans page d'erreur claire).

Aucune étape de build front nécessaire : AssetMapper sert les assets directement depuis `assets/` en dev. En prod, `php bin/console asset-map:compile` (voir [[Developpeurs/Deploiement]]).

## Configuration (`.env`)

```
APP_ENV=dev
APP_SECRET=...
DATABASE_URL=mysql://root:root@127.0.0.1:3306/binioufous_4?serverVersion=5.7
```

`MAILER_DSN` n'est volontairement pas déclaré en dev : les emails (notification d'inscription, validation, contact) ne partent pas tant qu'il n'est pas configuré (`config/services.yaml` pose un repli `null://null` pour que l'injection de `MailerInterface` ne fasse pas planter le conteneur).

## Tests

```bash
composer test
```

76 tests fonctionnels/unitaires (`tests/Controller`/`Entity`/`Security`), base SQLite recréée à chaque test, contourne `doctrine:migrations` peu fiable sur ce projet. Nécessite `DATABASE_URL="sqlite:///%kernel.project_dir%/var/test.db"` dans `.env.test.local` (gitignored, à créer localement).

**Piège** : jamais `php bin/phpunit` (wrapper `simple-phpunit` du bridge Symfony) : casse sur PHP 8.4 à cause d'une version épinglée trop ancienne. `composer test` utilise directement `vendor/bin/phpunit` (`phpunit/phpunit ^9.5`), qui fonctionne très bien.

## Conventions de code

PHP (PHP-CS-Fixer, ruleset `@Symfony`), Twig (Twig-CS-Fixer) et JS (ESLint + Prettier), avec un `.editorconfig` commun pour l'indentation. Un `Makefile` unifie les commandes :

```bash
make lint       # vérifie tout (PHP + Twig + JS), sans rien modifier
make lint-fix   # corrige tout automatiquement
```

Commandes détaillées si besoin de cibler un seul outil : `composer cs-php` / `cs-php-fix`, `composer cs-twig` / `cs-twig-fix`, `npm run lint:js` / `lint:js:fix`.
