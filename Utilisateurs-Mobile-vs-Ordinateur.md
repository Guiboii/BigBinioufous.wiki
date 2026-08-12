# Mobile vs ordinateur

> Section [[Utilisateurs-Fonctionnalites|Utilisateur·rice·s]]. Le site a été pensé d'abord pour l'ordinateur (grandes scènes 3D), avec des adaptations dédiées pour le mobile plutôt qu'un simple redimensionnement. Captures d'écran comparatives : [[Utilisateurs-Captures-Ecran]].

## Pourquoi des versions différentes

Plusieurs pages du site (Accueil, Histoire, Planning, Musique) reposent sur une scène en 3D (mascotte, meubles, décor). Sur un petit écran, cette scène deviendrait minuscule, difficile à lire et lourde à charger pour rien (données, batterie). Plutôt que de simplement rétrécir la même page, le site bascule vers des versions dédiées en dessous d'une largeur d'écran d'environ 700px.

## Ce qui change concrètement

### Page Histoire
- **Ordinateur** : la page se présente comme un petit "écran" (fenêtre façon terminal rétro, dans un décor "bureau") posé dans la scène 3D, avec la mascotte et le décor autour.
- **Mobile** : redirection automatique vers la version "minisite" seule, en plein écran, sans le décor 3D. Une petite barre de navigation (Accueil / Musique / Planning / Rejoindre) apparaît en haut pour continuer à circuler sur le site, absente en version "encastrée" dans la page ordinateur. Une note "vue simplifiée pour mobile" rappelle que la version complète avec décor 3D est disponible sur ordinateur.

### Page Musique
- **Ordinateur** : le lecteur audio et la liste des morceaux sont positionnés par-dessus le meuble 3D (un vieux radio-cassette).
- **Mobile** : la scène 3D n'est pas chargée du tout ; le lecteur et la playlist s'affichent en disposition normale (DOM classique), avec la même bannière "vue simplifiée pour mobile".

### Page Planning
- **Ordinateur** : calendrier et liste d'événements affichés à côté de la scène 3D.
- **Mobile** : la scène 3D est également désactivée ; le calendrier passe **avant** la liste d'événements (plus utile pour se repérer avant de dérouler la liste), un seul défilement de page au lieu de plusieurs imbriqués.

### Page Rejoindre
- **Ordinateur** : boutons "Se connecter"/"Rejoindre" avec texte complet.
- **Mobile** : mêmes boutons mais réduits à l'icône seule (le texte reste présent pour les technologies d'assistance, juste masqué visuellement), pour ne pas déborder sur le petit écran.

### Menus de navigation (navbar publique et espace membre)
- **Ordinateur** : barre horizontale fixe en haut de l'écran, tous les liens visibles en permanence.
- **Mobile** : bouton "menu" (hamburger) qui ouvre un panneau dépliant avec tous les liens ; se ferme avec la touche Échap ou en le refermant manuellement.

## Ce qui ne change pas

Les fonctionnalités elles-mêmes (musique jouable, dossiers, planning, inscription...) sont les mêmes des deux côtés : seule la présentation change pour rester lisible et utilisable sur petit écran.
