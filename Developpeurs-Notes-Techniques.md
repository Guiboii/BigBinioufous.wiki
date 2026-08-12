# Notes techniques transverses

> Section [[Developpeurs-Stack-et-Installation|Développeurs]]. Gotchas qui ne rentrent dans aucune page dédiée, à connaître avant de toucher au frontend ou à la CI.

## AssetMapper

- `composer require symfony/asset-mapper` a remplacé Webpack Encore le 2026-08-05. Zéro build JS : les assets sont servis directement par Symfony depuis `assets/`, en dev comme en prod (`asset-map:compile` en prod).
- Dépendances JS déclarées dans `importmap.php` (racine), installées/mises à jour via `php bin/console importmap:require <package>` (téléchargées dans `assets/vendor/`, gitignoré).
- **Piège** : `importmap:require <lib>` résout par défaut la dernière version du package. Pour ce projet, `bootstrap` et `three` doivent rester épinglés à d'anciennes versions (`bootstrap@^4.6`, `three@0.128.0`) car le code utilise leurs anciennes API (Bootstrap 4 `data-toggle`, Three.js `PlaneBufferGeometry`/`sRGBEncoding`). Toujours vérifier après un `importmap:require` que la version résolue est compatible avant de committer.
- **Fichiers binaires référencés en JS** (`.gltf`, images) : AssetMapper ne sert que l'URL hashée exacte, pas le chemin logique brut (`/assets/mascotte/x.gltf` → 404, il faut `/assets/mascotte/x-HASH.gltf`). Solution : `window.BB_ASSETS` est injecté dans `templates/base.html.twig` via `{{ asset('chemin/fichier') }}` pour chaque binaire utilisé en JS vanilla. Pour un nouveau binaire, l'ajouter des deux côtés.
- **Toute lib chargée en CDN sans version dans l'URL résout la dernière release** : déjà vu pour wavesurfer.js (`<script src="https://unpkg.com/wavesurfer.js">` chargeait la 7.x, réécriture complète en modules ES sans l'API globale `WaveSurfer.create()` qu'utilise `Player.js`, donc le lecteur audio ne fonctionnait pas du tout). Toujours épingler une version explicite dans l'URL CDN.

## Un seul `{{ importmap(...) }}` par page rendue

Un document HTML n'accepte qu'un seul `<script type="importmap">` valide, un 2e/3e sur la même page peut être ignoré ou rendre incomplet celui réellement utilisé. Bug trouvé le 2026-08-10 sur `/join` : `join/login.html.twig`/`join/launch.html.twig` étendaient `popup.html.twig` (document complet avec son propre `importmap()`) tout en étant `{{ include() }}`-ées **inline** dans une page qui appelait déjà `importmap()` via `base.html.twig` : CSS de la page cassée de façon intermittente, difficile à reproduire (`ctrl+F5` la révélait, un rechargement normal avec cache navigateur pouvait la masquer).

**Règle** : un template destiné à être inclus dans une page qui étend déjà `base.html.twig` ne doit jamais lui-même `extends` un document Twig complet (`base.html.twig`/`popup.html.twig`), seulement des fragments. Voir [[Developpeurs-Composants]] pour le composant `form-dialog` qui a remplacé ce pattern cassé.

## Cadrage d'un overlay 2D sur une scène 3D (story/schedule/music)

Plusieurs pages (`/story`, `/schedule`, `/music`) posent du contenu 2D (DOM classique) par-dessus une scène Three.js à caméra fixe : un `<div>`/`<iframe>` censé coïncider avec un écran/cadre du modèle 3D. Le rendu 3D suit la taille de la fenêtre, donc la position/taille à l'écran du modèle change avec la fenêtre.

**Méthode "mesure empirique + vw/vh"** (page Histoire) : suffisante quand la fenêtre change de taille mais reste dans une gamme de ratios proche de celle testée.
1. Screenshot Playwright à une taille de référence connue.
2. Scanner les pixels du PNG (script Python + PIL) pour trouver la frontière réelle du cadre/écran du modèle 3D.
3. Comparer à la position/taille réelle du `<div>` overlay via `getBoundingClientRect()`.
4. Recalibrer le CSS en `vw`/`vh`.
5. Revérifier avec un nouveau screenshot + scan pixel après coup, à plusieurs tailles.

**Méthode "vraie projection 3D→2D"** (page Musique, depuis le 2026-08-10 après-midi) : robuste à tout ratio de fenêtre, à privilégier désormais dès qu'une page a déjà cassé une fois en vw/vh. Une caméra en perspective a un champ de vision **vertical** fixe mais un champ de vision **horizontal** qui dépend du ratio (`tan(hFov/2) = tan(vFov/2) * aspect`), donc un simple `vw` suppose à tort une mise à l'échelle linéaire.
1. Mesurer au pixel près le rectangle cible sur un rendu de référence, overlay masqué.
2. Exposer temporairement `scene`/`camera`/`raycaster` et faire un raycast caméra→modèle pour récupérer le point 3D réel sur la surface.
3. Coder ces points comme constantes monde et écrire `projectPoint(x,y,z)` = `Vector3.project(camera)` puis conversion NDC→px.
4. Appliquer position/taille en JS, recalculée à l'init **et** à chaque `resize`. **Piège** : `Vector3.project(camera)` utilise `camera.matrixWorldInverse`, recalculée seulement par un rendu : appeler `camera.updateMatrixWorld()` explicitement si l'appel a lieu avant la 1re frame.
5. Les éléments repositionnés en JS doivent porter leur propre `z-index` (sinon ils peuvent se retrouver sous le `<canvas>` WebGL).
6. Revérifier à plusieurs ratios très différents, avec redimensionnement dynamique en plus du reload.

Sur `/schedule`, toujours pas revérifié à ce jour : probablement le prochain endroit où appliquer directement la méthode "vraie projection".

## Branches & CI

- `main_2026` sert de branche principale de travail (pas de droits de push direct sur `master` pour tou·te·s) ; la CI cible donc `main_2026` **et** `master`.
- `.github/workflows/pipeline.yml` : un seul fichier, jobs enchaînés via `needs:` (lint → sécurité → déploiement) :
  - `lint-php-twig` / `lint-js` : PHP-CS-Fixer + Twig-CS-Fixer / ESLint, sur chaque push (toutes branches) et PR vers `main_2026`/`master`
  - `npm-audit` (sur push) / `dependency-review` (sur PR) : dépendent des jobs de lint, seuil `--audit-level=high` / `fail-on-severity: high`
  - job `deploy` (push sur `master` uniquement) : SSH au VPS, `git pull`, `composer install --no-dev`, migrations, `asset-map:compile`, `cache:clear`
- Dependabot est actif sur ce repo : vérifier si une PR Dependabot existe déjà avant de monter une dépendance à la main.

## Accessibilité : méthode de vérification

Objectif du projet : accessibilité **maximale**, pas juste le minimum légal (détail des règles dans [[Developpeurs-Style-UI]]). Vérification des couleurs par simulation de daltonisme (protanopie/deutéranopie/tritanopie/achromatopsie) : filtre SVG `feColorMatrix` appliqué en `filter: url(#id)` sur `<html>` + screenshot Playwright pour comparer. Exemple visuel : [[Utilisateurs-Captures-Ecran]].
