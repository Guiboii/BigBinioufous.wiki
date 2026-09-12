# Déploiement VPS

> Section [[Developpeurs/Structure-du-projet|Développeurs]]. Détail complet et à jour dans `doc/deploiement-vps.md` à la racine du dépôt principal ; cette page en reprend l'essentiel.

Guide pour paramétrer le VPS à la main (setup one-shot), avant que le pipeline CI (`.github/workflows/pipeline.yml`, job `deploy`) puisse déployer automatiquement à chaque push sur `master`. Voir aussi [[Developpeurs/Roadmap]] (Phase 3) et [[Developpeurs/Notes-Techniques]].

## Choisir le VPS

- OS recommandé : **Debian 12** ou **Ubuntu 24.04 LTS**.
- Taille : le site est léger (pas de build Node en prod, cf. AssetMapper), un VPS d'entrée de gamme (1 vCPU / 1-2 Go RAM) suffit largement pour une petite assos.

## Sécurisation de base

- Première connexion en `root`, mise à jour immédiate, puis création d'un **utilisateur de déploiement dédié** (`binioufous-deploy`, groupe `sudo`) : jamais de déploiement en `root` directement.
- **Clé SSH dédiée à ce VPS** générée depuis la machine locale (pas la clé GitHub personnelle), copiée avec `ssh-copy-id`, connexion par clé vérifiée avant de couper le mot de passe. Puis dans `/etc/ssh/sshd_config` : `PermitRootLogin no`, `PasswordAuthentication no`, `systemctl restart sshd`.
- Pare-feu `ufw` : autoriser OpenSSH, 80/tcp, 443/tcp, puis activer.

## Dépendances serveur

PHP 8.1+ (VPS OVH actuel : Ubuntu 25.04, PHP 8.4), `php-fpm`/`php-mysql`/`php-mbstring`/`php-xml`/`php-curl`/`php-zip`/`php-intl`/`php-gd`, MySQL, Nginx, Composer, Git. Node **n'est pas nécessaire** en prod (AssetMapper, pas de build JS).

> [!WARNING]
> Piège rencontré le 2026-08-31 : `php8.4-mysql` (extension PDO MySQL) oublié au premier passage → 500 `could not find driver`, `doctrine:*` échoue avec le même message. À installer explicitement, puis redémarrer `php-fpm`.

## Base de données

```sql
CREATE DATABASE binioufous CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'binioufous'@'127.0.0.1' IDENTIFIED BY 'MOT_DE_PASSE';
GRANT ALL PRIVILEGES ON binioufous.* TO 'binioufous'@'127.0.0.1';
FLUSH PRIVILEGES;
```

- Host `127.0.0.1` (pas `localhost`) pour coller au `DATABASE_URL` (connexion TCP).
- Mot de passe généré avec **`openssl rand -hex 24`** (hexa pur), pas `base64` : une valeur base64 peut contenir `:`/`#`/`/`/`+`, et le `#` en particulier tronque tout ce qui suit dans l'URL `DATABASE_URL`. Bug rencontré le 2026-08-31.

## Cloner le repo et configurer `.env`

Le repo GitHub est **public** : clone en HTTPS, aucune clé de déploiement nécessaire. `master` est la seule branche de prod.

Ce projet **gitignore `.env`** (non standard). Sur un clone neuf, créer à la main deux fichiers gitignorés :

`.env` (socle, sans secret) :
```env
APP_ENV=prod
APP_SECRET=change_me
```

`.env.prod.local` (secrets réels, écrase `.env`) :
```env
DATABASE_URL="mysql://binioufous:MOT_DE_PASSE@127.0.0.1:3306/binioufous?serverVersion=8.4.0"
APP_SECRET=GENERE_AVEC_openssl_rand_hex_16
MAILER_DSN=smtp://contact%40binioufous.fr:MOT_DE_PASSE_MAILBOX@ssl0.ovh.net:465
CONTACT_EMAIL=contact@binioufous.fr
```

