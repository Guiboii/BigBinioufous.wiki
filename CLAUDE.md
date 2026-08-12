# CLAUDE.md — Wiki BigBinioufous

Plan de construction du wiki, posé avant d'écrire les pages pour ne rien oublier. À garder à jour si la structure change.

## Objectif

Wiki GitHub (ce repo, `BigBinioufous.wiki`) pour le projet principal `/home/marine/Documents/perso/programme/BigBinioufous/` (Symfony 7.4, gestion de l'association/fanfare "Binioufous"). Deux publics distincts : **utilisateur·rice·s** (membres/admin de l'assos qui utilisent le site) et **développeur·se·s** (contributeurs code).

## Sources

- Repo principal : `/home/marine/Documents/perso/programme/BigBinioufous/`
- Docs déjà présentes : `doc/{README,components,controllers,entities,forms,i18n,role,security,style}.md`
- Racine du repo principal : `README.md`, `ROADMAP.md`, `CLAUDE.md`, `.github/CONTRIBUTING.md`, `LICENSE`
- Captures : `.playwright-mcp/*.png` (screenshots de sessions de dev/debug Playwright, beaucoup de doublons before/after/fixed/check → choisir les versions finales représentatives par fonctionnalité)

## Structure du wiki (1 page = 1 fichier `.md` à la racine de ce repo)

### Accueil
- `Home.md` : page d'entrée, présentation courte + liens vers les 2 sections
- `_Sidebar.md` : nav persistante (prise en charge automatiquement par GitHub wiki)

### Section Utilisateur·rice·s (préfixe `Utilisateurs-`)
- `Utilisateurs-Fonctionnalites.md` : tour des fonctionnalités (accueil, histoire, planning, musique, rejoindre/inscription, espace membre "Dossiers", administration, comptabilité)
- `Utilisateurs-Roles.md` : rôles utilisateurs en langage non technique (adapté de `doc/role.md`)
- `Utilisateurs-Captures-Ecran.md` : galerie de captures (images copiées dans `images/` de ce repo)
- `Utilisateurs-Mobile-vs-Ordinateur.md` : différences d'affichage/comportement mobile vs desktop

### Section Développeur·se·s (préfixe `Developpeurs-`)
- `Developpeurs-Stack-et-Installation.md` : stack technique + installation + lancer en local + tests (depuis `README.md` racine)
- `Developpeurs-Structure-du-projet.md` : arborescence + architecture (`README.md` + section Architecture de `CLAUDE.md` racine)
- `Developpeurs-Roles.md` : `doc/role.md` (version technique complète)
- `Developpeurs-Entites.md` : `doc/entities.md`
- `Developpeurs-Controleurs.md` : `doc/controllers.md`
- `Developpeurs-Formulaires.md` : `doc/forms.md`
- `Developpeurs-Securite.md` : `doc/security.md`
- `Developpeurs-Composants.md` : `doc/components.md`
- `Developpeurs-Style-UI.md` : `doc/style.md` (couvre aussi la partie UX/UI : icônes, couleurs, accessibilité, cas particulier minisite Histoire)
- `Developpeurs-I18n.md` : `doc/i18n.md`
- `Developpeurs-Notes-Techniques.md` : gotchas transverses du `CLAUDE.md` racine (AssetMapper, un seul importmap par page, méthode de cadrage overlay 2D/3D, accessibilité visée AAA, branches/CI, convention de commit)
- `Developpeurs-Contribuer.md` : `.github/CONTRIBUTING.md` (contributeurs, conventions)
- `Developpeurs-Roadmap.md` : résumé des phases de `ROADMAP.md` (pas de copie intégrale, dérive trop vite) + renvoi vers le fichier source pour le détail

## Captures d'écran retenues — FAIT, copiées dans `images/` de ce repo

Vérifiées une par une (beaucoup de noms trompeurs dans `.playwright-mcp/` : `final-hub.png`/`navbar-desktop.png`/`hub.png` sont en fait l'espace membre connecté, pas la page d'accueil publique ; `event-admin-index-fixed.png` date du 2026-08-10, **avant** la refonte de la navbar admin du 2026-08-11, écarté car plus représentatif). Liste finale effectivement utilisée :
- Accueil : `home-mobile-320-recheck.png` (mobile uniquement, pas de capture desktop dédiée trouvée dans le dossier source)
- Histoire : `desktop-embedded-check.png` (scène 3D + fenêtre terminal desktop), `story-mobile-320-recheck.png` (mobile, avec la mini-navbar `.site-nav`)
- Planning : `schedule-desktop-final.png`, `schedule-mobile-final2.png`
- Musique : `music-verylast.png` (desktop), `music-mobile-final.png` (mobile)
- Rejoindre/Inscription : `join-desktop-final.png`, `join-mobile-iconsonly.png`, `register-yes.png`/`register-no.png` (carte "déjà adhérent·e ?")
- Navbar mobile espace membre : `final-mobile-closed.png` / `final-mobile-open.png`
- Espace membre "Dossiers" : `final-files-desktop.png`, `final-files-mobile.png`
- Administration : `desk-tables-full.png` (tableaux membres par rôle)
- Accessibilité : `cvd-deuteranopia.png` (exemple de simulation daltonisme)

## État constaté avant cette session

- `Home.md` : placeholder ("Welcome to the BigBinioufous wiki!")
- `README.md` (ce repo) : contenu 100% générique/inventé (npm, rôles "Auditeur"/"Invité" qui n'existent pas réellement, `support@example.com`...) : ne reflète pas le vrai projet PHP/Symfony. Remplacé/retiré au profit de `Home.md` + pages dédiées, pour éviter le doublon.

## Notes de contenu

- Le vrai projet est **PHP/Symfony 7.4**, pas Node/npm pour le runtime (Node sert uniquement au lint JS). Ne pas laisser traîner d'exemples `npm install && npm run dev` comme dans l'ancien README placeholder.
- Les 6 vrais rôles : `ROLE_ADMIN`, `ROLE_COMPTA`, `ROLE_BINIOUFOUS`, `ROLE_MEMBER`, `ROLE_SIMPLE`, `ROLE_USER` (implicite). Pas de rôle "Invité"/"Auditeur".
