# Rôles utilisateurs

> Section [[Utilisateurs/Fonctionnalites|Utilisateur·rice·s]]. Version pour s'y retrouver côté utilisation du site. Le détail technique (routes, code) est dans [[Developpeurs/Roles]].

Sur le site des Binioufous, un compte peut avoir plusieurs rôles en même temps : ce ne sont pas des statuts exclusifs, mais des permissions qui s'additionnent. Par exemple, une personne peut être à la fois administratrice **et** Binioufous.

## Les 3 rôles (+ le compte "simple")

| Rôle | Débloque |
|---|---|
| (aucun rôle, compte "simple") | Tout `/desk` : profil, mot de passe, covoiturage. Un compte connecté n'a pas besoin d'un rôle particulier pour ça. |
| **Binioufous** | + espace fichiers Musique en lecture/écriture (partitions, enregistrements, choix des voix jouées), écoute audio sur `/music`, espace "Autre" en lecture. |
| **Comptable** | + espace fichiers Comptabilité (relevés, devis, factures, trésorerie), notes de bureau. |
| **Administrateur·rice** | Tout : gestion des comptes et des rôles, validation des inscriptions, planning, contenu de la page Histoire, espace "Autre" en écriture, notes de bureau, 2FA disponible sur le compte. |

Aucun rôle n'"écrase" un autre : un compte administrateur·rice qui est aussi Binioufous garde les deux, et voit les deux ensembles de fonctionnalités (avec un affichage qui évite les doublons sur le tableau de bord).

## Comment obtenir un rôle

Contrairement à une ancienne version du site, **le rôle Binioufous ne se choisit plus à l'inscription** : le formulaire (page Rejoindre) ne demande qu'un pseudo, un email et un mot de passe, rien d'autre.

1. **Inscription** (`/register`) : compte créé, mais **en attente de validation** et **sans aucun rôle** pour l'instant. Connexion automatique dès l'inscription : pas besoin de se reconnecter.
2. **La connexion elle-même n'est jamais bloquée** par l'attente de validation : tu peux te connecter, compléter ton profil et naviguer sur `/desk` avant même d'être validé·e. Seuls la visibilité dans les listes de membres et l'accès aux espaces réservés en dépendent. Un bandeau "compte en cours de vérification" reste affiché sur `/desk` en attendant.
3. **Validation par un·e administrateur·rice** : les inscriptions en attente apparaissent dans l'espace admin (`/admin/valid`). Un clic sur "Valider" passe le compte en validé, **sans attribuer aucun rôle** à ce stade. Un clic sur "Refuser" supprime le compte en attente.
4. **Devenir Binioufous** : décision séparée, à tout moment, via le bouton "Passer Membre"/"Retirer Membre" visible sur les listes de `/desk` (indépendant de la validation du compte).
5. **Devenir administrateur·rice ou comptable** : ces deux rôles ne se demandent jamais à l'inscription. Ils s'obtiennent uniquement par une promotion manuelle décidée par un·e admin déjà en place, depuis la fiche détaillée du compte (`/admin/user/{...}`).
6. **Retrait d'un rôle** : possible depuis la même fiche, à tout moment.

## À savoir

- Les rôles **Administrateur·rice** et **Comptable** ne peuvent jamais être choisis à l'inscription : ils s'obtiennent uniquement par une promotion manuelle décidée par un·e admin déjà en place.
- Le lien "Dossiers" dans le menu emmène directement vers l'unique espace accessible si le compte n'a accès qu'à un seul (par exemple un Binioufous simple va directement dans l'espace Musique), et vers un écran de choix seulement à partir de 2 espaces accessibles.
- Un compte administrateur·rice peut activer une double authentification (2FA) optionnelle sur son propre compte, via une application comme Google Authenticator ou Aegis (`/desk/profile/2fa`).
