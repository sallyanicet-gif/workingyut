# Collector 971 : réinterprétation de la page d'accueil

> **Projet d'étude non officiel – réinterprétation pédagogique.**
> BUT MMI, parcours A (« En recherche d'alternance »), réalisé par ANICET Neidjah.
> Ce projet n'est pas affilié à Collector 971. Il ne reprend ni le code ni le logo du site d'origine.

## Contexte

[Collector 971](https://collector971.com) est une boutique en ligne guadeloupéenne (Shopify) spécialisée dans les jeux de cartes à collectionner (TCG) : Pokémon, One Piece, Magic, Yu-Gi-Oh!. Elle vend aussi des cartes gradées, des figurines et des mangas importés du Japon.

L'objectif était de reprendre la page d'accueil en corrigeant ses défauts concrets, tout en restant proche de son univers : le rouge vif, le ton « temple du TCG » et l'ambiance sombre et néon.

## Fichiers du projet

| Fichier | Rôle |
|---|---|
| `index.html` | Structure et contenu de la page d'accueil |
| `style.css` | Mise en forme, mode sombre, animations |
| `.github/workflows/static.yml` | Déploiement automatique sur GitHub Pages |
| `README.md` | Ce document |

## Ce qui a été amélioré

### 1. Lisibilité et accessibilité du bandeau d'accueil

| Avant | Après |
|---|---|
| Titre blanc posé sur une illustration très chargée, avec un voile noir à 15 % seulement. Le contraste descend jusqu'à **1,07:1** par endroits. | Titre sur un fond uni sombre (`#15131a`) : contraste de **18,4:1**. |
| Fautes dans le titre : « La réference du TCG aux antilles » | « La référence du TCG aux Antilles » |
| Deux `<h1>` sur la page (le logo et le titre) | Un seul `<h1>`. Les sections passent en `<h2>` et les produits en `<h3>`, dans l'ordre. |
| Image principale avec `alt=""` alors qu'elle porte le message | Le message est porté par le texte HTML (titre, sous-titre, boutons). Les trois cartes du bandeau sont purement décoratives : elles sont regroupées dans un bloc `aria-hidden="true"`, avec `alt=""` sur leurs images. |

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
| Visuel principal en PNG d'environ **300 à 350 Ko**, source de 3840 px, sans chargement prioritaire | Plus de grande illustration : seules **3 petites images** de cartes (affichées en 190 × 265 px) restent dans le bandeau. Les vignettes produits et les panneaux sont faits en dégradés CSS. Les images ont `width`/`height` (pas de décalage de mise en page) et `decoding="async"`. |
| 86 scripts chargés sur la page d'accueil | Aucun JavaScript : toutes les animations sont en CSS. La feuille de style est dans un fichier séparé (`style.css`), que le navigateur garde en cache d'une page à l'autre. |
| — | Polices Google chargées avec `display=swap` : le texte s'affiche tout de suite, même avant le chargement de la police. |

### 4. Organisation du contenu

- **Nouveautés & précommandes** : chaque carte produit affiche un badge d'état (« Préco » ou « Épuisé »), un titre complet et le prix. Pour un produit épuisé, le bouton devient « Voir » et apparaît grisé.
- **Le temple du TCG** : les licences disponibles sont présentées en pastilles (One Piece, Pokémon, Magic, Weiss Schwarz, Yu-Gi-Oh!, Kayou).
- **Deux panneaux** mettent en avant les points forts de la boutique : les cartes gradées et les exclusivités du Japon (mangas, Weekly Shōnen Jump, celluloïds).
- **Bloc Instagram** à la place du formulaire de newsletter, puisque les sorties sont annoncées en premier sur Instagram.

### 5. Structure HTML valide

- Le document commence par `<!DOCTYPE html>` et `<html lang="fr">` : la langue est déclarée pour les lecteurs d'écran et le référencement.
- Les balises `<meta>`, `<title>` et `<link>` sont dans le `<head>` et plus dans le `<body>`. Les erreurs du validateur (`element-permitted-content`, `element-permitted-parent`) sont corrigées.
- Le CSS est sorti du HTML et placé dans `style.css`, chargé par `<link rel="stylesheet" href="style.css">`.
- La mention « Projet d'étude non officiel – réinterprétation pédagogique » est affichée tout en haut de la page.

### 6. Mode sombre

Les couleurs sont gérées avec des variables CSS (`--bg`, `--ink`, `--acc`…). La page suit automatiquement le réglage clair ou sombre du système (`prefers-color-scheme`). On peut aussi forcer un thème avec `data-theme="light"` ou `data-theme="dark"` sur la balise `<html>`.

### 7. Animations et interactions

Toutes les animations sont faites en CSS, sans JavaScript.

**Au chargement**
- Le texte du bandeau (sur-titre, titre, paragraphe, boutons) apparaît en glissant vers le haut, un élément après l'autre.
- Les trois cartes Pokémon, One Piece et Magic arrivent en éventail avec un léger rebond, puis flottent doucement en continu, chacune à son rythme.
- Un point blanc pulse dans le bandeau rouge des précommandes pour attirer l'œil.

**Au survol des cartes du bandeau**
- **Mise en avant :** la carte survolée se redresse, grossit et passe au premier plan. Les deux autres s'écartent et s'assombrissent légèrement. Le flottement s'arrête pendant le survol.
- **Reflet holographique :** un reflet arc-en-ciel et une bande de lumière balaient la carte en boucle, comme sur une vraie carte holo.

**Autres survols**
- Les boutons remontent légèrement, avec une lueur rouge.
- Les cartes produits se soulèvent, leur bordure devient rouge et un reflet traverse le visuel.
- Les pastilles des licences et les deux grands panneaux remontent légèrement.

**Accessibilité :** si l'utilisateur a activé « réduire les animations » sur son appareil (`prefers-reduced-motion: reduce`), toutes les animations et transitions sont désactivées.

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

1. **Menu invisible sur mobile** : sous 820 px, la navigation est masquée (`display: none`) et rien ne la remplace. Il faut ajouter un menu burger, ou laisser le menu défiler horizontalement (le `overflow-x: auto` est déjà en place).
2. **Contraste des boutons rouges** : le texte blanc sur `#e8402a` atteint **4,04:1** (le seuil WCAG AA est de 4,5:1). Sur `#ff5a40` en mode sombre, il tombe à **3,09:1**. Il faut foncer le rouge des boutons, par exemple `#c4301c`, sans toucher au rouge décoratif. Même problème pour le lien « Tout afficher → » (`#e8402a` sur `#f6f3ee` = 3,65:1).
3. **Boutons « Ajouter » ambigus** : un lecteur d'écran entend cinq fois « Ajouter » sans savoir de quel produit il s'agit. Il faut ajouter un texte masqué ou un `aria-label`, par exemple `aria-label="Ajouter le Bundle Règne Delta au panier"`.
4. **Liens produits incohérents** : le lien du Display OP-18 pointe vers une fiche de carte gradée Luffy, et celui de la boîte de 36 boosters vers un pack de 3 boosters. Il faut vérifier les URL.
5. **Focus clavier** : la page ne définit aucun style `:focus-visible`. Il faut en ajouter un bien visible (contour or ou blanc).
6. **Images des cartes du bandeau** : les trois images (Pokémon, One Piece, Magic) sont des illustrations protégées, chargées directement depuis d'autres sites (pokeninjapan.store, lesjoueursdudimanche.fr et une miniature Google Images). Cela ne respecte pas la règle « pas de photo protégée » de la consigne, et ces liens peuvent cesser de fonctionner à tout moment, surtout la miniature Google. Pour la version rendue, il faudra les remplacer par des images libres (Unsplash, Pexels) enregistrées dans le dépôt, ou revenir aux cartes en CSS.

## Comparaison avant / après

| Critère | Avant | Après |
|---|---|---|
| Contraste minimal du titre | 1,07:1 | 18,4:1 |
| Bouton d'action dans le 1er écran mobile | Aucun | 2 |
| Poids des images de la page d'accueil | Plusieurs PNG de 200 à 365 Ko | 3 petites images de cartes (*poids à mesurer dans l'onglet Réseau*) |
| Scripts | 86 | 0 |
| Nombre de `<h1>` | 2 | 1 |
| Lighthouse – Performance (mobile) | *à mesurer* | *à mesurer* |
| Lighthouse – Accessibilité | *à mesurer* | *à mesurer* |
| WAVE – erreurs / alertes de contraste | *à mesurer* | *à mesurer* |

Méthode : Chrome → DevTools → onglet Lighthouse, mode « Mobile », en navigation privée. Faire 3 passages et garder la médiane. Pour WAVE, utiliser l'extension sur les deux pages.

## Mise en ligne (GitHub Pages)

Le site est déployé automatiquement à chaque `push` sur la branche `main`, grâce au workflow `.github/workflows/static.yml`. Dans **Settings → Pages**, la source doit être réglée sur **GitHub Actions**.

Les versions des actions doivent être compatibles entre elles. Une première version du workflow associait `actions/upload-pages-artifact@v3` à `actions/deploy-pages@v5` et échouait avec l'erreur « No artifacts named "github-pages" were found ». Il faut utiliser une paire cohérente, par exemple `upload-pages-artifact@v5` avec `deploy-pages@v5`, ou `@v4` avec `@v4`.

Alternative sans workflow : **Settings → Pages → Deploy from a branch**, branche `main`, dossier `/ (root)`.

## Ce que je proposerais à Collector 971

Je proposerais de faire de la page d'accueil une vraie porte d'entrée vers les précommandes. Le message des sorties serait affiché en entier, avec un bouton visible dès l'ouverture sur mobile. Le titre serait posé sur un fond qui garantit sa lisibilité, et les visuels PNG très lourds seraient remplacés par des formats légers (WebP) chargés en priorité. Toutes ces améliorations peuvent se faire dans le thème Shopify existant, sans refonte complète. Leur effet se mesure facilement : il suffit de comparer le taux de clic vers les précommandes et le score Lighthouse avant et après la mise en ligne.
