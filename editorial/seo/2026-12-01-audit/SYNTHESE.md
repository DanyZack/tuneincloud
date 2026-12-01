# Audit SEO TuneInCloud : synthèse mensuelle du 2026-12-01

- **Passage** : `mensuel` (premier mardi de décembre), lancé par la tâche
  planifiée `tic-seo-hebdo`. Inclut les contrôles de `hebdo`.
- **URL auditée** : https://tuneincloud.fr (`audit_url` du profil)
- **Type** : `publisher`
- **Outil** : plugin claude-seo 2.6.2, 10 agents : technical, content, schema,
  sitemap, performance, visual, geo, agentic, cluster, sxo. `backlinks` non
  relancé (Common Crawl ne contenait pas le domaine le 15/11, aucune source
  gratuite nouvelle).
- **Détail par agent** : `findings/*.md`. Captures : `screenshots/`.
- Aucune correction appliquée au site ni aux articles.

## Score claude-seo : 72/100 (53 le 15/11, +19)

| Catégorie | Poids | 15/11 | 01/12 | Écart | Pourquoi |
|---|---|---|---|---|---|
| Technique | 22 % | 66 | 84 | +18 | en-têtes de sécurité, 301 WordPress 2023, noindex des catégories vides, canonicals et og:url corrects |
| Contenu (E-E-A-T) | 23 % | 62 | 68 | +6 | signature auteur et Person, trois contenus de novembre de très bonne tenue. Freins : échéances passées sans mise à jour, révision du dossier « Panne » non publiée |
| On-Page | 20 % | 46 | 61 | +15 | maillage de 6 à 21 liens, H1 et dates françaises sur /blog/. Reste : 18 articles sur 24 avec title ou description hors cible, title de l'accueil « TuneInCloud » seul |
| Schema | 10 % | 4 | 80 | +76 | graphe JSON-LD complet (WebSite, Organization, Person, BlogPosting, BreadcrumbList), aucune erreur |
| Performance (estimée) | 10 % | 68 | 74 | +6 | cache immutable sur `/_astro/*`, hero avec dimensions et `fetchpriority`. PSI toujours en 429 : score estimé depuis le code |
| GEO | 10 % | 59 | 68 | +9 | llms.txt généré au build, JSON-LD, lastmod |
| Images | 5 % | 45 | 68 | +23 | /blog/ réparée sur mobile. Reste : alt vides sur les cartes, alt « SCHEMA n », hero externes |
| **Total pondéré** | | **53** | **72** | **+19** | |

Annexes, hors calcul : SXO 63/100 (44), Agent-UX 100/100 (stable).

Les progrès viennent tous des correctifs techniques des 15 et 16 novembre
(commits `seo: head`, `schema`, `sitemap`, `config`, `llms`, `linking`). Le
contenu ancien n'a pas bougé : c'est désormais lui qui plafonne le score.

### Limites

- **Search Console non branchée** (`~/.config/claude-seo/tuneincloud/`
  absent) : ni indexation, ni positions, ni clics. La reprise des canonicals
  `.fr` par Google reste invérifiée.
- PageSpeed Insights en 429 (pas de clé API) : Core Web Vitals estimés.
- SERP estimées par WebSearch, index US et non google.fr. DataForSEO non
  branché (décision du 2026-11-17).

---

## Contrôles hebdomadaires

### seo-check (`node scripts/seo-check.mjs --published`)

24 articles, **165 alertes, 0 bloquante** (165 le 24/11). Aucune publication
depuis le 19 novembre. Mêmes familles d'alertes : titles et descriptions
longs, 11 hero externes, 7 guides `old-*` sans hero ni alt, 7 alt « SCHEMA n »
(DSPM 3, Entra Agent ID 3, memberOf 1), échéance passée dans le title de
memberOf, description « à venir » de la brève DSPM unifié. 12 orphelins.

### Drift (35 URL de `sitemap-0.xml`, `--skip-cwv`)

**Aucune règle déclenchée** sur les 35 URL. Aucune baseline recréée. Cohérent :
rien n'a été poussé sur le site depuis le 24 novembre (les commits depuis ne
touchent que `editorial/` et `draft/`).

