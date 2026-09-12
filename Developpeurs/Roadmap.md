# Roadmap (résumé)

> Section [[Developpeurs/Stack-et-Installation|Développeurs]]. Résumé des grandes phases pour s'orienter rapidement. **Le détail complet, exhaustif et à jour vit dans `ROADMAP.md` à la racine du dépôt principal** : cette page n'est volontairement pas une copie (elle dériverait trop vite), plutôt une carte pour savoir où regarder.

Objectif du projet : remettre BigBinioufous dans un état correct pour 2026, et facile à faire évoluer ensuite. Ordre choisi pour éviter de refaire le même travail deux fois : fondations et architecture d'abord, contenu (pages, fonctionnalités) ensuite.

## Phases terminées

| Phase | Contenu | Voir aussi |
|---|---|---|
| 1. Fondations | Conventions de code (`.editorconfig`, PHP-CS-Fixer, Twig-CS-Fixer, ESLint/Prettier), intégration CI | [[Developpeurs/Contribuer]] |
| 2. Upgrade Symfony 5 → 7.4 | Passage par 6.4 LTS (attributs PHP natifs, `password_hashers`...), puis 7.4 LTS sans changement de code supplémentaire | [[Developpeurs/Structure-du-projet]] |
| 2bis. Pivot AssetMapper | Remplacement de Webpack Encore, dépendances JS déclarées dans `importmap.php`, pièges de versions résolues par défaut | [[Developpeurs/Notes-Techniques]] |
| 3. Déploiement automatique | Déploiement direct sur VPS (pas de Docker), pipeline GitHub Actions avec job `deploy` sur push `master` | [[Developpeurs/Notes-Techniques]] |
| 4. Système de traduction (i18n) | fr/en/br, extraction des textes en dur vers `translations/*.yaml` | [[Developpeurs/I18n]] |
| 5. Passage page par page (code + UX) | Navbar, Histoire (+ minisite terminal), Musique (lecteur wavesurfer réparé), Planning (vrai calendrier + CRUD événements), Rejoindre/Inscription (flux clarifié) : audit accessibilité global sur toutes les pages publiques | [[Developpeurs/Style-UI]], [[Utilisateurs/Fonctionnalites]] |
| 6. Pages par rôle | Passe code + UX sur les vues desk/admin/comptabilité : navbar admin responsive, alignement des tableaux, correctifs multi-rôles | [[Developpeurs/Roles]] |
| 7. Nouvelles fonctionnalités | Markdown pour la page Histoire, espace fichiers façon Drive (Musique/Administratif/Comptabilité/Autre) avec déplacement et anti-cycle, notes de bureau, 2FA admin | [[Utilisateurs/Fonctionnalites]] |
| 8. Comptabilité, covoiturage, déploiement | Devis/factures/trésorerie (`AccountingController`), covoiturage par événement (`CarpoolController`), premier déploiement VPS réel + secrets GitHub Actions posés | [[Utilisateurs/Fonctionnalites]], [[Developpeurs/Deploiement]] |

## En cours / à venir (voir `ROADMAP.md` pour le détail à jour)

- Emails : le circuit (contact, inscription, validation) est en place côté code, `MAILER_DSN` à poser par environnement (voir [[Developpeurs/Deploiement]]).
- Audit d'accessibilité à étendre aux pages ajoutées récemment (comptabilité, covoiturage, notes).

## Dette technique connue

- Outillage `doctrine:migrations` fragile sur la base locale actuelle (`MetadataStorageError`), contournement par `ALTER TABLE`/`doctrine:schema:update --force --complete` documenté au cas par cas.
- Cadrage de l'overlay du calendrier `/schedule` toujours en vw/vh, jamais recalé en vraie projection 3D→2D (cf. [[Developpeurs/Notes-Techniques]]).
- `#waveform` (lecteur Musique) reste un widget non opérable au clavier (pas de seek clavier).
- `LoginController::updatePassword` : un ancien mot de passe erroné retombe silencieusement sur le formulaire, sans message d'erreur (cf. [[Developpeurs/Controleurs]]).
