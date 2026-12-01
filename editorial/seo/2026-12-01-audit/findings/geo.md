# Audit GEO / AI Search Readiness : tuneincloud.fr

Date : 2026-12-01. Précédent : `editorial/seo/2026-11-15-audit/findings/geo.md` (59/100).
Sources : `robots.txt`, `llms.txt`, `sitemap-0.xml` et fichier IndexNow servis en ligne, rendu `render_page.py --mode never` (HTML serveur, aucune page SPA) des trois articles cibles, fichiers locaux du dépôt et `git diff` de l'arbre de travail. Aucun service payant, DataForSEO non branché.
Règle maison appliquée : « sources et dates citées une fois au début, puis section Sources » prime sur la recommandation GEO de dater et sourcer chaque phrase. Elle n'est pas remise en cause ici.
Tout changement de texte est marqué **fond, à valider** (arbitrage de Daniel et du rédac chef).

## Score AI Search Readiness : 68 / 100 (+9)

| Dimension | Poids | Note | Pondéré | Évolution |
|---|---|---|---|---|
| Citabilité | 25 % | 66 | 16,5 | +4. Article Intune Windows Server exemplaire (intro-réponse, H2 en question). Version en ligne de la panne périmée, dossier DSPM inchangé. |
| Lisibilité structurelle | 20 % | 72 | 14,4 | +4. Titres en question apparus, blocs « Synthèse » et « L'incident en une page ». |
| Contenu multimodal | 15 % | 52 | 7,8 | +2. Alt descriptifs prêts en local pour la panne mais non publiés, `alt="SCHEMA n"` encore en ligne, hero `alt=""`. |
| Autorité et marque | 20 % | 58 | 11,6 | +23. JSON-LD `BlogPosting` + `Person` + `Organization` + `WebSite` + `BreadcrumbList`, signature « Par Daniel POLÒNIO » liée à `/about/`, `meta author`, `article:*`. Entité externe toujours faible. |
| Accessibilité technique | 20 % | 88 | 17,6 | +13. `lastmod` sur 33/35 URL, clé IndexNow servie, llms.txt généré au build. |
| **Total** | | | **67,9** | |

### Scores par plateforme (estimation)

| Plateforme | Score | Facteur limitant |
|---|---|---|
| Google AI Overviews | 66 | Données structurées et signature en place. Freins : dossiers périmés (DSPM, Entra Agent ID), `dateModified` de la panne figée au 17/11 en ligne. |
| ChatGPT Search | 65 | OAI-SearchBot autorisé, `lastmod` et IndexNow aident l'index Bing. Entité auteur peu corroborée hors LinkedIn/GitHub. |
| Perplexity | 70 | Tableaux datés, chronologie UTC, H2 en question. Pénalisé par les passages au futur déjà passé. |
| Bing Copilot | 64 | `lastmod` + IndexNow réglés. Reste la péremption et l'absence d'alt sur les schémas en ligne. |

## Tableau de suivi : corrigé / reste / nouveau

