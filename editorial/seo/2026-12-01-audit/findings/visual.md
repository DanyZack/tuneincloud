# Audit visuel et images : tuneincloud.fr (2026-12-01)

Pages : accueil, /blog/, /blog/2026-11-19-intune-gestion-windows-server/, /blog/old-windowsenroll/.
Captures : `editorial/seo/2026-12-01-audit/screenshots/` (`home|blog|art1|art2` x `mobile|desktop`.png, 375x812 et 1920x1080).
Mesures : captures via le plugin (Chromium), comptages d'images sur le HTML servi (curl). Pas de mesure d'ancrage DOM (scrollWidth) cette fois : le débordement est jugé sur les captures. Aucune alerte de bac à sable.

## Score Images : 68 / 100 (précédent 45)

Alt : cartes de l'accueil correctes (alt = titre). /blog/ : 17 alt vides sur 18 images, hero d'article `alt=""`. Poids : héros webp 17 à 45 Ko (OK), mais un JPG de 2 Mo non référencé à nettoyer, schémas PNG jusqu'à 760 Ko, `/images/old/` 4,6 Mo en PNG.

## Corrigé / reste / nouveau

| # | Constat précédent | Statut |
|---|---|---|
| 1-3 | /blog/ cassée (960 px fixe, débordement mobile, pas de H1) | Corrigé : H1 « Tous les articles », mise en page centrée, vignettes, dates en français, pagination (24 articles, page 1 sur 2) |
| 4 | Navigation absente sur mobile | Reste : `Header.astro` l. 122 `.nav-links { display: none }`, toujours sans burger (4 pages, 375 px) |
| 5 | Cibles tactiles < 44 px | Reste probable (non remesuré) |
| 6 | Images de /blog/ sans alt | Partiellement corrigé : attribut présent mais vide (17/18), cartes cliquables sans texte alternatif |
| 8 | Slogan d'en-tête trop petit/contrasté, sur 2 lignes sur mobile | Reste (visible sur les 4 captures mobiles) |
| 11 | H1 accueil : espaces entre lignes | À revérifier (h1 unique présent) |
| 12 | Bande tricolore bord gauche de la bannière | Reste (art2-mobile, 8 px) |
| 14 | Tiret cadratin dans sous-titre accueil | Non vérifié |
| N1 | Hero d'article `alt=""` | Nouveau (constat) |
| N2 | JPG 2 Mo dans `public/images/hero/` | Nouveau |
| N3 | Anciennes images `/images/old/` en PNG, alt vides (8 sur 9 images sur old-windowsenroll) | Nouveau |
| N4 | Pas de `width`/`height` sur les cartes ni les images d'articles | Nouveau (CLS) |
| N5 | Accueil : aucun `loading="lazy"` | Nouveau (mineur) |

## Constats classés

### Haute
1. **Pas de menu mobile.** `src/components/Header.astro` l. 122. Ajouter un burger (`aria-expanded`, cible 48x48) ou une nav défilante. Aucun lien interne de gabarit sur téléphone.
2. **Alt vides sur les cartes de /blog/** : `src/components/ArticleList.astro` l. 76. `alt={post.data.title}` (ou garder vide seulement si le titre est un lien adjacent, ce qui est le cas ici : acceptable mais l'accueil fait déjà mieux, harmoniser).
3. **old-windowsenroll : 8 images sur 9 sans alt** (`src/content/blog/old-windowsenroll.md`, 8 références à `/images/old/`). Rédiger des alt descriptifs, au moins pour les captures d'écran porteuses d'information.

### Moyenne
4. **Hero d'article `alt=""`** : `src/components/ArticleBanner.astro` l. 37. Image décorative acceptable, mais un alt court (titre) aide Google Images et le GEO.
5. **JPG 2 Mo** `public/images/hero/copilot-televersement-agents-avances.jpg` (untracked) : ne pas le committer, le webp de 45 Ko existe déjà.
6. **Dimensions manquantes** sur `<img>` des cartes (`ArticleList.astro`, vignettes) et des images du corps : ajouter `width`/`height` (hero 1200x630) pour éviter le CLS.
7. **PNG lourds** : schémas `entraagentid-*` (460-760 Ko) et `/images/old/` (94 fichiers, 4,6 Mo). Convertir en webp (gain estimé 60 %).
8. **Slogan d'en-tête** 2 lignes et peu contrasté sur mobile : relever la taille/opacité ou le masquer.

### Basse
9. Bande tricolore de 8 px sur mobile (art2-mobile.png) : confirmer qu'elle est voulue.
10. Bannières `![Banniere]` : alt non descriptif (« Banniere ») sur art1 ; mettre un alt décrivant le sujet ou `alt=""`.
11. Accueil : cartes sans `loading="lazy"` (pour celles sous la ligne de flottaison).

## Points positifs
- H1 unique sur les 4 pages, visible au premier écran en mobile et desktop.
- /blog/ : plus de débordement, rendu cohérent avec l'accueil.
- Héros webp légers (17 à 45 Ko), héros d'article avec `fetchpriority="high"` et dimensions.
- Les 4 pages répondent 200 et se rendent sans défaut grave.
