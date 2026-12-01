# Audit sitemap, tuneincloud.fr (2026-12-01)

Périmètre : `sitemap-index.xml` puis `sitemap-0.xml`, `robots.txt`, `astro.config.mjs`. Contrôles faits sur le site en production (script `sitemap_discovery.py` plus requêtes une par une).

## Validation

| Contrôle | Résultat |
|---|---|
| Index déclaré dans robots.txt, HTTP 200, XML valide | OK |
| Fichiers et taille | 2 (1 index, 1 urlset), 4 427 octets, 35 URL, 0 doublon, 0 loc invalide, hôte unique |
| Statut HTTP des 35 URL | 35 x 200, 0 redirection |
| Canonical = URL listée | 35/35 identiques |
| URL listée avec noindex | 0 |
| `lastmod` | 33/35 présents, tous valides (ISO 8601), 0 invalide |
| priority / changefreq | absents (bien) |
| Couverture des articles | 24 fichiers dans `src/content/blog/`, 24 articles dans le sitemap, 0 manquant, 0 orphelin |
| robots.txt | `Disallow: /draft/` seulement, aucune URL du sitemap bloquée |
| Catégories vides (`guides/ia`, `guides/autre`, `guides/defender`, `guides/purview`) | HTTP 200, `noindex, follow`, absentes du sitemap : cohérent |

## Tableau corrigé / reste / nouveau

| Statut | Constat |
|---|---|
| Corrigé | `lastmod` ajouté (33/35), dérivé de `updatedDate` sinon `pubDate` (commit fb39cb9) |
| Corrigé | Les 4 catégories vides ne sont plus dans le sitemap et sont en noindex (fb39cb9, 50f2e6b) |
| Corrigé | Ancien constat « 35 URL dont 11 catégories » : le sitemap reste à 35 URL, aucune URL en trop |
| Reste | 7 articles `old-*` (2023) toujours listés, lastmod 2023 (constat n°3 du 15/11) |
| Reste | Écarts date de fichier / `pubDate` sur 4 articles (constat n°9 du 15/11), le lastmod suit `pubDate` |
| Reste | Slugs hétérogènes (`dossier-2026-04-15-...`, `old-*`, `...-article-...`), non bloquant |
| Nouveau | `/about/` et `/blog/page/2/` sans `lastmod` (2/35) |
| Nouveau | `/blog/page/2/` (pagination, a480632) est indexable et dans le sitemap |
| Nouveau | Le lastmod de `2026-11-17-panne-microsoft-365-12-novembre` vaudra 2026-11-22 seulement après commit (modifs non commitées, `updatedDate: 2026-11-22`) |

## Constats

### Critique / Haute
Aucun.

### Moyenne

1. **`/about/` sans lastmod.** Fichier : `astro.config.mjs`, fonction `postsFor` (retourne `undefined` pour `/about/` et `/blog/page/N/`, donc aucun lastmod). Correctif court : ajouter `if (pathname === '/blog/' || /^\/blog\/page\/\d+\/$/.test(pathname)) return posts;` pour la pagination, et pour `/about/` soit laisser sans lastmod (acceptable, mieux que faux), soit une date fixe à la main mise à jour avec la page.
2. **Articles `old-*` (7 URL, lastmod 2023).** Fichiers : `src/content/blog/old-*.md`. Valides (200, canonical), mais anciens et à rafraîchir. Correctif : ajouter `updatedDate` à chaque vraie mise à jour, sinon les laisser. Ne pas les retirer sans 301 depuis les anciennes URL WordPress.

### Basse

3. **Pagination `/blog/page/2/` dans le sitemap.** Fichier : `src/pages/blog/page/[page].astro`. Page de liste sans valeur propre (duplique des liens déjà présents), canonical auto-référent correct, `rel=prev` présent. Correctif : soit l'exclure via `filter` (`!/^\/blog\/page\//.test(pathname)`), soit la garder (aide la découverte). Recommandation : l'exclure, comme les listes mineures. Note : `/blog/page/1/` est 404 (normal, la page 1 est `/blog/`).
4. **Lastmod de `/blog/` et de l'accueil à 2026-11-19** : correct, c'est la date du dernier article (11-22 pour la panne arrivera au prochain build après commit, sans effet sur la validité).
5. **Écarts nom de fichier / `pubDate`** : `2026-04-16-IntuneSuite-in-M365` (pubDate 04-14), `2026-04-27-intune-datawarehouse` (04-26), `2026-04-29-article-phishing-triage-agent` (04-27), `2026-05-18-sso-linux-macos` (05-19). Pas d'impact SEO, à aligner lors d'une mise à jour réelle.
6. **Fichier non suivi** `public/images/hero/copilot-televersement-agents-avances.jpg` : hors périmètre sitemap, à traiter côté images (le hero attendu est en .webp).
7. **Chemins `/sitemap.xml`, `/sitemap_index.xml`, `/wp-sitemap.xml`** : 404, normal.

## Bilan
Sitemap sain : 35/35 URL en 200, canonicals cohérents, aucun noindex listé, aucune catégorie vide listée, couverture 24/24. Seuls restes : lastmod manquant sur 2 URL de liste/page statique et décision à prendre sur la pagination.
