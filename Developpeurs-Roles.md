# Rôles utilisateurs (référence technique)

> Section [[Developpeurs-Structure-du-projet|Développeurs]]. Voir aussi [[Developpeurs-Securite]] pour le détail technique de `access_control`, et [[Utilisateurs-Roles]] pour la version côté utilisateur·rice.

Référence à jour (2026-08-11) de tous les rôles, de ce que chacun donne accès à faire, et de comment un compte peut cumuler plusieurs rôles.

## Les 6 rôles

| Rôle | Description (`Role::$description` en base) | Comment on l'obtient |
|---|---|---|
| `ROLE_ADMIN` | Administrator | Jamais via l'inscription. Accordé manuellement par un admin (`AdminController::addAdminRole`, bouton "Faire administrateur·rice" sur `/admin/user/{slug}`). |
| `ROLE_COMPTA` | Accountant | Jamais via l'inscription. Accordé manuellement par un admin (`AdminController::addAccountantRole`, bouton "Faire comptable"). |
| `ROLE_BINIOUFOUS` | Binioufous | Soit choisi comme souhait (`wish`) à l'inscription puis validé par un admin, soit accordé manuellement à tout moment par un admin (bouton "Faire binioufous" sur `/admin/user/{slug}`, indépendamment du souhait d'origine). |
| `ROLE_MEMBER` | Member | Choisi comme souhait à l'inscription et accordé à la validation par un admin. Peut aussi être accordé manuellement à tout moment. |
| `ROLE_SIMPLE` | Simple | Choisi comme souhait à l'inscription et accordé à la validation. Peut aussi être accordé manuellement à tout moment. |
| `ROLE_USER` | User | Implicite : `User::getRoles()` l'ajoute toujours en dur, en plus des rôles réellement stockés en base. Jamais retirable (pas de bouton "poubelle"). |

**Les rôles sont cumulatifs et indépendants**, pas un statut unique : un compte peut avoir `ROLE_ADMIN` + `ROLE_COMPTA` + `ROLE_BINIOUFOUS` en même temps (cas du compte `admin@admin.com` des fixtures). Il n'existe aucune hiérarchie ni exclusion en base ; la notion de "priorité" n'existe que dans l'affichage de certaines pages (voir plus bas).

## Qui a accès à quoi

Basé sur `config/packages/security.yaml` (`access_control`, seule couche de contrôle d'accès basée sur les rôles) :

| Zone / route | Rôle(s) requis | Notes |
|---|---|---|
| `/`, `/story`, `/story/mini`, `/schedule`, `/schedule/event/{id}.ics` | public | Pages vitrines, aucune restriction. |
| `/music`, `/music/{id}` | public | Catalogue en lecture, y compris pour un visiteur non connecté. |
| `/music/new`, `/music/{id}/edit`, `/music/{id}` en `DELETE`, `/music/{id}/voice` | `ROLE_ADMIN` | |
| `/music/quick-upload` | `ROLE_BINIOUFOUS` (ou `ROLE_ADMIN`) | |
| `/join`, `/login`, `/logout`, `/register`, `/locale/{locale}` | public | Flux pré-connexion. |
| `/desk`, `/desk/profile`, `/desk/update-password`, `/desk/files` (hub) | `ROLE_USER` | Tout compte connecté, validé ou non. Le hub `/desk/files` est atteignable par n'importe quel `ROLE_USER`, mais n'affiche une carte que pour les espaces auxquels le compte a vraiment accès. |
| `/desk/files/music/*` | `ROLE_BINIOUFOUS` ou `ROLE_ADMIN` | Lecture et écriture soumises à la même règle. |
| `/desk/files/admin/*` | `ROLE_ADMIN` | |
| `/desk/files/accounting/*` | `ROLE_COMPTA` ou `ROLE_ADMIN` | |
| `/accountant` | `ROLE_COMPTA` | |
| `/admin/*` | `ROLE_ADMIN` | |

## Comportement des comptes multi-rôles

Deux logiques différentes cohabitent dans le projet, pas interchangeables :

- **Cumul (OR)**, utilisé pour `/desk/files/*` et le hub `/desk/files` : chaque espace/carte a sa propre condition `is_granted('ROLE_X') or is_granted('ROLE_ADMIN')`, évaluée indépendamment. Un compte avec plusieurs rôles voit simplement plusieurs cartes/espaces.
- **Priorité (une seule branche)**, utilisé sur `/desk` : un seul bloc de contenu s'affiche, celui du rôle le plus "haut" (admin > binioufous > membre > simple). Le bloc admin contient déjà la liste des binioufous, donc un compte admin+binioufous ne voit pas deux fois le contenu binioufous.

  **Bug corrigé le 2026-08-11** : avant, `/desk` bouclait sur `app.user.roles` et évaluait le if/elseif à *chaque* rôle du compte plutôt qu'une seule fois. Résultat : "Les Binioufous" s'affichait deux fois pour un compte admin+binioufous. Remplacé par une évaluation unique.

## Comment un rôle est attribué (flux détaillé)

1. **Inscription** (`/register`) : choix d'un souhait (`User::$wish`), une des 3 valeurs `Binioufous`/`Member`/`Simple`. Compte créé avec `validation = false` et **aucun rôle** (à part `ROLE_USER` implicite).
2. **Le compte apparaît en attente** sur `/admin/valid` (`UserRepository::findUnvalids()`).
3. **Un admin valide** (`/admin/{wish}/{slug}/valid`) : `AdminController::validUser()` attribue le rôle correspondant au souhait **et** passe `validation` à `true`, dans la même action.

   **Bug corrigé le 2026-08-11** : avant, une case "Valider l'utilisateur ?" ne contrôlait en réalité que `validation`, jamais l'attribution du rôle (accordée inconditionnellement au submit). Un admin validant sans cocher obtenait un membre avec son rôle actif mais `validation` resté à `false`. Case retirée : un seul bouton "Valider" qui fait les deux choses.
4. **Refuser une inscription en attente** : `AdminController::refuseUser()` supprime purement et simplement le compte.
5. **Promotion manuelle** (`/admin/user/{slug}`) : ajoute le rôle directement, sans passer par le souhait d'origine.
6. **Retirer un rôle** : `AdminController::removeUserRole()` (sauf `ROLE_USER`).

## Points d'attention

- **`/music/{id}` affiche un lien "modifier" et un formulaire de suppression à tout le monde**, y compris un visiteur anonyme, alors que les routes derrière sont réservées à `ROLE_ADMIN`. Cliquer dessus sans le rôle renvoie un 403, mais rien dans le template ne les masque. Pas corrigé, à garder en tête si une passe UI/UX est faite sur `/music`.
- Le hub `/desk/files` est atteignable par tout `ROLE_USER`, y compris un compte sans accès à aucun espace : la page s'affiche simplement sans carte plutôt que de renvoyer un 403. Comportement volontaire, pas un bug.
