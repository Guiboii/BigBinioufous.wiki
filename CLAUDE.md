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

GitHub wiki (moteur Gollum) supporte les sous-dossiers : le titre affiché d'une page vient du nom de fichier **sans le chemin**, donc `Developpeurs/Composants.md` s'affiche "Composants" (pas "Developpeurs-Composants"). Réorganisé en dossiers le 2026-08-12 suite à un retour direct ("horrible à lire" avec le préfixe répété dans chaque titre). Tous les liens `[[...]]` utilisent désormais le chemin complet `[[Dossier/Page|Libellé]]` pour éviter toute ambiguïté (`Roles.md` existe en double, une fois dans chaque dossier).

### Racine
- `Home.md` : page d'entrée, présentation courte + liens vers les 2 sections
- `_Sidebar.md` : nav persistante (prise en charge automatiquement par GitHub wiki)
- Pas de dossier `images/` : captures retirées le 2026-08-12 (voir section dédiée plus bas)

### `Utilisateurs/`
- `Fonctionnalites.md` : tour des fonctionnalités (accueil, histoire, planning, musique, rejoindre/inscription, espace membre "Dossiers", administration, comptabilité)
- `Roles.md` : rôles utilisateurs en langage non technique (adapté de `doc/role.md`)
- `Captures-Ecran.md` : liste de TODO (une case à cocher par page à recapturer), plus de galerie pour l'instant, voir plus bas
- `Mobile-vs-Ordinateur.md` : différences d'affichage/comportement mobile vs desktop

### `Developpeurs/`
- `Stack-et-Installation.md` : stack technique + installation + lancer en local + tests (depuis `README.md` racine du repo principal)
- `Structure-du-projet.md` : arborescence + architecture (`README.md` + section Architecture de `CLAUDE.md` racine du repo principal)
- `Roles.md` : `doc/role.md` (version technique complète)
- `Entites.md` : `doc/entities.md`
- `Controleurs.md` : `doc/controllers.md`
- `Formulaires.md` : `doc/forms.md`
- `Securite.md` : `doc/security.md`
- `Composants.md` : `doc/components.md`
- `Style-UI.md` : `doc/style.md` (couvre aussi la partie UX/UI : icônes, couleurs, accessibilité, cas particulier minisite Histoire)
- `I18n.md` : `doc/i18n.md`
- `Notes-Techniques.md` : gotchas transverses du `CLAUDE.md` racine du repo principal (AssetMapper, un seul importmap par page, méthode de cadrage overlay 2D/3D, accessibilité visée AAA, branches/CI, convention de commit)
- `Contribuer.md` : `.github/CONTRIBUTING.md` (contributeurs, conventions)
- `Roadmap.md` : résumé des phases de `ROADMAP.md` (pas de copie intégrale, dérive trop vite) + renvoi vers le fichier source pour le détail

## Captures d'écran — RETIRÉES le 2026-08-12

Une première sélection de 17 captures avait été copiée depuis `.playwright-mcp/*.png` (screenshots de sessions de debug du repo principal) dans `images/` de ce repo, avec une galerie complète sur `Utilisateurs/Captures-Ecran.md`. Jugées plus à jour avec l'état actuel du site (demande explicite de l'utilisatrice) : images mises à la corbeille (`trash-put`), dossier `images/` supprimé, galerie remplacée par une liste de TODO (une case par page/variante à recapturer, cf. `Utilisateurs/Captures-Ecran.md`).

**À refaire** : capturer directement depuis l'application réelle (Playwright ou autre) plutôt que de recycler d'anciens screenshots de debug, dont les noms de fichiers se sont révélés trompeurs la 1re fois (ex. `final-hub.png` était en fait l'espace membre connecté, pas l'accueil public — vérifier visuellement chaque capture avant de l'utiliser, ne pas se fier au nom de fichier).

## État constaté avant cette session

- `Home.md` : placeholder ("Welcome to the BigBinioufous wiki!")
- `README.md` (ce repo) : contenu 100% générique/inventé (npm, rôles "Auditeur"/"Invité" qui n'existent pas réellement, `support@example.com`...) : ne reflète pas le vrai projet PHP/Symfony. Remplacé/retiré au profit de `Home.md` + pages dédiées, pour éviter le doublon.

## Notes de contenu

- Le vrai projet est **PHP/Symfony 7.4**, pas Node/npm pour le runtime (Node sert uniquement au lint JS). Ne pas laisser traîner d'exemples `npm install && npm run dev` comme dans l'ancien README placeholder.
- Les 6 vrais rôles : `ROLE_ADMIN`, `ROLE_COMPTA`, `ROLE_BINIOUFOUS`, `ROLE_MEMBER`, `ROLE_SIMPLE`, `ROLE_USER` (implicite). Pas de rôle "Invité"/"Auditeur".
