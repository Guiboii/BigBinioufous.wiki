# Fonctionnalités

> Section [[Utilisateurs/Roles|Utilisateur·rice·s]]. Tour complet des pages et fonctionnalités du site, du premier arrivage sur `/` jusqu'aux actions d'administration. Voir des captures d'écran de chaque page dans [[Utilisateurs/Captures-Ecran]], et le détail des rôles dans [[Utilisateurs/Roles]].

Le site des Binioufous a deux grandes parties : des **pages vitrines** visibles par tout le monde, et un **espace membre** réservé aux personnes connectées, avec des sections en plus selon le rôle (cf. [[Utilisateurs/Roles]]).

## Pages publiques (accessibles sans compte)

### Accueil (`/`)
Page d'entrée du site, avec la mascotte 3D des Binioufous.

![Accueil](../images/home-desktop.png)

### Histoire (`/story`)
Présente l'association : qui sont les Binioufous, ce qu'iels font, pourquoi, et comment les contacter. Sur ordinateur, cette page se présente comme un petit écran d'ordinateur rétro (thème "terminal") posé dans une scène 3D. Sur mobile, redirection automatique vers une version simplifiée en plein écran, sans le décor 3D (voir [[Utilisateurs/Mobile-vs-Ordinateur]]).

### Planning (`/schedule`)
Calendrier mois par mois des répétitions et concerts. Sans connexion, **seuls les concerts** sont visibles (les répétitions restent réservées aux membres connecté·es, avec une note "connecte-toi pour voir plus"). Pour chaque date, un bouton "Ajouter à mon agenda" génère un lien direct vers Google Agenda, Outlook, ou un fichier `.ics` compatible avec la plupart des autres agendas. L'adresse du lieu est cliquable et ouvre Google Maps.

### Musique (`/music`)
Setlist du groupe : titre, artiste, éventuellement un lien YouTube. L'écoute audio directe est réservée aux comptes Binioufous/Administrateur·rice·s.

### Contact (`/contact`)
Formulaire de contact, plus les widgets d'adhésion/don HelloAsso.

### Rejoindre (`/join`)
Page pour se connecter à un compte existant, ou créer un nouveau compte (inscription). Voir [[Utilisateurs/Roles]] pour le détail du parcours d'inscription et de validation.

## Devenir membre

### Inscription (`/register`)
Formulaire volontairement minimal : pseudo, email, mot de passe. Rien d'autre n'est demandé à ce stade, l'identité, l'instrument, l'adhésion se complètent après coup.

À la validation du formulaire :
1. Le compte est créé, sans aucun rôle, en attente de validation.
2. Connexion automatique : direct sur `/desk/profile`, pas besoin de se reconnecter.
3. Un mail part vers l'équipe (nouvelle inscription en attente), un autre vers toi une fois ton compte accepté.

**La connexion elle-même n'est jamais bloquée** par l'attente de validation : tu peux te connecter, compléter ton profil et naviguer sur `/desk` avant même la validation. Un bandeau "compte en cours de vérification" reste affiché en attendant.

### Compléter son profil (`/desk/profile`)
Tout est facultatif à ce stade : prénom, nom, genre, date de naissance, ville, pays, instrument (avec un champ libre si "Autre"), photo de profil. C'est aussi ici que se change le mot de passe, et pour les comptes admin, que se configure la 2FA.

### Validation et rôles
Voir le détail complet dans [[Utilisateurs/Roles]] : la validation par un·e admin et l'attribution d'un rôle sont deux étapes séparées.

## Le tableau de bord (`/desk`)

Page d'accueil une fois connecté·e. Le contenu affiché dépend du rôle le plus "haut" du compte (admin > binioufous > simple), pas un cumul de tout ce que le compte pourrait voir :
- **Admin** : listes complètes (admins, comptables, binioufous, simples) avec actions (éditer, promouvoir, rétrograder), compteur d'inscriptions en attente.
- **Binioufous** (sans admin) : liste des autres binioufous, en lecture seule.
- **Simple** : message d'accueil, invitation à rejoindre les listes de diffusion.

La navbar membre donne accès selon le rôle à : Dossiers, Covoiturage, Musique, Planning, Histoire, Notes, Profil, Déconnexion. Sur mobile, elle se replie derrière un bouton hamburger.

## Le gestionnaire de fichiers (`/desk/files`)

Façon "Drive", dossiers et fichiers organisés en 4 espaces cloisonnés par rôle :