| Réf. 15/11 | Sujet | Statut |
|---|---|---|
| C1 | Note interne « Points à re-vérifier avant publication » dans le dossier DSPM | **Reste** (ligne 598, visible en ligne) |
| C2 | Aucune donnée structurée | **Corrigé** (`src/components/BaseHead.astro`, graphe `@id` stables, `og:type=article`, `article:published_time/modified_time`) |
| C3 | Pas de signature auteur | **Corrigé** (`src/layouts/BlogPost.astro`, `p.byline` + `rel="author"`) |
| H1 | Dossiers périmés sans `updatedDate` | **Reste** pour DSPM, Entra Agent ID, memberOf (seuls panne et Intune Windows Server ont un `updatedDate`) |
| H2 | llms.txt sans articles, « Politique IA » inexacte | **Corrigé** (`src/pages/llms.txt.ts` : 3 dossiers, 8 guides, 13 actualités, politique IA juste) |
| H3 | Intros de dossiers sans réponse directe | **Reste** pour DSPM et Entra Agent ID. Nouveaux contenus conformes (panne, Intune). |
| H4 | Statistiques sans source attenante | **Reste** (DSPM, « 40 % des incidents… étude commandée par Microsoft », étude non nommée ni présente dans Sources) |
| H5 | Sitemap sans `lastmod`, pas d'IndexNow | **Corrigé** (`astro.config.mjs` `serialize`, `public/45ba0dc631fa4ff33464fd5a18bb8a46.txt`) |
| M1 | Aucun titre en question | **Corrigé partiellement** (Intune Windows Server : 3 H2 interrogatifs). Dossiers anciens inchangés. |
| M2 | `alt="SCHEMA n"` | **Reste** en ligne (panne x5, DSPM x3). Corrigé en local sur la panne, non poussé. |
| M3 | Hero externes | **Reste** (DSPM sur i.ytimg.com, etc.) |
| M4 | Numéros MC dans le corps | **Reste** (DSPM, 11 occurrences) |
| M5 | Guides `old-*` génériques | **Reste** (titres « Inscription Windows », « Inscription Android Entreprise » relayés tels quels dans llms.txt) |
| M6 | Entité auteur peu corroborée | **Reste** (Wikidata : 0 résultat pour « TuneInCloud » ; `sameAs` = LinkedIn + GitHub) |
| B1 | Claude-SearchBot non nommé dans robots.txt | **Reste** (couvert par `*`, donc autorisé) |
| B2 | Pas de llms-full.txt ni RSL | **Reste** (404 sur les deux, facultatif) |
| N1 à N5 | Voir ci-dessous | **Nouveau** |

## Accès des crawlers IA (`public/robots.txt`, identique en ligne)

`User-agent: *` / `Allow: /` / `Disallow: /draft/`, sitemap déclaré. Aucun blocage.

| Robot | Statut | Ce qu'il gouverne |
|---|---|---|
| OAI-SearchBot | Autorisé (explicite) | Citabilité ChatGPT Search |
| ChatGPT-User | Autorisé (explicite) | Visites à la demande d'un utilisateur ChatGPT |
| GPTBot | Autorisé (explicite) | Entraînement OpenAI seulement |
| Claude-SearchBot | Autorisé via `*` | Citabilité recherche Claude |
| Claude-User | Autorisé via `*` | Récupération à la demande d'un utilisateur Claude |
| ClaudeBot | Autorisé (explicite) | Entraînement Anthropic seulement |
| anthropic-ai, Claude-Web | Autorisés | Agents obsolètes, sans effet |
| PerplexityBot, Perplexity-User | Autorisés (explicites) | Index et récupération Perplexity |
| Googlebot | Autorisé via `*` | Google Search et AI Overviews |
| Google-Extended | Autorisé (explicite) | Entraînement et grounding Gemini/Vertex, jamais AI Overviews |
| Bingbot | Autorisé via `*` | Bing, Copilot, et indirectement ChatGPT Search |
| Applebot / Applebot-Extended | Autorisés | Siri/Spotlight/Safari / entraînement Apple Intelligence |
| CCBot, Bytespider, Amazonbot, cohere-ai | Autorisés | Entraînement |

## llms.txt : présent, bien formé, généré au build

