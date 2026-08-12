# Rôles utilisateurs

> Section [[Utilisateurs-Fonctionnalites|Utilisateur·rice·s]]. Version pour s'y retrouver côté utilisation du site. Le détail technique (routes, code) est dans [[Developpeurs-Roles]].

Sur le site des Binioufous, un compte peut avoir plusieurs rôles en même temps : ce ne sont pas des statuts exclusifs, mais des permissions qui s'additionnent. Par exemple, une personne peut être à la fois administratrice **et** Binioufous.

## Les 6 rôles

| Rôle | Ce que ça donne |
|---|---|
| **Administrateur·rice** | Accès complet : gestion des comptes, des rôles, du planning, de la musique, de la page Histoire, et des 3 espaces de fichiers (Musique, Administratif, Comptabilité). |
| **Comptable** | Accès à l'espace comptabilité. |
| **Binioufous** | Membre actif de l'association : accès à l'espace de fichiers Musique (partitions, enregistrements, choix des voix jouées). |
| **Membre** | Statut d'adhérent·e sans accès particulier à un espace de fichiers. |
| **Simple utilisateur·rice** | Statut le plus basique, pour les personnes qui veulent juste suivre l'actualité ou utiliser les partitions publiques sans cotiser. |
| **Utilisateur·rice** (implicite) | Donné automatiquement à tout compte créé, ne donne accès qu'aux pages générales de l'espace membre (tableau de bord, profil). |

Aucun rôle n'"écrase" un autre : un compte administrateur·rice qui est aussi Binioufous garde les deux, et voit les deux ensembles de fonctionnalités (avec un affichage qui évite les doublons sur le tableau de bord).

## Comment obtenir un rôle

1. **Inscription** (page Rejoindre) : la personne choisit un souhait parmi 3 : *Binioufous*, *Membre* ou *Simple utilisateur·rice*. Le compte est créé mais **en attente de validation**, sans aucun rôle particulier pour l'instant.
2. **Es-tu déjà adhérent·e ?** : au début du formulaire d'inscription, une question distincte permet d'indiquer si la cotisation HelloAsso a déjà été payée (avec le numéro de carte d'adhérent·e), ou de payer directement sa cotisation, ou de choisir un profil "Un grand fan !!" sans cotisation (verrouille alors le souhait sur "Simple utilisateur·rice").
3. **Validation par un·e administrateur·rice** : les inscriptions en attente apparaissent dans l'espace admin. Un souhait "Simple" est validé automatiquement dès la création du compte ; les souhaits "Binioufous" et "Membre" attendent qu'un·e admin clique sur "Valider", ce qui attribue le rôle demandé.
4. **Refus** : un·e admin peut aussi refuser une inscription en attente, ce qui supprime le compte (jamais validé, donc rien à conserver).
5. **Promotion manuelle** : à tout moment, un·e administrateur·rice peut ajouter un rôle supplémentaire à un compte existant (par exemple "Faire administrateur·rice" ou "Faire comptable") depuis la fiche du membre, indépendamment de son souhait d'origine à l'inscription.
6. **Retrait d'un rôle** : possible depuis la même fiche, sauf pour le rôle "Utilisateur·rice" de base qui reste toujours présent tant que le compte existe.

## À savoir

- Les rôles **Administrateur·rice** et **Comptable** ne peuvent jamais être choisis à l'inscription : ils s'obtiennent uniquement par une promotion manuelle décidée par un·e admin déjà en place.
- Le lien "Dossiers" dans le menu emmène directement vers l'unique espace accessible si le compte n'a accès qu'à un seul (par exemple un Binioufous simple va directement dans l'espace Musique), et vers un écran de choix seulement à partir de 2 espaces accessibles.