### Fraîcheur

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 2 semaines | en ligne, annonce encore le rapport définitif « pour le 20 novembre » et « trois facteurs ». Révision du 22/11 prête en local, non commitée (signalé par 4 agents) | publier la révision (`/tic-publier`) |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 7 semaines | « avant le 3 novembre » dans le title | nouveau title, `updatedDate` |
| `2026-10-19-copilot-televersement-agents-avances` | 6 semaines | « choix au 25/10 », « fin novembre » passés | `/tic-relire` |
| `2026-07-20-purview-entrainternetaccess` | 4 mois | GA annoncée « fin septembre à fin octobre » | `/tic-relire` (statut GA) |
| `2026-07-08-dossier-dspm` | 5 mois | « Compte à rebours vers septembre 2026 », note interne ligne 598 toujours en ligne | `/tic-relire` (seuil des 6 mois le 8 janvier) |
| `2026-05-05-dspm-unifie` | 7 mois | « un dossier complet arrive bientôt » | description et lien vers le dossier |
| `dossier-2026-04-15-entra-agent-id` | 7 mois | dossier de plus de 6 mois, Preview | `/tic-relire` |
| `2026-04-14-entra-backupandrecovery` | 7 mois | « Public Preview » dans title et description | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 7 mois | mentions Preview / GA | `/tic-relire` |
| `old-*` (7 guides Intune) | 2023 | sans sources, sans hero | hub « Enrôlement Intune », puis `/tic-relire` |
| `2026-10-08-intune-baseline-windows-11-26h2` | 8 semaines | « deux changements, pas davantage » contredit par une v2 du package (SXO) | `/tic-relire` |

### Suivis J+7 et J+30

`google_auth.py --check` échoue (aucune configuration) : **mesure impossible
sans Search Console**.

| Page | Échéance | Sitemap | Drift | `site:` (indicatif) | Décision |
|---|---|---|---|---|---|
| `/blog/2026-11-19-intune-gestion-windows-server/` | J+7 le 26/11 | présent | aucun écart | non trouvée (it-connect se positionne sur la requête) | laisser, retirer `updatedDate` égal à `pubDate`, poser le lien préparé depuis Intune Suite |

Prochaines échéances : J+30 Outlook NTLM le 16/12, panne le 17/12, Windows
Server le 19/12.

---

## Constats retenus

### Critique

**C1. La version en ligne du dossier « Panne Microsoft 365 » est périmée.**
La révision du 22 novembre (rapport définitif, quatre facteurs, alt
descriptifs, `updatedDate`) attend en local depuis neuf jours. Fond, à
valider : publication par `tic-publieur`. Fichiers :
`src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md`, trois SVG et
trois PNG de schémas.

**C2. Note interne publiée sur le dossier DSPM** (constat C1 du 15/11, non
traité) : « Points à re-vérifier avant publication », ligne 598 de
`src/content/blog/2026-07-08-dossier-dspm.md`. Fond, à valider.

### Haute

**H1. Le pilier Purview est entièrement orphelin et la cannibalisation DSPM
reste ouverte** (K1). Matrice de 35 liens dans `findings/cluster.md` §6, dont
20 prioritaires vers les 12 orphelins, tous ancrés sur une phrase existante.
3 liens sur 37 de la matrice du 15/11 sont en place.

**H2. Échéances passées sans mise à jour** : six articles (voir Fraîcheur).
Seuls 2 articles ont un `updatedDate`, d'où `dateModified` = `datePublished`
partout ailleurs.

**H3. Accueil et /about/ sans title ni description dédiés.** Accueil :
title « TuneInCloud », description générique avec tiret cadratin, og:image
placeholder. /about/ : title « À propos ». Fichiers : `src/pages/index.astro`,
`src/pages/about.astro`, `src/consts.ts`, `src/components/BaseHead.astro`.

**H4. Anciennes URL WordPress en 404** : `/author/poloniodany/`, `/feed/`,
`/category/*`. `public/_redirects` ne couvre que 3 URL.

**H5. Google Fonts par `@import` bloquant** (`src/styles/global.css` l.1) et
préchargement Atkinson inutile (`BaseHead.astro` l.51). Constat H7 du 15/11,
non traité.

**H6. Brève baseline Windows 11 26H2 en décalage d'intention** (SXO) : la
requête « baseline sécurité Windows 11 Intune » appelle un guide durable.
Fond : recibler la brève sur « 26H2 » et ajouter un guide à la carte.

### Moyenne

- M1. `/images/*` servi en `max-age=0` : une ligne à ajouter à `public/_headers`.
- M2. Pas de `src/pages/404.astro` : page Netlify en anglais.
- M3. `/about/` et `/blog/page/2/` sans `lastmod` (`postsFor` dans
  `astro.config.mjs`). `/blog/page/2/` indexable.
