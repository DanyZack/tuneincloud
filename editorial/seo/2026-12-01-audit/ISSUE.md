Passage `mensuel` du 1er décembre (tâche planifiée `tic-seo-hebdo`). Rapport : `editorial/seo/2026-12-01-audit/SYNTHESE.md` (commit f97b3ce). Aucune correction appliquée.

## Synthèse

- **Score claude-seo : 72/100** (53 le 15/11, +19). Technique 84, Contenu 68, On-Page 61, Schema 80, Performance 74 (estimée), GEO 68, Images 68. SXO 63, Agent-UX 100.
- `seo-check --published` : 165 alertes, **0 bloquante**. 12 orphelins. Drift : **aucun écart** sur 35 URL.
- Fraîcheur : 11 articles à revoir, dont le dossier « Panne » (révision du 22/11 toujours non publiée) et la note interne du dossier DSPM, toujours en ligne.
- Suivi J+7 Intune Windows Server traité, sans Search Console (mesure impossible).
- Clusters : 4 trous ajoutés à la carte (Agent 365, Sentinel portail Defender, désactiver NTLM, santé des services en option), cannibalisation nouvelle K7 (brouillon DSPM d'avril au titre identique).

## Corrections proposées

1. **freshness** : publier la révision du dossier « Panne Microsoft 365 » (rapport définitif, quatre facteurs, alt descriptifs), en local depuis le 22/11. `src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md` + 3 SVG + 3 PNG. Via `/tic-publier`. *Fond, à valider.*
2. **freshness** : supprimer la note interne « Points à re-vérifier avant publication » (l.598) de `src/content/blog/2026-07-08-dossier-dspm.md`. *Fond, à valider.*
3. **linking** : poser les 20 liens prioritaires vers les 12 orphelins, ancrés sur des phrases existantes (`findings/cluster.md` §6.1), dont dspm-unifie → dossier-dspm (K1) et old-ios-entreprise → old-enrollabm (K2). *Technique (ancres sur texte existant).*
4. **linking** : poser les 15 liens de cluster et croisés (`findings/cluster.md` §6.2), dont le lien préparé Intune Suite → Intune Windows Server. *Technique.*
5. **freshness** : rafraîchir avec `/tic-relire` : memberOf (title « avant le 3 novembre »), Copilot téléversement (25/10, fin novembre), Purview Entra Internet Access (GA), dossier DSPM (compte à rebours), brève DSPM unifié (« dossier à venir »), Entra Agent ID, Entra Backup, passkeys Windows, baseline 26H2 (v2 du package). *Fond, à valider.*
6. **config** : `public/_redirects` : `/author/poloniodany/` → `/about/`, `/feed/` → `/rss.xml`, `/category/*` → `/blog/` (301). *Technique.*
7. **config** : `public/_headers` : `/images/*` avec `Cache-Control: public, max-age=2592000`. *Technique.*
8. **head** : auto-héberger Raleway et Cormorant (API `fonts` d'Astro), retirer l'`@import` de `src/styles/global.css` l.1 et le préchargement Atkinson de `BaseHead.astro` l.51. *Technique.*
9. **head** : title et description dédiés pour l'accueil (`src/pages/index.astro`, `src/consts.ts`, sans tiret cadratin) et `/about/`, og:image de marque à la place du placeholder. *Technique (textes à valider).*
10. **sitemap** : `lastmod` pour `/about/` et `/blog/page/2/` (`postsFor` dans `astro.config.mjs`), ou exclure `/blog/page/2/`. *Technique.*
11. **schema** : JSON-LD CollectionPage sur `/blog/` et les catégories, `sameAs` et `description` sur Organization, `name` en ligne pour `author`. *Technique.*
12. **config** : créer `src/pages/404.astro` en français. *Technique.*
13. **head** : alt des cartes de `/blog/` (`ArticleList.astro` l.76, alt = titre) et du hero (`ArticleBanner.astro` l.37), première carte en `eager` avec dimensions. *Technique.*
14. **frontmatter** : remplacer les 7 alt « SCHEMA n » (dossier DSPM 3, Entra Agent ID 3, memberOf 1) par des alt de 80 à 125 caractères. *Technique.*
15. **config** : menu de navigation mobile (`src/components/Header.astro` l.122). *Technique.*
16. **frontmatter** : retirer `updatedDate` (égal à `pubDate`) de `2026-11-19-intune-gestion-windows-server.md`, et fusionner les deux H2 « Mon avis » consécutifs. *Fond pour le H2, à valider.*
17. **content** : page `/about/` : coquilles (« leparc », « séucrité »), mention de Cladéys, encart auteur. *Fond, à valider.*
18. **llms** : format des lignes `- [Titre](url): résumé (date)` dans `src/pages/llms.txt.ts`. *Technique.*
19. **draft** : archiver `src/content/draft/dossier-2026-04-26-purview-new-dspm.md` hors de `draft/` (doublon de titre avec le dossier DSPM publié, K7). *Décision de Daniel.*
20. **config** : ajouter la ligne 2026-12-01 (mensuel, 72/100) à l'historique de `.claude/seo-profile.md`. *Technique.*

## Sujets SEO (pour `tic-veille`)

- **Microsoft Agent 365** : dossier `ia`, futur hub du pilier IA (GA du 1er mai 2026, cité dans 4 articles sans page dédiée).
- **Migration de Sentinel vers le portail Defender** : guide `defender` (fin du portail Azure annoncée au 31/03/2027, à confirmer sur Learn).
- **Désactiver NTLM** : guide `autre`, prolonge la brève Outlook NTLM.
- **DLP Copilot Purview, étiquettes incluses** : guide `purview` (une seule page pour les deux requêtes).
- **Security Copilot E5 et E7** : guide `defender`.
- Toujours ouverts : hub « Enrôlement Intune », Autopilot device preparation, déployer passkeys Entra ID, groupe dynamique Entra ID, EPM.

Limites : Search Console non branchée (`/seo google setup`), PSI en 429, SERP estimées sur index US, DataForSEO non branché.

Pour appliquer : `/tic-seo appliquer <n° d'issue> 1,3,4`