200 `text/plain; charset=UTF-8`. H1, résumé en citation, sections Auteur, Piliers, Dossiers de référence, Guides, Actualités, Politique IA (désormais exacte : robots de réponse et robots d'entraînement distingués), Ressources. `llms-full.txt` et `/license.xml` (RSL 1.0) : 404.
Défauts résiduels : il recopie les `description` du frontmatter, donc leurs péremptions (voir N3), et les guides `old-*` y figurent avec des titres trop génériques.

## Constats

### Critique

**N1. La version en ligne du dossier panne est périmée, la révision du 22 novembre n'est pas publiée.** `src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md` est modifié dans l'arbre de travail (`updatedDate: 2026-11-22`, rapport définitif, quatre facteurs, cinq `alt` descriptifs), avec les schémas 1 à 3 (`public/images/schemas/…-1..3.png` et SVG). En ligne, la page affirme encore « Le rapport définitif est annoncé pour le 20 novembre 2026… tout ce qui suit peut encore bouger », titre « Trois facteurs », `dateModified` 2026-11-17 et `alt="SCHEMA 1..5"`. Un moteur IA qui cite la page reprend une analyse que Microsoft a corrigée. C'est l'article le plus citable du site (chronologie UTC, impacts chiffrés). Correctif : relecture de Daniel puis publication par `tic-publieur` (commit des 8 fichiers, fichier par fichier). Le `lastmod` du sitemap et le JSON-LD suivront automatiquement.

**C1 (reste). Note interne visible dans le dossier DSPM.** `src/content/blog/2026-07-08-dossier-dspm.md`, l. 598 et suivantes, « Points à re-vérifier avant publication ». Correctif : supprimer le bloc, ou le transformer en « Mise à jour du <date> » une fois les trois points vérifiés. **Fond, à valider.** 5 min.

### Haute

**H1 (reste). Dossier DSPM périmé de quatre mois.** Même fichier : H2 « Compte à rebours vers septembre 2026 » (échéance du 30 septembre passée), « État de disponibilité au 8 juillet 2026 », Data Security Posture Agent « cible fin juillet 2026 », `description` qui annonce encore le compte à rebours, aucun `updatedDate`. Idem `dossier-2026-04-15-entra-agent-id.md` (Preview avril 2026, horizon Ignite 2026 au futur alors qu'Ignite a eu lieu) et `2026-10-12-entra-memberof-groupes-dynamiques.md` (titre « avant le 3 novembre »). Correctif : mise à jour factuelle sourcée, `updatedDate`, H2 au passé (« Ce qui a changé le 30 septembre 2026 »). **Fond, à valider.** 2 à 4 h par dossier.

**H3 (reste). Intro DSPM sans définition.** L'intro donne dates et GA mais ne dit jamais ce qu'est le DSPM. Les 40 à 60 premiers mots sont la zone la plus extraite. Correctif : une phrase de définition (« Le DSPM de Purview mesure… ») en tête, puis l'intro actuelle. Même remarque pour Entra Agent ID. **Fond, à valider.** 15 min chacun.

**H4 (reste). Statistique non attribuée.** DSPM l. 36 : « 40 % des incidents… étude commandée par Microsoft en juillet 2025 auprès de 1 700 professionnels ». L'étude n'est ni nommée ni listée dans « Sources et références ». La règle maison suffit ici : nommer l'étude une fois et l'ajouter à la section Sources, sans répéter la source ailleurs. **Fond, à valider.**

### Moyenne

**N2. Mention « Mis à jour » le jour même de la publication.** `src/content/blog/2026-11-19-intune-gestion-windows-server.md` : `updatedDate: 2026-11-19` = `pubDate`. La page affiche « Mis à jour le 19 novembre 2026 » en tête du texte extrait, sans mise à jour réelle. Correctif : retirer `updatedDate` du frontmatter, ou dans `src/layouts/BlogPost.astro` (l. 55) n'afficher la mention que si `updatedDate > pubDate`. 5 min.

**N3. Descriptions périmées propagées dans llms.txt et meta.** `src/pages/llms.txt.ts` reprend `description` telle quelle : DSPM « compte à rebours vers septembre 2026 », memberOf « Le 3 novembre 2026… se figent » (futur passé), `2026-05-05-dspm-unifie` « Un dossier complet arrive bientôt » (il existe depuis juillet). Correctif : mettre à jour ces `description` en même temps que H1. **Fond, à valider.**

**N4. Deux H2 « Mon avis » successifs dans l'article Intune Windows Server.** « Mon avis : ce que la préversion règle, et pour qui » puis « Mon avis : pourquoi je n'y vois pas de plus-value ». Lus hors contexte, deux passages extraits peuvent sembler contradictoires (trace probable de la réorientation du commit `862209f`). Correctif : fusionner ou renommer le premier en constat (« Ce que la préversion règle, et pour qui »). **Fond, à valider.**

**M2 (reste). Alt des schémas et hero.** DSPM : `![SCHEMA 1..3]` (l. 85, 166, 191). Hero de toutes les pages en `alt=""` dans le composant de bannière (`src/components/ArticleBanner.astro`). Correctif : alt descriptifs de 80 à 125 caractères pour le DSPM (règle CLAUDE.md), hero `alt={title}` ou alt dédié. La panne est réglée dès que N1 est publié. 30 min.

**M3 (reste). Hero externe du dossier DSPM.** `heroImage` sur i.ytimg.com, repris en `image` du JSON-LD et `og:image`. Correctif : hero local `public/images/hero/dossier-dspm.webp` lors de la mise à jour H1.

**M4 (reste). 11 numéros MC dans le corps du DSPM.** Règle locale. À traiter pendant la mise à jour H1. **Fond, à valider.**

**M6 (reste). Entité externe faible.** Wikidata : aucun élément « TuneInCloud ». `sameAs` du `Person` : LinkedIn, GitHub. Pas de chaîne YouTube ni de présence Reddit constatée (non vérifiable sans recherche web, à confirmer). Pistes : ajouter au `sameAs` tout profil public existant (Microsoft Learn/Credly pour les certifications, chaîne YouTube si créée), courtes vidéos de démonstration liées aux guides, réponses argumentées sur r/Intune et r/sysadmin renvoyant au guide quand il répond exactement à la question. Wikidata seulement après des mentions tierces.

### Basse

**N5. `/about/` sans `lastmod` dans le sitemap** (avec `/blog/page/2/`). Page d'entité principale. Correctif : date fixe dans `astro.config.mjs` (`serialize`).

**M5 (reste).** Guides `old-*` aux titres génériques, listés dans llms.txt. Renommer après relecture, ou les retirer de la section Guides de `src/pages/llms.txt.ts` tant qu'ils ne sont pas rafraîchis. **Fond, à valider** pour les titres.

**B1 (reste).** `public/robots.txt` : nommer `Claude-SearchBot` et `Claude-User`, retirer `anthropic-ai` et `Claude-Web` (obsolètes). Clarification seulement.

**B2 (reste).** `llms-full.txt` et RSL 1.0 absents. Facultatif.

## Citabilité passage par passage

| Article | Passage | Évaluation |
|---|---|---|
| Intune Windows Server | Intro (~110 mots) | Excellente. Quoi, statut (Insider preview), build 29621.1000, versions exclues, absence de date GA, avis. Source et date dites une fois, conforme à la règle maison. |
| idem | H2 « Intune Windows Server : quels serveurs et quelles versions ? » | Excellente. Question + liste de quatre conditions + exclusions. Bloc autonome. |
| idem | H2 « Quelle licence faut-il… ? » | Très bonne forme (question exacte des assistants). |
| idem | Deux H2 « Mon avis » | Moyenne (N4). |
| Panne M365 (en ligne) | Intro + « L'incident en une page » | Forme excellente (heure UTC et Paris, durée, cause), fond dépassé par le rapport définitif (N1). |
| Panne M365 (local, non publié) | Intro + note « Mise à jour du 22 novembre » | Excellente. La mise à jour est dite une fois, en italique, sans alourdir le texte. |
| idem | « Chronologie heure par heure », « Synthèse » | Très bonne. Tableau horaire et synthèse extractibles. |
| DSPM | Intro | Moyenne. Dates fortes, aucune définition. |
| idem | « État de disponibilité au 8 juillet 2026 », « Compte à rebours », « Roadmap » | Bonne forme, fond périmé. Risque de citation erronée. |
| idem | « Licence de base » | Bonne. |
| idem | « Points à re-vérifier avant publication » | Nuisible (C1). |

## Top 5 des changements à plus fort impact

| # | Changement | Fichier(s) | Effort | Impact |
|---|---|---|---|---|
| 1 | Publier la révision du 22/11 de la panne (après OK de Daniel, via `tic-publieur`) | `2026-11-17-panne-microsoft-365-12-novembre.md` + 3 PNG + 3 SVG | 15 min | Très fort : page la plus citable, actuellement fausse sur les causes |
| 2 | Retirer la note interne du DSPM | `2026-07-08-dossier-dspm.md` | 5 min | Fort |
| 3 | Rafraîchir le DSPM : définition en tête, H2 au passé, étude nommée, `updatedDate`, `description`, alt, hero local (**fond, à valider**) | `2026-07-08-dossier-dspm.md`, `public/images/hero/` | 3 à 4 h | Fort |
| 4 | Même traitement pour Entra Agent ID et memberOf (**fond, à valider**) | `dossier-2026-04-15-entra-agent-id.md`, `2026-10-12-entra-memberof-groupes-dynamiques.md` | 2 à 4 h chacun | Fort |
| 5 | « Mis à jour » seulement si `updatedDate > pubDate`, hero `alt` non vide, `lastmod` sur `/about/` | `src/layouts/BlogPost.astro`, `src/components/ArticleBanner.astro`, `astro.config.mjs` | 30 min | Moyen |

## Données structurées pour audit-data.json (catégorie AI Search Readiness)

```json
{
  "category": "AI Search Readiness",
  "date": "2026-12-01",
  "score": 68,
  "previous_score": 59,
  "dimensions": {
    "citability": 66,
    "structural_readability": 72,
    "multimodal": 52,
    "authority_brand": 58,
    "technical_accessibility": 88
  },
  "platforms": {"google_aio": 66, "chatgpt_search": 65, "perplexity": 70, "bing_copilot": 64},
  "crawlers": {"OAI-SearchBot": "allowed", "Claude-SearchBot": "allowed (wildcard)", "PerplexityBot": "allowed", "Googlebot": "allowed (wildcard)", "Bingbot": "allowed (wildcard)", "GPTBot": "allowed", "ClaudeBot": "allowed", "Google-Extended": "allowed", "Applebot-Extended": "allowed", "CCBot": "allowed"},
  "llms_txt": "present, well-formed, build-generated",
  "llms_full_txt": "missing",
  "rsl": "missing",
  "findings": [
    {"id": "N1", "severity": "critical", "status": "new", "file": "src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md", "title": "Révision du 22/11 non publiée, version en ligne périmée"},
    {"id": "C1", "severity": "critical", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "Note interne visible"},
    {"id": "H1", "severity": "high", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "Dossiers périmés sans updatedDate"},
    {"id": "H3", "severity": "high", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "Intro sans définition"},
    {"id": "H4", "severity": "high", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "Statistique 40 % non attribuée"},
    {"id": "N2", "severity": "medium", "status": "new", "file": "src/content/blog/2026-11-19-intune-gestion-windows-server.md", "title": "Mis à jour le jour de publication"},
    {"id": "N3", "severity": "medium", "status": "new", "file": "src/pages/llms.txt.ts", "title": "Descriptions périmées propagées"},
    {"id": "N4", "severity": "medium", "status": "new", "file": "src/content/blog/2026-11-19-intune-gestion-windows-server.md", "title": "Deux H2 Mon avis successifs"},
    {"id": "M2", "severity": "medium", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "alt SCHEMA n et hero alt vide"},
    {"id": "M3", "severity": "medium", "status": "open", "file": "src/content/blog/2026-07-08-dossier-dspm.md", "title": "Hero externe ytimg"},
    {"id": "M6", "severity": "medium", "status": "open", "file": "src/components/BaseHead.astro", "title": "Entité externe faible (sameAs, Wikidata)"},
    {"id": "N5", "severity": "low", "status": "new", "file": "astro.config.mjs", "title": "/about/ sans lastmod"},
    {"id": "C2", "status": "fixed"}, {"id": "C3", "status": "fixed"}, {"id": "H2", "status": "fixed"}, {"id": "H5", "status": "fixed"}
  ]
}
```

## Limites

- Présence YouTube, Reddit et mentions tierces non vérifiables sans recherche web : à confirmer manuellement.
- Scores par plateforme estimés (pas de DataForSEO).
- Seuls trois articles analysés passage par passage. Constats de péremption Entra Agent ID et memberOf repris du 15/11 après contrôle du frontmatter (toujours sans `updatedDate`).
