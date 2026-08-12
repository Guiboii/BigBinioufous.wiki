# Fonctionnalités

> Section [[Utilisateurs-Roles|Utilisateur·rice·s]]. Tour des pages et fonctionnalités du site. Voir des captures d'écran de chaque page dans [[Utilisateurs-Captures-Ecran]].

Le site des Binioufous a deux grandes parties : des **pages vitrines** visibles par tout le monde, et un **espace membre** réservé aux personnes connectées, avec des sections en plus selon le rôle (cf. [[Utilisateurs-Roles]]).

## Pages publiques (accessibles sans compte)

### Accueil
Page d'entrée du site, avec la mascotte 3D des Binioufous.

### Histoire
Présente l'association : qui sont les Binioufous, ce qu'iels font, pourquoi, et comment les contacter. Sur ordinateur, cette page se présente comme un petit écran d'ordinateur rétro (thème "terminal") posé dans une scène 3D. Sur mobile, elle s'affiche directement en plein écran, sans le décor 3D autour (voir [[Utilisateurs-Mobile-vs-Ordinateur]]).

### Planning
Liste les répétitions et concerts à venir, avec un vrai calendrier mois par mois : les jours avec un événement sont cliquables. Pour chaque date, un bouton "Ajouter à mon agenda" génère un lien direct vers Google Agenda, Outlook, ou un fichier `.ics` compatible avec la plupart des autres agendas (Apple Calendar, Thunderbird...). L'adresse du lieu est cliquable et ouvre Google Maps.

### Musique
Catalogue des morceaux du répertoire, écoutables directement sur la page (lecteur audio avec forme d'onde). Les téléchargements des fichiers sont réservés aux membres connecté·es.

### Rejoindre
Page pour se connecter à un compte existant, ou créer un nouveau compte (inscription). Voir [[Utilisateurs-Roles]] pour le détail du parcours d'inscription et de validation.

## Espace membre (connexion requise)

### Tableau de bord ("Espace membre")
Page d'accueil une fois connecté·e : liste des membres de l'association par rôle (administrateur·rice·s, comptables, Binioufous, membres, simples utilisateur·rice·s), et éventuellement un message "en attente de validation" si le compte n'a pas encore été validé par un·e admin.

### Dossiers
Gestionnaire de fichiers façon "Drive", avec un espace propre à chaque rôle :
- **Musique** (accessible aux Binioufous) : partitions, enregistrements, morceaux/voix favorites (possibilité de choisir la ou les voix que l'on joue sur chaque morceau, pour retrouver facilement qui joue quoi).
- **Administratif** (accessible aux administrateur·rice·s) : comptes-rendus, documents administratifs.
- **Comptabilité** (accessible aux comptables) : relevés et documents financiers.

Fonctionnalités communes aux 3 espaces : glisser-déposer pour uploader, création de dossiers, déplacement de fichiers/dossiers, suppression, mise en favori. Un compte qui n'a accès qu'à un seul espace y est envoyé directement depuis le menu, sans passer par un écran de choix inutile.

### Profil
Modification de ses informations personnelles (photo, ville, instrument...) et changement de mot de passe.

## Espace administration (rôle Administrateur·rice)

- **Validation des inscriptions** : liste des comptes en attente, avec possibilité de valider (attribue le rôle demandé) ou refuser (supprime le compte en attente).
- **Fiche utilisateur·rice** : consultation et modification des informations d'un membre, promotion à un rôle supplémentaire (administrateur·rice, comptable, Binioufous), retrait d'un rôle.
- **Gestion du planning** : création, modification et suppression des dates affichées sur la page Planning publique.
- **Gestion de la musique** : ajout/modification/suppression de morceaux, gestion des voix (parties instrumentales) associées à chaque morceau.
- **Édition de la page Histoire** : le contenu de la page Histoire est éditable en Markdown, avec un aperçu en direct.

## Espace comptabilité (rôle Comptable)

Accès à l'espace de fichiers Comptabilité (voir "Dossiers" ci-dessus). Les fonctionnalités de devis/factures/suivi de trésorerie ne sont pas encore développées (voir [[Developpeurs-Roadmap]] côté suivi du projet).
