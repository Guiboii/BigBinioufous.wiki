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
| 7. Nouvelles fonctionnalités (en cours) | Markdown pour la page Histoire, espace fichiers façon Drive (Musique/Administratif/Comptabilité) avec déplacement et anti-cycle | [[Utilisateurs/Fonctionnalites]] |

## En cours / à venir (voir `ROADMAP.md` pour le détail à jour)

- Emails fonctionnels (`MAILER_DSN` pas encore configuré, formulaires de contact non fonctionnels)
- Espace administratif : outil de prise de notes
- Espace comptabilité : devis, factures, suivi de trésorerie
- Covoiturage pour les dates éloignées
- Secrets de déploiement à créer côté GitHub (étape manuelle)

## Dette technique connue

- Outillage `doctrine:migrations` fragile sur la base locale actuelle (`MetadataStorageError`), contournement par `ALTER TABLE` manuel documenté au cas par cas dans `ROADMAP.md`.
- `/music/{id}` affiche des liens d'action à des visiteurs qui n'ont pas le rôle pour les utiliser (cf. [[Developpeurs/Roles]], section "Points d'attention").
- Cadrage de l'overlay du calendrier `/schedule` toujours en vw/vh, jamais recalé en vraie projection 3D→2D (cf. [[Developpeurs/Notes-Techniques]]).
- `#waveform` (lecteur Musique) reste un widget non opérable au clavier (pas de seek clavier).