`MAILER_DSN` : le `@` de l'identifiant SMTP s'encode en `%40`, et tout caractère spécial du mot de passe (`@ : / # ? % &`) doit aussi être url-encodé. Sans `MAILER_DSN` valide, l'appli démarre quand même mais aucun mail (contact, inscription, validation) ne part.

## Premier déploiement manuel

Le schéma de prod a dérivé au fil des années via des `ALTER TABLE` manuels jamais tous capturés en migrations : rejouer l'historique complet (`src/Migrations/`, 33 fichiers) sur une base neuve échoue (`Duplicate column name`). Le schéma se pose donc directement depuis les entités actuelles, **pas** via `doctrine:migrations:migrate` :

```bash
composer install --no-dev --no-progress --prefer-dist --optimize-autoloader
php bin/console doctrine:schema:create
php bin/console doctrine:schema:validate      # doit dire "in sync"
php bin/console importmap:install             # peuple assets/vendor/ (gitignoré)
php bin/console asset-map:compile
php bin/console cache:clear
```

Puis insérer les 3 rôles (les fixtures sont `require-dev`, indisponibles avec `--no-dev`) :

```bash
php bin/console dbal:run-sql "INSERT INTO role (title, description) VALUES ('ROLE_ADMIN','Administrator'),('ROLE_COMPTA','Accountant'),('ROLE_BINIOUFOUS','Binioufous')"
```

Puis semer le contenu vitrine (Histoire, planning, instruments), **une seule fois**, idempotent :

```bash
php bin/console app:seed-content
```

Volontairement absent du job CI `deploy` : le rejouer à chaque push re-créerait une section supprimée depuis `/admin`.

## Pool PHP-FPM dédié + vhost Nginx

Pool FPM séparé (`binioufous.conf`) tournant sous `binioufous-deploy`, plutôt que le pool `www-data` global partagé avec d'autres vhosts du VPS. Le vhost Nginx pointe sur `/var/www/binioufous/public` et sur le socket de ce pool.

> [!WARNING]
> Nginx applique sa propre limite (1 Mo par défaut) **avant même** que la requête n'atteigne PHP-FPM : sans `client_max_body_size` alignée sur `post_max_size` (210M ici, besoin de l'espace musique pour les gros fichiers audio/vidéo), un upload échoue en 413 quelle que soit la config PHP-FPM. Documenté après un bug réel le 2026-09-05.

HTTPS ensuite via `certbot --nginx`. Une fois actif, activer `Strict-Transport-Security` dans `config/packages/nelmio_security.yaml` (volontairement pas posé avant, n'a d'effet qu'une fois HTTPS réellement actif).

## Secrets GitHub Actions (déploiement automatique)

`VPS_HOST`, `VPS_USER` (`binioufous-deploy`), `VPS_SSH_KEY` (clé **privée** dédiée, sa `.pub` dans `authorized_keys` sur le VPS), `VPS_PATH` (`/var/www/binioufous`). Une fois posés, tout push sur `master` déclenche le job `deploy` : `git pull` puis `composer install --no-dev`, `importmap:install`, `asset-map:compile`, `cache:clear`. Le job ne joue **pas** `doctrine:migrations:migrate` (même raison qu'au premier déploiement) : les évolutions de schéma se font à la main (`doctrine:schema:update --force --complete` après revue du `--dump-sql`).

## Checklist rapide

- [ ] Utilisateur `binioufous-deploy` créé, accès `sudo`, connexion SSH par clé uniquement
- [ ] Pare-feu actif (22, 80, 443)
- [ ] PHP 8.4 (dont `php8.4-mysql`), MySQL, Nginx, Composer installés
- [ ] Pool PHP-FPM dédié, base créée (mot de passe via `openssl rand -hex 24`)
- [ ] Repo cloné, `.env` **et** `.env.prod.local` créés (jamais commités)
- [ ] Schéma créé via `doctrine:schema:create`, `importmap:install` lancé
- [ ] 3 rôles insérés, `app:seed-content` lancé une fois
- [ ] vhost nginx (`client_max_body_size 210M`), 1er déploiement réussi, HTTPS actif
- [ ] 4 secrets GitHub ajoutés, `Strict-Transport-Security` activé
