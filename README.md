# Collector 971 : réinterprétation de la page d'accueil

> **Projet d'étude non officiel – réinterprétation pédagogique.**
> BUT MMI, parcours A (« En recherche d'alternance »), réalisé par ANICET Neidjah
> Ce projet n'est pas affilié à Collector 971. Il ne reprend ni le code, ni le logo, ni les visuels du site d'origine.

## Contexte

[Collector 971](https://collector971.com) est une boutique en ligne guadeloupéenne (Shopify) spécialisée dans les jeux de cartes à collectionner (TCG) : Pokémon, One Piece, Magic, Yu-Gi-Oh!. Elle vend aussi des cartes gradées, des figurines et des mangas importés du Japon.

L'objectif était de reprendre la page d'accueil en corrigeant ses défauts concrets, tout en restant proche de son univers : le rouge vif, le ton « temple du TCG » et l'ambiance sombre et néon.

## Ce qui a été amélioré

### 1. Lisibilité et accessibilité du bandeau d'accueil

| Avant | Après |
|---|---|
| Titre blanc posé sur une illustration très chargée, avec un voile noir à 15 % seulement. Le contraste descend jusqu'à **1,07:1** par endroits. | Titre sur un fond uni sombre (`#15131a`) : contraste de **18,4:1**. |
| Fautes dans le titre : « La réference du TCG aux antilles » | « La référence du TCG aux Antilles » |
| Deux `<h1>` sur la page (le logo et le titre) | Un seul `<h1>`. Les sections passent en `<h2>` et les produits en `<h3>`, dans l'ordre. |
| Image principale avec `alt=""` alors qu'elle porte le message | Les visuels sont faits en CSS et marqués `aria-hidden="true"` : aucune image n'a besoin de texte alternatif. |

### 2. Appel à l'action et expérience mobile

| Avant | Après |
|---|---|
| Aucun bouton dans le bandeau : sur mobile, le premier écran ne propose aucune action. | Deux boutons clairs : **Voir les précommandes** (principal) et **Cartes gradées** (secondaire). |
| Message de précommande coupé (« Précommandez les prochaines sorties TCG … ») | Message complet et concret : « Précommandes ouvertes : Règne Delta, One Piece OP-18, 30e anniversaire Pokémon ». |
| Bandeau en hauteur fixe qui occupe tout l'écran sur mobile | Grille sur 2 colonnes qui passe à 1 colonne sous 820 px. Le titre s'adapte à la largeur avec `clamp()`. |
| Nouveautés en grille fixe | Grilles en `auto-fill` / `minmax()` : le nombre de colonnes s'adapte sans media query. |
| — | En-tête fixe (`position: sticky`) avec un bouton « Boutique » toujours accessible. Gestion des encoches iPhone avec `env(safe-area-inset-*)`. |

### 3. Performance

| Avant | Après |
|---|---|
| Visuel principal en PNG d'environ **300 à 350 Ko**, source de 3840 px, sans chargement prioritaire | **0 image** : cartes, vignettes produits et panneaux sont faits en dégradés CSS. |
| 86 scripts chargés sur la page d'accueil | Aucun JavaScript : une seule page HTML avec une feuille de style intégrée. |
| — | Polices Google chargées avec `display=swap` : le texte s'affiche tout de suite, même avant le chargement de la police. |

### 4. Organisation du contenu

- **Nouveautés & précommandes** : chaque carte produit affiche un badge d'état (« Préco » ou « Épuisé »), un titre complet et le prix. Pour un produit épuisé, le bouton devient « Voir » et apparaît grisé.
- **Le temple du TCG** : les licences disponibles sont présentées en pastilles (One Piece, Pokémon, Magic, Weiss Schwarz, Yu-Gi-Oh!, Kayou).
- **Deux panneaux** mettent en avant les points forts de la boutique : les cartes gradées et les exclusivités du Japon (mangas, Weekly Shōnen Jump, celluloïds).
- **Bloc Instagram** à la place du formulaire de newsletter, puisque les sorties sont annoncées en premier sur Instagram.

### 5. Mode sombre

Les couleurs sont gérées avec des variables CSS (`--bg`, `--ink`, `--acc`…). La page suit automatiquement le réglage clair ou sombre du système (`prefers-color-scheme`). On peut aussi forcer un thème avec `data-theme="light"` ou `data-theme="dark"` sur la balise `<html>`.

## Charte graphique

| Rôle | Clair | Sombre |
|---|---|---|
| Fond | `#f6f3ee` | `#0f0d14` |
| Texte | `#15131a` | `#f3f0ea` |
| Accent (rouge) | `#e8402a` | `#ff5a40` |
| Accent secondaire (turquoise) | `#0e9f8e` | `#2dd4bf` |
| Or | `#c8901a` | `#f0b43c` |

Polices : **Bebas Neue** pour les titres et **Inter** pour le texte (Google Fonts, licence libre OFL).

## Points encore à corriger

Ces points ont été relevés en relisant le code. Ils sont à traiter avant le test WAVE et Lighthouse.

1. **Mention obligatoire absente de la page** : la phrase « Projet d'étude non officiel – réinterprétation pédagogique » doit être affichée tout en haut, au-dessus du bandeau rouge.
2. **Structure HTML incomplète** : il manque `<!DOCTYPE html>`, `<html lang="fr">` et `<head>`. Les balises `<meta>`, `<title>`, `<link>` et `<style>` sont actuellement dans le `<body>`. Lighthouse pénalisera l'absence de `lang`.
3. **Menu invisible sur mobile** : sous 820 px, la navigation est masquée (`display: none`) et rien ne la remplace. Il faut ajouter un menu burger, ou laisser le menu défiler horizontalement (le `overflow-x: auto` est déjà en place).
4. **Contraste des boutons rouges** : le texte blanc sur `#e8402a` atteint **4,04:1** (le seuil WCAG AA est de 4,5:1). Sur `#ff5a40` en mode sombre, il tombe à **3,09:1**. Il faut foncer le rouge des boutons, par exemple `#c4301c`, sans toucher au rouge décoratif. Même problème pour le lien « Tout afficher → » (`#e8402a` sur `#f6f3ee` = 3,65:1).
5. **Boutons « Ajouter » ambigus** : un lecteur d'écran entend cinq fois « Ajouter » sans savoir de quel produit il s'agit. Il faut ajouter un texte masqué ou un `aria-label`, par exemple `aria-label="Ajouter le Bundle Règne Delta au panier"`.
6. **Liens produits incohérents** : le lien du Display OP-18 pointe vers une fiche de carte gradée Luffy, et celui de la boîte de 36 boosters vers un pack de 3 boosters. Il faut vérifier les URL.
7. **Focus clavier** : la page ne définit aucun style `:focus-visible`. Il faut en ajouter un bien visible (contour or ou blanc).
8. **Animations** : les effets de survol (`transform`) ne tiennent pas compte de `prefers-reduced-motion`.

## Comparaison avant / après

| Critère | Avant | Après |
|---|---|---|
| Contraste minimal du titre | 1,07:1 | 18,4:1 |
| Bouton d'action dans le 1er écran mobile | Aucun | 2 |
| Poids des images de la page d'accueil | Plusieurs PNG de 200 à 365 Ko | 0 Ko |
| Scripts | 86 | 0 |
| Nombre de `<h1>` | 2 | 1 |
| Lighthouse – Performance (mobile) | *à mesurer* | *à mesurer* |
| Lighthouse – Accessibilité | *à mesurer* | *à mesurer* |
| WAVE – erreurs / alertes de contraste | *à mesurer* | *à mesurer* |

Méthode : Chrome → DevTools → onglet Lighthouse, mode « Mobile », en navigation privée. Faire 3 passages et garder la médiane. Pour WAVE, utiliser l'extension sur les deux pages.

## Ce que je proposerais à Collector 971

Je proposerais de faire de la page d'accueil une vraie porte d'entrée vers les précommandes. Le message des sorties serait affiché en entier, avec un bouton visible dès l'ouverture sur mobile. Le titre serait posé sur un fond qui garantit sa lisibilité, et les visuels PNG très lourds seraient remplacés par des formats légers (WebP) chargés en priorité. Toutes ces améliorations peuvent se faire dans le thème Shopify existant, sans refonte complète. Leur effet se mesure facilement : il suffit de comparer le taux de clic vers les précommandes et le score Lighthouse avant et après la mise en ligne.
