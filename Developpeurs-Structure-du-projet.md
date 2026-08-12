# Structure & architecture du projet

> Section [[Developpeurs-Stack-et-Installation|Développeurs]]. Cette page donne la vue d'ensemble ; pour l'arborescence détaillée des dossiers voir [[Developpeurs-Stack-et-Installation]].

## Vue d'ensemble

- Backend : Symfony 7.4 LTS, Doctrine ORM/DBAL, MySQL 5.7. Routes et mapping ORM en **attributs PHP natifs** (`#[Route]`, `#[ORM\Entity]`...), plus d'annotations docblock (`sensio/framework-extra-bundle` retiré, remplacé par les attributs core Symfony 6.2+).
- Entités principales : `User` (membre, lié à un `Instrument` et plusieurs `Role`), `Role` (`ROLE_ADMIN`, `ROLE_COMPTA`, `ROLE_BINIOUFOUS`, `ROLE_MEMBER`, `ROLE_SIMPLE`, `ROLE_USER`), `Instrument`, `Artist`/`Track` (bibliothèque musicale). Détail complet : [[Developpeurs-Entites]].
- Sécurité (`config/packages/security.yaml`) : `form_login`, provider Doctrine sur `User` (identifiant = email), `password_hashers` bcrypt. `/admin/*` réservé à `ROLE_ADMIN`, `/desk/*` réservé à `ROLE_USER`. Une inscription "Simple" est auto-validée ; les inscriptions Binioufous/Membre attendent une validation admin qui attribue le rôle. Détail complet : [[Developpeurs-Securite]] et [[Developpeurs-Roles]].
- Frontend : Symfony AssetMapper (zéro build Node), jQuery/Bootstrap 4, Three.js (mascotte 3D, pages story/schedule/music), wavesurfer.js (lecteur musique). Points d'entrée déclarés dans `importmap.php`, sous `assets/<section>/`. Chaque template Twig appelle `{{ importmap([...]) }}`. Détail complet : [[Developpeurs-Style-UI]].

## Fonctionnalités / routes principales

| Route | Contrôleur | Description |
|---|---|---|
| `/` | `HomeController` | Page d'accueil |
| `/story`, `/story/mini` | `StoryController` | Page histoire de l'association + minisite |
| `/schedule` | `ScheduleController` | Page planning |
| `/join`, `/login`, `/register`, `/logout` | `LoginController` | Connexion, inscription, déconnexion |
| `/desk` | `DeskController` | Tableau de bord membre : listes des admins, comptables, binioufous, membres, simples et inscriptions non validées |
| `/desk/files` | `DeskController` | Gestionnaire de fichiers (musique, administratif, comptabilité) |
| `/desk/profile` | `LoginController` | Édition du profil (photo, infos) |
| `/desk/update-password` | `LoginController` | Changement de mot de passe |
| `/admin/valid` | `AdminController` | Liste des inscriptions à valider |
| `/admin/{wish}/{slug}/valid` | `AdminController` | Validation d'une inscription (attribution du rôle demandé) |
| `/admin/user/{slug}` | `AdminController` | Fiche / édition d'un utilisateur |
| `/admin/event` | `EventController` | Gestion du planning (CRUD événements) |
| `/accountant` | `AccountantController` | Espace comptabilité |
| `/music`, `/music/new`, `/music/{id}`, `/music/{id}/edit` | `TrackController` | CRUD des morceaux (upload mp3) |

Liste exhaustive de toutes les routes, y compris celles du gestionnaire de fichiers et des voix : [[Developpeurs-Controleurs]].

## Cas particulier : la minisite Histoire, deux rôles selon le contexte

`templates/story/minisite.html.twig` n'étend **pas** `base.html.twig` (évite la navbar/barre Symfony dupliquées) : document HTML autonome. Cette page a 2 rôles selon le contexte (détecté en JS via `window.self !== window.top`) :
1. Contenu affiché dans l'iframe `#miniSite` sur l'écran 3D de `/story` (desktop).
2. Page à part entière quand `/story` y redirige directement sur mobile (<700px, la scène 3D y serait minuscule/illisible) : dans ce cas seulement, une petite navbar de site apparaît pour continuer la visite.

Détail technique complet : [[Developpeurs-Style-UI]]. Point de vue utilisateur·rice : [[Utilisateurs-Mobile-vs-Ordinateur]].

## Pour aller plus loin

- Gotchas transverses (AssetMapper, cadrage 3D, branches/CI) : [[Developpeurs-Notes-Techniques]]
- Historique et priorités du projet : [[Developpeurs-Roadmap]]
- Documentation par domaine : [[Developpeurs-Roles]], [[Developpeurs-Entites]], [[Developpeurs-Controleurs]], [[Developpeurs-Formulaires]], [[Developpeurs-Securite]], [[Developpeurs-Composants]], [[Developpeurs-Style-UI]], [[Developpeurs-I18n]]
