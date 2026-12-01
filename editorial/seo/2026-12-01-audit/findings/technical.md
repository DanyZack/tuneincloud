# Audit technique, tuneincloud.fr (2026-12-01)

Score catégorie Technique : **84/100** (15/11 : 66, delta +18).
Méthode : curl sur le site en ligne et lecture du dépôt. Aucun rendu navigateur (pas de Playwright, donc pas de sujet de sandbox). CWV non mesurés (source seule).

## Statut par catégorie
- Crawlabilité : OK. robots.txt, sitemap-index.xml et sitemap-0.xml en 200, 37 URLs, lastmod présent.
- Indexabilité : OK. Catégories vides en `noindex, follow` et hors sitemap. Canonicals absolues sur apex https.
- Sécurité : amélioré (nosniff, Referrer-Policy, X-Frame-Options, Permissions-Policy). Restent CSP et HSTS minimal.
- URL et redirections : OK. http et www en 301 vers apex, slash final et casse corrigés en 301 à un saut, 3 URLs WordPress 2023 redirigées.
- Mobile : viewport présent, pas de contrôle tactile possible par la source.
- JS : OK, SSG, contenu complet dans le HTML.
- Données structurées : OK (BlogPosting, Person, Organization, WebSite, BreadcrumbList, ImageObject sur les articles ; JSON-LD présent sur l'accueil).
- 404 : statut correct, page par défaut Netlify, toujours en anglais.

## Tableau de suivi

| Point du 15/11 | Statut au 01/12 |
|---|---|
| JSON-LD absent | Corrigé (commit de41a3b) |
| og:image placeholder et og:type website sur les articles | Corrigé sur les articles (hero absolu, og:type article, article:published_time, author). Reste sur l'accueil (placeholder) |
| En-têtes de sécurité | Partiellement corrigé (4 en-têtes via `public/_headers`). Reste CSP, HSTS sans includeSubDomains |
| 5 catégories vides dans le sitemap | Corrigé (sitemap filtré, noindex). Pages toujours en 200 |
| lastmod sitemap | Corrigé (sauf /about/ et /blog/page/2/) |
| Cache `/_astro/*` | Corrigé (`max-age=31536000, immutable`) |
| Hero externes / dimensions | Corrigé pour l'article de tête (width/height/fetchpriority sur le hero). Bannières markdown `alt="Banniere"` à vérifier |
| Description et titre génériques de l'accueil | Reste (title `TuneInCloud`, description inchangée avec tiret cadratin) |
| Page 404 personnalisée | Reste |
| `Disallow: /draft/` et bloc IA redondant | Reste (inoffensif) |
| IndexNow | Reste (optionnel) |
| llms.txt | Corrigé (généré au build, `src/pages/llms.txt.ts`) |
| Ancienne URL WordPress `/author/poloniodany/` | Nouveau, 404 confirmé |
| `/feed/`, `/category/*`, `/wp-content/` WordPress | Nouveau, 404 (même famille) |
| Pagination `/blog/page/2/` dans le sitemap sans lastmod | Nouveau |

## Constats

### Critique
Aucun.

### Haute
1. **Accueil : title `TuneInCloud` seul et description générique** ("Blog Expertise par Daniel Polònio — Actualités, guides et tutoriels en français."), og:image = `blog-placeholder-1` (hash `_astro`). Fichiers : `src/pages/index.astro`, `src/components/BaseHead.astro`. Correctif : title `TuneInCloud : Intune, Entra, Defender, Purview en français` (55-60 car.), description 140-160 car. avec les piliers, sans tiret cadratin, og:image dédiée 1200x630 en `public/images/`.
2. **Anciennes URLs WordPress en 404** (`/author/poloniodany/`, `/feed/`, `/category/intune/`). Seules 3 redirections existent. Fichier : `public/_redirects`. Correctif : `/author/poloniodany/ /about/ 301`, `/feed/ /rss.xml 301`, `/category/* /blog/ 301` après avoir listé les URLs `tuneincloud.com` indexées (Search Console, site: ou archive).

### Moyenne
3. **Pas de CSP** et HSTS `max-age=31536000` sans `includeSubDomains`. Fichier : `public/_headers`. Correctif : `Content-Security-Policy-Report-Only` d'abord, HSTS `max-age=31536000; includeSubDomains` (preload seulement si tous les sous-domaines sont en https).
4. **404 Netlify par défaut** (`<title>Page not found</title>`, anglais). Fichier à créer : `src/pages/404.astro` (français, liens vers /blog/, catégories, recherche du contenu récent, `noindex`).
5. **Pages catégories vides toujours en 200** (`/blog/category/guides/ia/`, etc.) : `noindex, follow` correct mais pages inutiles. Fichier : `src/pages/blog/category/[category]/[subcategory].astro`. Correctif : ne pas générer les combinaisons à 0 article, ou les laisser tant qu'elles servent à la navigation.
6. **Pagination** : `/blog/page/2/` est dans le sitemap sans lastmod, canonical sur elle-même (correct). Retirer les pages paginées du sitemap (`filter` dans `astro.config.mjs`), qui n'apportent pas de valeur d'indexation. Ajouter lastmod à `/about/` (via `serialize`).
7. **Titre de `/about/`** : `À propos` seul. Fichier : `src/pages/about.astro`. Correctif : `À propos de Daniel Polònio, expert Microsoft Intune et Entra | TuneInCloud` (raccourcir à 60 car.), description dédiée, JSON-LD Person (profil auteur, E-E-A-T).

### Basse
8. `robots.txt` : `Disallow: /draft/` sans objet, bloc de 13 user-agents IA redondant avec `User-agent: *`. Garder si c'est un choix de lisibilité (`public/robots.txt`).
9. `Cache-Control: max-age=0, must-revalidate` sur images `public/images/**` : ajouter une règle `/images/*` avec `max-age=604800` dans `public/_headers` (noms stables, pas de hash, donc éviter `immutable`).
10. Deux sources en majuscules (`2026-04-16-IntuneSuite-in-M365.md`, `2026-05-18-SSO-Linux-MacOS.md`) : 301 fonctionnent, URLs publiques en minuscules. Aucune action.
11. Préfixe `old-` dans les slugs de 8 articles migrés (`/blog/old-*`) : URLs peu parlantes et lastmod 2023 en sitemap. À traiter avec contenu (fraîcheur), pas en technique ; si renommage, ajouter une 301 dans `public/_redirects`.
12. IndexNow non implémenté (Bing, Yandex), optionnel.
13. Un fichier `public/45ba0dc631fa4ff33464fd5a18bb8a46.txt` (clé de vérification probable, type IndexNow/Bing) est présent : confirmer son usage.

### Info
- Domaine canonique cohérent (`https://tuneincloud.fr`), RSS en 200, llms.txt en 200.
- CWV estimés : LCP bon (HTML statique, hero avec `fetchpriority="high"`, largeur/hauteur déclarées), INP bon, CLS faible. Hero de l'article récent : 27 Ko webp. À confirmer avec CrUX/PSI.
- Non vérifié ici : cibles tactiles, poids des bannières PNG markdown.

## Score (détail indicatif)
Crawlabilité 19/20, Indexabilité 13/15, Sécurité 9/15, URLs/redirections 8/10 (WordPress en 404), Mobile 8/10, CWV 8/10, Données structurées 9/10, JS 5/5, 404/divers 3/5 = 82-84, retenu 84.
