# Frontend / style / UX-UI : pour s'y retrouver vite

> Section [[Developpeurs/Structure-du-projet|Développeurs]]. Cette page couvre à la fois les conventions de code frontend et les choix UX/UI (icônes, couleurs, accessibilité). Voir aussi [[Developpeurs/Notes-Techniques]] pour le cadrage des overlays 2D sur les scènes 3D.

Pas de design system formalisé au sens strict, mais `assets/main/app.css` a un vrai jeu de variables de couleurs (`:root { --bb-* }`) à réutiliser. Reste un mélange **Bootstrap 4 + classes maison**, avec deux systèmes d'icônes différents.

## Icônes : deux systèmes (Font Awesome retiré le 2026-08-11)

| Système | Installé comment | Utilisé où | Syntaxe |
|---|---|---|---|
| **Remixicon** | `importmap:require remixicon/fonts/remixicon.css`, importé dans `assets/main/app.js`, dispo partout où l'entry `app` est chargée (= toutes les pages) | Partout : navbar publique et navbar/listes desk-admin, variante **`-fill`** (plus contrastée que `-line`) sur les icônes accompagnées de texte | `<i class="ri-home-4-fill" aria-hidden="true"></i>` |
| **Bootstrap Icons** | package **pas installé du tout** : le SVG de chaque icône a été copié-collé à la main directement dans les templates | Le burger menu du header public (`bi bi-list`), les boutons du lecteur audio (play/pause/stop/loop) | `<svg class="bi bi-play-fill" ...>...path...</svg>` (markup SVG brut) |