| Espace | Qui peut lire | Qui peut écrire (créer/déposer/déplacer/supprimer) |
|---|---|---|
| Musique | Binioufous, Admin | Binioufous, Admin |
| Administratif | Admin | Admin |
| Comptabilité | Comptable, Admin | Comptable, Admin |
| Autre | Binioufous, Admin | **Admin seul** |

Le lien "Dossiers" de la navbar mène directement au seul espace accessible s'il n'y en a qu'un, ou à un hub de sélection à partir de deux.

Fonctionnalités communes aux 4 espaces (si tu as le droit d'écrire) : création de dossier en un clic, dépôt de fichiers (glisser-déposer ou clic, plusieurs à la fois), recherche par nom (récursive, sur tout l'espace), tri (nom/date/taille), multi-sélection avec actions groupées (déplacer, supprimer), déplacement par glisser-déposer ou clic à clic, et une corbeille avec restauration.

## Musique

Deux endroits distincts, à ne pas confondre :

- **`/music`** (page publique) : la setlist, cliquer sur un morceau charge sa piste audio dans le lecteur (réservé Binioufous/Admin).
- **Gérer la setlist** (`/desk/files/music/setlist`) : ajouter/éditer/supprimer un morceau, réordonner, lier un dossier de fichiers déjà créé dans l'espace Musique. Une étoile permet de marquer un morceau favori, et une bascule "je joue cette partie" indique qui joue quoi sur chaque enregistrement.

## Comptabilité (rôle Comptable ou Administrateur·rice)

Trois onglets sous `/desk/files/accounting` :

- **Relevés** : le gestionnaire de fichiers générique, pour les relevés bancaires et justificatifs.
- **Devis & Factures** : création avec lignes multiples (libellé, prix, quantité), génération d'une facture à partir d'un devis existant, page imprimable (impression navigateur, pas de PDF généré côté serveur). Une fiche client réutilisable préremplit nom/adresse/contact.
- **Trésorerie** : journal recettes/dépenses avec solde calculé automatiquement, rattachement facultatif à un devis/une facture.

## Planning et covoiturage

- **`/schedule`** : voir plus haut. Édition réservée aux admins.
- **`/desk/carpool`** : covoiturage pour un événement à venir, ouvert à tout compte connecté sans rôle particulier. Un·e membre propose un trajet (lieu de départ, places disponibles, heure si différente de l'événement), les autres rejoignent/quittent en un clic tant qu'il reste de la place. Suppression réservée au conducteur·rice ou à un·e admin.

## Page Histoire (`/story`)

Contenu éditorial en sections Markdown, gérées par un·e admin sur `/admin/story` (création, édition avec aperçu live, suppression, réordonnancement). Rendu sur `/story` dans une "minisite" façon terminal rétro.

## Administration (rôle Administrateur·rice)

Tout sous `/admin/*` :

- **Validation des inscriptions** (`/admin/valid`) : valider (sans attribuer de rôle) ou refuser (supprime le compte) une inscription en attente.
- **Fiche utilisateur·rice** (`/admin/user/{...}`) : édition du profil, boutons de promotion (admin/comptable/binioufous, seulement pour les rôles qu'il n'a pas déjà), retrait de rôle.
- **Gestion du planning** (`/admin/event`) : CRUD des dates affichées sur `/schedule`.
- **Édition de la page Histoire** (`/admin/story`) : contenu éditable en Markdown, avec aperçu en direct.
- **Notes de bureau** (`/desk/notes`, accessible aussi aux comptables) : prise de notes Markdown, privées par défaut ou partagées en lecture seule avec les autres admins/comptables. Export PDF (impression navigateur) pour l'ensemble des notes visibles.
- **Double authentification (2FA)** (`/desk/profile/2fa`) : activation optionnelle d'une 2FA par application (Google Authenticator, Aegis...) sur le compte admin. Désactivable à tout moment.

## Récapitulatif : qui peut faire quoi

Voir le tableau complet dans [[Utilisateurs/Roles]]. En résumé, du plus large au plus restreint :

1. **Personne (pages publiques)** : accueil, Histoire, concerts du planning, setlist musique (sans écoute), contact.
2. **Compte simple (connecté, sans rôle)** : tout `/desk` sauf les espaces réservés, covoiturage.
3. **Binioufous** : + fichiers Musique, écoute audio, espace Autre en lecture.
4. **Comptable** : + fichiers Comptabilité, notes de bureau.
5. **Administrateur·rice** : tout, sans exception.
