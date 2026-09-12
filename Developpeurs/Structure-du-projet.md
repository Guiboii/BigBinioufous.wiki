# Structure & architecture du projet

> Section [[Développeurs|Stack-et-Installation]]. Cette page donne la vue d'ensemble ; pour l'arborescence détaillée des dossiers voir [[Stack-et-Installation]].

## Vue d'ensemble

- Backend : Symfony 7.4 LTS, Doctrine ORM/DBAL, MySQL. Routes et mapping ORM en **attributs PHP natifs** (`#[Route]`, `#[ORM\Entity]`...).
- Entités principales : `User` (membre, lié à un `Instrument` et plusieurs `Role`), `Role` (**seuls 3 rôles existent** : `ROLE_ADMIN`, `ROLE_COMPTA`, `ROLE_BINIOUFOUS`), `Instrument`, `Folder`/`Document` (gestionnaire de fichiers façon Drive), `SetlistItem`/`Artist` (setlist publique), `AccountingDocument`/`Client`/`LedgerEntry` (comptabilité), `Event` (planning), `CarpoolOffer` (covoiturage), `Note`, `StorySection`. Détail complet : [[Entites]].
- Sécurité (`config/packages/security.yaml`) : `form_login`, provider Doctrine sur `User` (identifiant = email), `password_hashers` bcrypt, 2FA TOTP optionnelle pour `ROLE_ADMIN`. `/admin/*` réservé à `ROLE_ADMIN`, `/desk/*` réservé à `IS_AUTHENTICATED_FULLY` (un compte connecté, pas un rôle métier). L'inscription ne demande plus de rôle souhaité : elle crée un compte sans rôle, en attente de validation ; le rôle Binioufous se décide séparément. Détail complet : [[Securite]] et [[Roles-Techniques]].
- Frontend : Symfony AssetMapper (zéro build Node), jQuery/Bootstrap 4, Three.js (mascotte 3D, pages story/schedule/music), wavesurfer.js (lecteur musique), EasyMDE (édition Markdown des notes et de la page Histoire). Points d'entrée déclarés dans `importmap.php`, sous `assets/<section>/`. Chaque template Twig appelle `{{ importmap([...]) }}`. Détail complet : [[Style-UI]].

## Fonctionnalités / routes principales

| Route | Contrôleur | Description |
|---|---|---|
| `/` | `HomeController` | Page d'accueil |
| `/story`, `/story/mini` | `StoryController` | Page histoire de l'association + minisite |
| `/schedule` | `ScheduleController` | Page planning |
| `/music` | `MusicController` | Setlist publique |
| `/join`, `/login`, `/register`, `/logout` | `LoginController` | Connexion, inscription, déconnexion |
| `/desk` | `DeskController` | Tableau de bord membre |
| `/desk/files/{space}` | `DeskController`, `FolderController`, `DocumentController`, `BulkActionController` | Gestionnaire de fichiers façon Drive (musique, administratif, comptabilité, autre) |
| `/desk/files/music/setlist` | `SetlistController` | Gestion de la setlist publique |
| `/desk/files/accounting/*` | `AccountingController` | Devis, factures, clients, trésorerie |
| `/desk/carpool` | `CarpoolController` | Covoiturage pour un événement à venir |
| `/desk/notes` | `NoteController` | Notes de bureau/conseil |
| `/desk/profile`, `/desk/update-password` | `LoginController` | Édition du profil, changement de mot de passe |
| `/desk/profile/2fa` | `TwoFactorController` | Activation/désactivation de la 2FA admin |
| `/admin/valid` | `AdminController` | Liste des inscriptions à valider |
| `/admin/{slug}/valid` | `AdminController` | Validation d'une inscription (ne donne plus de rôle, cf. [[Roles-Techniques]]) |
| `/admin/user/{slug}` | `AdminController` | Fiche / édition d'un utilisateur, promotion/retrait de rôle |
| `/admin/event` | `EventController` | Gestion du planning (CRUD événements) |
| `/admin/story` | `StorySectionController` | Gestion du contenu de la page Histoire |

Liste exhaustive de toutes les routes, contrôleur par contrôleur : [[Controleurs]].

## Cas particulier : la minisite Histoire, deux rôles selon le contexte

`templates/story/minisite.html.twig` n'étend **pas** `base.html.twig` (évite la navbar/barre Symfony dupliquées) : document HTML autonome. Cette page a 2 rôles selon le contexte (détecté en JS via `window.self !== window.top`) :
1. Contenu affiché dans l'iframe `#miniSite` sur l'écran 3D de `/story` (desktop).
2. Page à part entière quand `/story` y redirige directement sur mobile (<700px, la scène 3D y serait minuscule/illisible) : dans ce cas seulement, une petite navbar de site apparaît pour continuer la visite.

Détail technique complet : [[Style-UI]]. Point de vue utilisateur·rice : [[Mobile-vs-Ordinateur]].

## Pour aller plus loin

- Gotchas transverses (AssetMapper, cadrage 3D, branches/CI) : [[Notes-Techniques]]
- Déploiement VPS : [[Deploiement]]
- Historique et priorités du projet : [[Roadmap]]
- Documentation par domaine : [[Roles-Techniques]], [[Entites]], [[Controleurs]], [[Formulaires]], [[Securite]], [[Composants]], [[Style-UI]], [[I18n]]
