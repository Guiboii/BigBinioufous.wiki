# CLAUDE.md — Wiki BigBinioufous

Plan de construction du wiki, posé avant d'écrire les pages pour ne rien oublier. À garder à jour si la structure change.

## Objectif

Wiki GitHub (ce repo, `BigBinioufous.wiki`) pour le projet principal `/home/marine/Documents/perso/programme/BigBinioufous/` (Symfony 7.4, gestion de l'association/fanfare "Binioufous"). Deux publics distincts : **utilisateur·rice·s** (membres/admin de l'assos qui utilisent le site) et **développeur·se·s** (contributeurs code).

## Sources

- Repo principal : `/home/marine/Documents/perso/programme/BigBinioufous/`
- Docs déjà présentes : `doc/{README,components,controllers,entities,forms,i18n,role,security,style}.md`
- Racine du repo principal : `README.md`, `ROADMAP.md`, `CLAUDE.md`, `.github/CONTRIBUTING.md`, `LICENSE`
- Captures : `.playwright-mcp/*.png` (screenshots de sessions de dev/debug Playwright, beaucoup de doublons before/after/fixed/check → choisir les versions finales représentatives par fonctionnalité)

## Structure du wiki

Les fichiers vivent dans des sous-dossiers (`Utilisateurs/`, `Developpeurs/`) pour ranger le dépôt Git, mais **GitHub Wiki ignore complètement ces dossiers pour l'adressage des pages** : un fichier `Developpeurs/Composants.md` est servi à l'URL plate `/wiki/Composants` (pas `/wiki/Developpeurs/Composants`, ni `/wiki/Developpeurs-Composants`), et son nom de page (utilisé dans les liens `[[...]]`) est le **nom de fichier seul, sans extension et sans dossier**. Conséquence directe : **deux fichiers ne peuvent pas partager le même nom de base, même dans des dossiers différents** — `Utilisateurs/Roles.md` et `Developpeurs/Roles.md` entraient en collision (un seul des deux restait joignable) jusqu'au renommage du 2e en `Developpeurs/Roles-Techniques.md` le 2026-09-12.

**Syntaxe des liens `[[...]]` (à l'envers de ce qu'on pensait initialement)** : le format réel de GitHub/Gollum est `[[Texte affiché|Page cible]]` (texte d'abord, cible ensuite), et **la cible doit être le nom de fichier nu** (`Composants`, pas `Developpeurs/Composants`). Toute la période 2026-08-12 → 2026-09-12 a utilisé la convention inverse `[[Dossier/Page|Libellé]]` en pensant que le premier segment était la cible : ça ne cassait rien visuellement en local (aperçu Markdown générique) mais rendait **tous les liens internes du wiki réellement morts sur github.com** (classe CSS `internal absent`, redirection silencieuse vers la page d'accueil). Corrigé le 2026-09-12 sur l'ensemble du wiki. Voir aussi la note plus bas sur les images (même piège : les chemins relatifs doivent être plats, sans `../`, puisque toutes les pages sont servies au même niveau).

### Racine
- `Home.md` : page d'entrée, présentation courte + liens vers les 2 sections
- `_Sidebar.md` : nav persistante (prise en charge automatiquement par GitHub wiki)
- `images/` : captures d'écran réelles (voir section dédiée plus bas, recréé le 2026-09-12)

### `Utilisateurs/`
- `Fonctionnalites.md` : tour des fonctionnalités (accueil, histoire, planning, musique, rejoindre/inscription, espace membre "Dossiers", covoiturage, comptabilité, notes, administration, 2FA) — basé sur `doc/guide-utilisateur.md`
- `Roles.md` : rôles utilisateurs en langage non technique (adapté de `doc/role.md`)
- `Captures-Ecran.md` : galerie réelle (voir section dédiée plus bas)
- `Mobile-vs-Ordinateur.md` : différences d'affichage/comportement mobile vs desktop

### `Developpeurs/`
- `Stack-et-Installation.md` : stack technique + installation + lancer en local + tests (depuis `README.md` racine du repo principal)
- `Structure-du-projet.md` : arborescence + architecture (`README.md` + section Architecture de `CLAUDE.md` racine du repo principal)
- `Roles-Techniques.md` : `doc/role.md` (version technique complète) — renommé depuis `Roles.md` le 2026-09-12 (collision de nom avec `Utilisateurs/Roles.md`, voir "Structure du wiki" plus haut)
- `Entites.md` : `doc/entities.md`
- `Controleurs.md` : `doc/controllers.md`
- `Formulaires.md` : `doc/forms.md`
- `Securite.md` : `doc/security.md`
- `Composants.md` : `doc/components.md`
- `Style-UI.md` : `doc/style.md` (couvre aussi la partie UX/UI : icônes, couleurs, accessibilité, cas particulier minisite Histoire)
- `I18n.md` : `doc/i18n.md`
- `Notes-Techniques.md` : gotchas transverses du `CLAUDE.md` racine du repo principal (AssetMapper, un seul importmap par page, méthode de cadrage overlay 2D/3D, accessibilité visée AAA, branches/CI, convention de commit)
- `Deploiement.md` : `doc/deploiement-vps.md` (setup VPS, secrets GitHub Actions)
- `Contribuer.md` : `.github/CONTRIBUTING.md` (contributeurs, conventions)
- `Roadmap.md` : résumé des phases de `ROADMAP.md` (pas de copie intégrale, dérive trop vite) + renvoi vers le fichier source pour le détail

