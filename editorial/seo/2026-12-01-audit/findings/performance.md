# Performance et Core Web Vitals : tuneincloud.fr (audit mensuel du 2026-12-01)

## Méthode et limites
- PageSpeed Insights (mobile et desktop, accueil) : **échec, "rate limit exceeded"** (quota public sans clé, comme le 15/11). Aucun CrUX, aucun Lighthouse. Les articles n'ont donc pas été testés par PSI.
- **Le score est ESTIMÉ, pas mesuré** : lecture du code, HTML et en-têtes en ligne, TTFB par curl. Aucun rendu Chromium (pas d'alerte sandbox).
- Mesures réelles : TTFB accueil 0,12 s, article Copilot 0,39 s (seuil 0,8 s), HTML 19,6 Ko, CDN edge Netlify.

## Score estimé : 74/100 (précédent estimé : 68)
LCP : risque moyen (en baisse). INP : probablement bon (aucun JS applicatif). CLS : risque moyen (images Markdown sans dimensions). Statuts estimés, non mesurés.

## Tableau d'évolution depuis le 2026-11-15
| Constat | Statut | Preuve |
|---|---|---|
| H3 cache `/_astro/*` | **Corrigé** | `Cache-Control: immutable, 1 an` sur les polices (commit 3ec04a4) |
| H1 hero d'article | **Corrigé** | `width=1200 height=630 fetchpriority=high decoding=async` en ligne |
| M3 préchargement Atkinson | **Reste** | 2 `<link rel=preload as=font>` toujours présents (`BaseHead.astro:51`) |
| C1 `@import` Google Fonts | **Reste** | CSS compilé commence par `@import` googleapis |
| C2 JPG 2 Mo dans `public/` | **Reste** | `public/images/hero/copilot-televersement-agents-avances.jpg` toujours non suivi |
| H2 hero externes | **Reste** | 12 articles en `heroImage` http (ytimg x2, wp.com, sbd.org.uk, etc.) |
| H4 images Markdown | **Reste** | `<img src=".../breve-copilot1.png" alt="Banniere">` sans dimensions ni lazy |
| M1 PNG lourds | **Reste** | 13 Mo `public/images`, bannière `breve-copilot1.png` 215 Ko, `article-defender2.png` 230 Ko |
| M4 cartes de la home | **Reste** | `index.astro:45` sans width/height/loading |
| M2 logo 428 px affiché à 64 px | **Reste** | `/tuneincloud.png` |
| Cache `/images/*` | **Nouveau** | `max-age=0,must-revalidate` sur les images (le `_headers` ne couvre que `/_astro/*`) |
| Cartes `/blog/` | **Nouveau** | `ArticleList.astro:76` : `<img loading="lazy">` sans dimensions, y compris la première carte (LCP de `/blog/`) |

## Constats classés

### Critique
**C1. Google Fonts par `@import` (bloquant).** `src/styles/global.css` ligne 1. Chaîne HTML, CSS, googleapis, gstatic, sans preconnect. Cormorant (titre d'article, LCP texte potentiel) et Raleway : 10 variantes. Correctif : auto-héberger via `fonts:` d'`astro.config.mjs` (`fontProviders.fontsource()`), ne garder que les graisses utilisées, précharger seulement Cormorant 400 et Raleway 400, supprimer le `@import`. Gain attendu : -300 à -800 ms de LCP mobile.

### Haute
**H1. Hero externes (12 articles).** Frontmatter des articles (voir `grep heroImage`). `wn.png` sur wp.com pèse 434 Ko. Correctif : rapatrier en `public/images/hero/<slug>.webp`, 1200x630, moins de 200 Ko.
**H2. Cache `/images/*` à 0.** `public/_headers` : ajouter `/images/*` avec `Cache-Control: public, max-age=2592000` (noms non hachés, pas d'immutable).
**H3. Images Markdown sans dimensions ni lazy.** Corps des articles, `src/layouts/BlogPost.astro`. Correctif : plugin rehype injectant width/height et `loading="lazy"` (sauf bannière), ou `aspect-ratio: 748/172` sur la bannière en attendant.
**H4. Préchargement Atkinson inutile.** `src/components/BaseHead.astro:51` et bloc `fonts` d'`astro.config.mjs`. Atkinson n'est référencée nulle part dans le CSS : retirer `<Font ... preload />` (ou en faire la police réelle lors de C1). Deux requêtes de 23 Ko concurrencent le LCP sur chaque page.

### Moyenne
**M1. Cartes sans dimensions.** `src/pages/index.astro:45` et `src/components/ArticleList.astro:76` : ajouter `aspect-ratio` ou `width/height`, première carte en `loading="eager" fetchpriority="high"`.
**M2. PNG lourds.** Convertir bannières (`scripts/make-banner.mjs` en WebP ou PNG palette) et schémas `entraagentid-*` (760, 565, 465 Ko). Vérifier `public/images/old/` (4,6 Mo) et supprimer s'il est inutilisé.
**M3. Logo.** `public/tuneincloud.png` à réduire (128 px, WebP ou SVG).
**M4. JPG de 2 Mo.** `public/images/hero/copilot-televersement-agents-avances.jpg` : sortir de `public/` (vers `editorial/assets/`), ne jamais committer.

### Basse
Preconnect googleapis/gstatic en palliatif tant que C1 n'est pas fait. Speculation Rules optionnelles pour la navigation accueil vers article.

## Ordre recommandé
C1, H4, H1 (hero externes), H2 (une ligne dans `_headers`), H3, M1, M2, M4.

## Pour mesurer
Clé API PSI gratuite (`/seo google setup`) puis `pagespeed_check.py` et `crux_history.py`.