**Piège** : mettre `<i class="bi bi-xxx">` ne fonctionnera pas : Bootstrap Icons n'est chargé nulle part comme police d'icônes, il faut copier le SVG complet depuis [bootstrap-icons](https://icons.getbootstrap.com/).

→ Pour une nouvelle icône : **Remixicon** partout (catalogue sur [remixicon.com](https://remixicon.com/)), y compris desk/admin. Ne touche au SVG Bootstrap Icons que si tu modifies le lecteur audio ou le burger menu.

**Historique** : `@fortawesome/fontawesome-free` (desk/admin jusqu'au 2026-08-11) n'a en réalité jamais fonctionné : seul le fichier de base avait été vendorisé, sans le vrai mapping glyphe→caractère. Carré vide affiché à la place de chaque icône. Plutôt que compléter le vendoring, tout le desk/admin est passé à Remixicon (déjà fonctionnel côté navbar publique).

## CSS : `assets/main/app.css`

Pas de SCSS, mais un jeu de variables CSS natives (`:root`) à réutiliser plutôt que ressortir un hex :

| Variable | Hex | Usage |
|---|---|---|
| `--bb-gold` | `#F2B233` | Couleur signature du site (fond `body`, accents, texte clair) |
| `--bb-gold-pale` | `#FBDB7C` | Texte/accents sur fond vert foncé (navbar) |
| `--bb-gold-rgb` | `242, 178, 51` | Pour composer un `rgba(var(--bb-gold-rgb), <alpha>)` |
| `--bb-green-deep` | `#0F352C` | Vert le plus foncé (hover boutons, `.text-green`) |
| `--bb-green-mid` | `#1F6652` | Vert "normal" du site (liens, panneau navbar, formulaires) |
| `--bb-red` | `#BC2727` | Rouge du site (danger/refus, navbar admin) |
| `--bb-red-dark` | `#9E0000` | Rouge plus foncé (hover, overlays de chargement, `.text-redwall`) |
| `--bb-ink` | `#16140F` | Quasi-noir de la palette (icônes sur fond clair) |
| `--bb-white` | `#FFFFFF` | Blanc, texte sur fond rouge/vert (voir Gotcha contraste) |
| `--bb-border-dark` | `#23272B` | Bordure sombre des formulaires |

Classes maison notables (à réutiliser plutôt que recréer) :
- `.btn-red` / `.btn-green` : boutons custom (pas les boutons Bootstrap `.btn-primary`)
- `.bg-yellow`, `.text-redwall` / `.text-green` / `.text-yellow`
- `.avatar` / `.avatar-medium` : photos de profil rondes
- `.centered` : flex center rapide
- `.red-hover` / `.green-hover` : effet hover générique (texte blanc au survol)

`.bg-red`, `.bg-green`, `.bg-red-light`, `.yellow-hover`, `.device-orientation` ont existé mais n'étaient référencés nulle part : supprimés le 2026-08-10 (ne pas les recréer sans vérifier qu'il y a un vrai usage).

Police d'affiche **Bungee** (Google Fonts) pour les libellés de la navbar publique. Le reste du site n'a pas de police custom, **sauf la minisite Histoire**.

Grille : classes Bootstrap standard (`container`, `row`, `col-*`).

### Cas à part : la minisite Histoire (`assets/story/minisite.css`)

**Piège** : cette page a sa **propre** palette (`--term-*`), différente de `--bb-*` ci-dessus. Ne pas confondre les deux en copiant une couleur d'un fichier vers l'autre.

`templates/story/minisite.html.twig` n'étend pas `base.html.twig` : page HTML autonome, sans AssetMapper (CSS et police Google Fonts `VT323`/`IBM Plex Mono` chargées en `<link>` manuel dans son propre `<head>`). Design terminal rétro, variables `--term-*` déclarées dans `assets/story/minisite.css`.

**Cette page a 2 rôles distincts** :
1. Contenu affiché dans l'iframe `#miniSite` sur l'écran 3D de `/story` (desktop, ≥700px).
2. Page à part entière quand `/story` redirige ici directement sur mobile (<700px).

Structure en "bureau + fenêtre" (rôle 1) plutôt qu'en plein écran : `.desktop` (dégradé, icônes CSS pures via `clip-path`) sert de fond, avec `.term-window` centrée dedans à 80% de la largeur/hauteur. `.taskbar` (bouton "start" + horloge + batterie décorative) est en dehors du flux flex de `.desktop`. Sous 700px, tout ce chrome disparaît et la fenêtre repasse en plein écran.

**Détection rôle 1 vs rôle 2** : un `<script>` synchrone en tête de `<head>` pose `window.self !== window.top ? 'is-embedded' : 'is-standalone'` comme classe sur `<html>`. `.site-nav` (petite navbar : "vue simplifiée" + liens Accueil/Musique/Planning/Rejoindre) n'est visible qu'en `.is-standalone`, jamais en `.is-embedded` (sinon retour au bug "page dans la page" déjà corrigé une fois).

Voir [[Utilisateurs/Mobile-vs-Ordinateur]] pour le point de vue utilisateur·rice de cette adaptation.

## JS/CSS : AssetMapper, un entry point par section

Pas de Webpack : `symfony/asset-mapper` (natif Symfony, zéro build Node en prod, cf. [[Developpeurs/Stack-et-Installation]]). Les entries sont déclarées dans `importmap.php` (racine) et appelées par chaque template via `{{ importmap([...]) }}` :

| Entry | Fichier source | Contenu |
|---|---|---|
| `app` | `assets/main/app.js` | jQuery, Bootstrap JS/CSS, Remixicon, `app.css` : chargé sur **toutes** les pages |
| `index` | `assets/mascotte/mascotte.js` | Mascotte 3D (Three.js + modèles `.gltf`) |
| `music` | `assets/music/music.js` (+ `Player.js`) | Lecteur audio wavesurfer.js **`@6.6.4` épinglé** (chargé en CDN, pas par AssetMapper) |
| `schedule` | `assets/schedule/schedule.js` | Page planning + éléments 3D |
| `story` | `assets/story/story.js` | Page histoire (scène 3D uniquement) |
| `join` | `assets/login/join.js` | Page login/register |

Three.js et ses modules (`GLTFLoader`, `OrbitControls`) viennent du package npm `three` via `importmap:require`, **épinglé à `0.128.0`**.

## Accessibilité

Objectif du projet : accessibilité **maximale**, pas juste le minimum légal. Sur toute nouvelle UI/couleur :
- Contraste texte : viser AAA (7:1) quand c'est atteignable sans dénaturer une couleur de marque, AA (4.5:1) en minimum absolu pour du texte normal, 3:1 pour du texte large (≥18.66px gras ou ≥24px normal). Calculer la luminance relative (formule WCAG), pas à l'œil.
- Ne jamais faire reposer la lisibilité sur la seule teinte : vérifié en simulant protanopie/deutéranopie/tritanopie/achromatopsie (filtre SVG `feColorMatrix` + screenshot Playwright). Voir un exemple de simulation dans [[Utilisateurs/Captures-Ecran]].
- Indicateur de focus clavier (`:focus-visible`) visible sur tout élément interactif, dans une couleur dédiée indépendante du reste de la palette.
- `assets/story/minisite.css` documente un exemple de palette pensée pour ça dès le départ (variables commentées avec leurs ratios de contraste) : référence pour les prochaines pages.

## Gotchas à retenir

- **Trois systèmes d'icônes ont cohabité** (voir plus haut, plus que deux depuis le retrait de Font Awesome) : ne pas mélanger les syntaxes, vérifier que la classe existe bien avant de l'utiliser.
- **Ne jamais superposer rouge et vert pour du texte sur un fond** (ou l'inverse) : plusieurs bugs de contraste corrigés le 2026-08-10, un cas allant jusqu'au texte totalement invisible (vert sur vert). Si tu ajoutes un état hover/actif avec un fond rouge ou vert, mets du texte blanc (`var(--bb-white)`) ou clair.
- Si tu ajoutes une couleur, réutilise une variable `--bb-*` existante plutôt que d'en inventer une nouvelle.
- **Toute lib chargée en CDN sans version dans l'URL résout la dernière release**, pas celle avec laquelle le code a été écrit (Bootstrap/Three.js via `importmap:require`, wavesurfer.js en CDN). Toujours épingler une version explicite. Détail dans [[Developpeurs/Notes-Techniques]].