## Captures d'écran — RECRÉÉES le 2026-09-12

Une première sélection de 17 captures (screenshots de sessions de debug du repo principal) avait été retirée le 2026-08-12 : pas à jour, noms de fichiers trompeurs (ex. `final-hub.png` était en fait l'espace membre connecté, pas l'accueil public). Remplacées le 2026-09-12 par ~28 captures prises en direct sur l'instance locale (`http://localhost:8000`, via Playwright MCP) : parcours public, inscription réelle, connexion admin (`admin@admin.com`/`admin`, fixtures), espace membre, administration, versions mobile (390×844) et ouverture du menu hamburger. Galerie complète dans `Utilisateurs/Captures-Ecran.md`, fichiers dans `images/`.

Prendre une capture depuis l'application réelle nécessite parfois une base de données à jour : un `doctrine:schema:update --force --complete` a été nécessaire le 2026-09-12 (colonne `image_rights_consent` manquante en local) avant de pouvoir se connecter, et `doctrine:fixtures:load` pour avoir des comptes de test (`admin@admin.com`/`admin`, `guibrouille@gmail.com`/`password`).

## État constaté avant cette session (2026-08-12)

- `Home.md` : placeholder ("Welcome to the BigBinioufous wiki!")
- `README.md` (ce repo) : contenu 100% générique/inventé (npm, rôles "Auditeur"/"Invité" qui n'existent pas réellement, `support@example.com`...) : ne reflète pas le vrai projet PHP/Symfony. Remplacé/retiré au profit de `Home.md` + pages dédiées, pour éviter le doublon.

## Session du 2026-09-12 : audit doc/ + guide utilisateur + captures réelles

Le repo principal avait beaucoup évolué depuis la construction initiale du wiki (2026-08-12) sans que le wiki suive : `doc/role.md`, `doc/entities.md`, `doc/controllers.md`, `doc/forms.md`, `doc/security.md` avaient été réécrits (souvent le jour même) pour refléter la fusion du gestionnaire de fichiers, le retrait de `ROLE_MEMBER`/`ROLE_SIMPLE`/`ROLE_USER`, l'inscription simplifiée (plus de champ `wish`), et l'ajout de la comptabilité, du covoiturage (`CarpoolController`), des notes de bureau et de la 2FA admin. Les pages `Developpeurs/Roles.md`/`Entites.md`/`Controleurs.md`/`Formulaires.md`/`Securite.md` décrivaient encore l'ancien modèle (6 rôles, `Track`/`Artist`/`Voice`) : entièrement réécrites contre l'état réel de `doc/`. Ajout de `doc/guide-utilisateur.md` (nouveau, parcours complet côté utilisateur·ice) et `doc/deploiement-vps.md` (déjà existant, complété) : `Utilisateurs/Fonctionnalites.md` et `Utilisateurs/Roles.md` réécrites en conséquence, nouvelle page `Developpeurs/Deploiement.md`.

**Deuxième passe le même jour, suite à un retour direct ("les captures d'écran sont mal mises")** : en vérifiant le rendu réel sur github.com (pas juste en local), découverte que la convention de liens `[[Dossier/Page|Libellé]]` posée le 2026-08-12 était inversée par rapport à la vraie syntaxe GitHub/Gollum, et que les dossiers ne créent aucun espace de noms réel (voir "Structure du wiki" plus haut) : **tous** les liens internes du wiki (pas seulement ceux ajoutés cette session) étaient morts sur la version publiée. Corrigé mécaniquement sur l'ensemble des pages (script de conversion + renommage de `Developpeurs/Roles.md` → `Roles-Techniques.md` pour lever la collision de nom), plus les chemins d'image de `Utilisateurs/{Fonctionnalites,Captures-Ecran}.md` (`../images/...` → `images/...`, même piège de chemin relatif). Vérifié après coup par fetch direct des pages publiées (pas juste un aperçu local) : `curl`/`WebFetch` sur `github.com/.../wiki/...` pour confirmer qu'une page cible existe réellement (statut 200 + contenu attendu) plutôt que de faire confiance à un rendu Markdown local.

## Notes de contenu

- Le vrai projet est **PHP/Symfony 7.4**, pas Node/npm pour le runtime (Node sert uniquement au lint JS). Ne pas laisser traîner d'exemples `npm install && npm run dev` comme dans l'ancien README placeholder.
- Les 3 vrais rôles (depuis le 2026-08-12) : `ROLE_ADMIN`, `ROLE_COMPTA`, `ROLE_BINIOUFOUS`. `ROLE_MEMBER`/`ROLE_SIMPLE`/`ROLE_USER` ont existé mais sont retirés ; un compte sans rôle métier ("simple") a quand même accès à tout `/desk` via `IS_AUTHENTICATED_FULLY`, pas via un rôle. Pas de rôle "Invité"/"Auditeur".