- M4. Pas de JSON-LD sur /blog/ et les catégories (CollectionPage).
- M5. 17 alt vides sur 18 cartes de /blog/ (`src/components/ArticleList.astro`
  l.76) et hero d'article en `alt=""` (`ArticleBanner.astro` l.37). Première
  carte en `lazy` sans dimensions.
- M6. 7 alt « SCHEMA n » dans 3 articles.
- M7. Pas de menu de navigation sur mobile (`src/components/Header.astro`
  l.122, `.nav-links { display: none }`).
- M8. `2026-11-19-intune-gestion-windows-server` : « Mis à jour » le jour même
  (`updatedDate` = `pubDate`) et deux H2 « Mon avis » consécutifs.
- M9. Page /about/ : coquilles (« leparc », « séucrité »), Cladéys absent du
  texte alors que le JSON-LD le déclare, encart auteur absent des articles.
- M10. 12 hero externes (dont un PNG de 434 Ko) et 13 Mo de PNG dans
  `public/images/` à convertir en webp.

### Basse

- Format des lignes de `llms.txt` (`- [Titre](url): résumé`), 24 avertissements.
- Organization sans `sameAs` ni `description`, Person sans `image`, `author`
  réduit à un `@id`.
- CSP absente, HSTS sans `includeSubDomains`.
- Liens de catégorie du header et du footer sans slash final (301).
- Bloc IA redondant dans `robots.txt`.

## Révision des clusters (`findings/cluster.md`)

Trous de cluster (ajoutés ou confirmés dans `mots-cles.md`) :

| Mot-clé | Pilier | Format | Carte |
|---|---|---|---|
| enrôlement Intune (hub) | Intune | dossier intune | à créer (existant) |
| Microsoft Agent 365 | IA, futur hub | dossier ia | **ajouté** |
| DLP Copilot Purview (étiquettes incluses) | Purview | guide purview | existant, élargi |
| Security Copilot Microsoft 365 E5 et E7 | Defender | guide defender | existant, renommé |
| Sentinel portail Defender (migration) | Defender | guide defender | **ajouté** |
| désactiver NTLM | Sécurité Windows | guide autre | **ajouté** |
| santé des services Microsoft 365 | Résilience | guide autre | **ajouté** (option) |
| Autopilot device preparation, déployer passkeys, groupe dynamique Entra ID, EPM | Intune, Entra | guides | inchangés |

Cannibalisations : K1 DSPM (ouverte), K2 ADE `old-ios-entreprise` /
`old-enrollabm` (ouverte), **K7 nouvelle** : le brouillon
`src/content/draft/dossier-2026-04-26-purview-new-dspm.md` porte exactement le
titre du dossier DSPM publié (ne jamais le publier, l'archiver hors de
`draft/`). Carte corrigée : Microsoft Perception passe de `planifié` à
`brouillon`.

Proposition d'architecture : séparer un pilier Defender du pilier IA à la
publication de Perception (Perception en tête, guides Security Copilot,
Sentinel et NTLM en rayons), avec Agent 365 comme hub IA.

## Constats écartés

- « Source et date dans chaque phrase » (GEO) : contraire à la règle du
  2026-11-19, non retenu.
- heroImage externes : tolérées sur l'existant (`CLAUDE.md`), rapatriement à
  proposer à `tic-illustrateur` (M10).
- Content-Signal, Markdown, `llms-full.txt`, WebMCP : facultatifs ou sans objet
  pour un blog.
- `public/images/hero/copilot-televersement-agents-avances.jpg` (2 Mo, non
  suivi) : à ne pas committer, le webp existe.

## Hors routine

- Les passages hebdo des 17 et 24 novembre n'ont ni commité leur rapport ni
  ouvert d'issue (aucune issue « SEO » sur le dépôt). Leurs rapports
  (`2026-11-17-hebdo/`, `2026-11-24-hebdo/`) et les lignes de `suivi.md` sont
  commités avec ce rapport.
- La ligne « Historique des audits » de `.claude/seo-profile.md` n'est pas
  modifiée par la routine (hors du périmètre de commit autorisé) : à ajouter
  au prochain `/tic-seo appliquer` (2026-12-01, mensuel, 72/100,
  `editorial/seo/2026-12-01-audit/SYNTHESE.md`).
- Modifications locales non commitées laissées telles quelles : révision du
  dossier « Panne », rapports `editorial/relectures/*`, hero `.jpg`.
