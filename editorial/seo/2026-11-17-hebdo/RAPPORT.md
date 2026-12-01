# SEO hebdo : semaine du 2026-11-17

Passage `hebdo` (17 novembre, troisième mardi du mois), lancé par la tâche
planifiée `tic-seo-hebdo`. URL auditée : https://tuneincloud.fr. Aucune
correction appliquée au site ni aux articles. Premier passage de la routine.

## Synthèse

- `seo-check --published` : 23 articles, 172 alertes, **0 bloquante**.
- Drift : 34 URL du sitemap, **aucune régression** (0 critique). Les seuls
  écarts (accueil, `/blog/`, `old-enrollabm`, `old-ios-entreprise`) sont des
  changements attendus des commits du 16 et du 17 novembre.
- Fraîcheur : 7 guides `old-*` de 2023, 1 dossier de plus de 6 mois, 1 échéance
  passée dans un title, 5 articles avec des mentions Preview à vérifier.
- 9 articles orphelins (aucun lien entrant), dont le dossier publié ce matin.
- Suivis J+7 et J+30 : aucun à échéance. Search Console n'est pas branchée.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

23 fichiers, 172 alertes, 0 bloquante. Code de sortie 0 (la CI `seo-check.yml`
passe).

Répartition des alertes non bloquantes :

| Type | Nombre d'articles | Remarque |
|---|---|---|
| title hors 55-60 caractères | 16 | déjà relevé par l'audit du 15 novembre |
| description hors 140-160 caractères | 18 | idem |
| heroImage externe | 11 | tolérée sur l'existant (`CLAUDE.md`) |
| heroImage vide | 7 | les 7 guides `old-*` |
| alt générique « SCHEMA n » | 4 articles, 12 images | dont les 5 schémas du dossier publié ce matin |
| image sans alt | 4 guides `old-*`, 24 images | |
| aucun lien interne | 13 | |
| moins de 3 liens internes | 6 | |
| article orphelin | 9 | voir ci-dessous |
| pas de section « Sources » / aucune source Microsoft | 7 / 2 | guides `old-*` |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` |
| description qui annonce un contenu « à venir » | 1 | `2026-05-05-dspm-unifie` |

Articles orphelins : `2026-04-22-windows-entra-passkeys`,
`2026-04-27-intune-datawarehouse`, `2026-05-05-dspm-unifie`,
`2026-05-18-sso-linux-macos`, `2026-07-08-dossier-dspm`,
`2026-07-20-purview-entrainternetaccess`,
`2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-10-19-copilot-televersement-agents-avances`,
`2026-11-17-panne-microsoft-365-12-novembre`, plus les guides
`old-android-entreprise`, `old-enrollabm`, `old-enrollkme`,
`old-ios-entreprise` (le hub Intune à créer les recevra).

## 2. Drift (`drift_compare.py --skip-cwv`, 34 URL de `sitemap-0.xml`)

| URL | Règles déclenchées | Lecture |
|---|---|---|
| `/` | `h2_structure_changed` (6 → 6), `content_hash_changed` (INFO) | attendu : nouveaux articles en une |
| `/blog/` | `title_changed`, `meta_description_changed` (WARNING), H2 0 → 20 (INFO) | attendu : commit `a480632` (liste paginée, title « Tous les articles », description avec produits). Amélioration, pas une régression |
| `/blog/old-enrollabm/`, `/blog/old-ios-entreprise/` | `content_hash_changed` (INFO) | attendu : commit `6d4c5e8` (images cassées corrigées) |
| 24 autres articles et `/about/` | aucune | |
| 7 pages catégorie, `/blog/page/2/` | pas de baseline | pages apparues après la baseline du 16 novembre |

Aucune règle critique (canonical, noindex, schema, title supprimé, statut
HTTP). Baselines recréées (`drift_baseline.py --skip-cwv`) pour les 4 URL
modifiées et créées pour les 8 URL sans baseline (id 28 à 39, base
`~/.cache/claude-seo/drift/baselines.db`).

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`. Aucun article n'a d'`updatedDate`.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `old-*` (7 guides Intune) | 2023 | guides de plus de 3 mois, sans sources ni hero | consolider dans le hub « Enrôlement Intune » prévu par la carte des mots-clés, puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 7 mois | dossier de plus de 6 mois, 20 mentions Preview | `/tic-relire` : statut d'Entra Agent ID et licences à vérifier sur Learn |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 1 mois | échéance passée dans le title (« avant le 3 novembre ») | nouveau title et `updatedDate` (fond, à valider) |
| `2026-07-20-purview-entrainternetaccess` | 4 mois | « GA attendue entre fin septembre et fin… » : échéance passée | `/tic-relire` : statut GA de la DLP réseau Entra Internet Access |
| `2026-04-14-entra-backupandrecovery` | 7 mois | « Public Preview » (title, description, corps) | `/tic-relire` : statut de Backup and Recovery |
| `2026-04-22-windows-entra-passkeys` | 7 mois | mentions Preview / GA | `/tic-relire` : confirmer la GA et le comportement par défaut |
| `2026-05-05-dspm-unifie` | 6 mois | « Un dossier complet arrive bientôt » (le dossier existe depuis le 8 juillet), partner solutions en preview | description et lien vers le dossier (voir issue) |
| `2026-07-08-dossier-dspm` | 4 mois | 14 mentions Preview | à surveiller : seuil des 6 mois le 8 janvier 2027 |

`2026-04-29-article-phishing-triage-agent` contient 5 mentions « Preview »,
toutes historiques (chronologie de l'agent, passé en GA) : écarté.

## 4. Suivis J+7 et J+30

`editorial/seo/suivi.md` était vide : aucune ligne à échéance. Les deux
publications du 16 et du 17 novembre (antérieures ou contemporaines de la mise
en place du pipeline SEO) n'y figuraient pas : je les ai ajoutées, avec J+7 au
23 et 24 novembre (traités au passage du 24 novembre) et J+30 au 16 et
17 décembre.

`google_auth.py --check` échoue (aucun jeton OAuth ni compte de service dans
`~/.config/claude-seo/tuneincloud/`) : **mesure impossible sans Search
Console**. Les colonnes Position et Clics de `mots-cles.md` restent `n/d`.
Présence dans le sitemap des deux articles : confirmée. Drift : baseline
présente, aucun écart.

## 5. Constats écartés

- heroImage externes : tolérées sur l'existant par le `CLAUDE.md`.
- Titles et descriptions trop longs : déjà au plan d'action de l'audit du
  15 novembre (priorité moyenne). Rappelés dans l'issue en un seul point.
- Pages catégorie sans baseline : ce n'est pas un écart, juste des pages
  récentes. Baselines créées.

## 6. Hors routine

- Fichiers non suivis dans le dépôt, laissés tels quels :
  `editorial/relectures/outlook-faille-ntlm-microsoft-365-apps-issue.md`,
  `editorial/relectures/panne-microsoft-365-12-novembre-issue.md`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
- Le dossier publié ce matin porte cinq `![SCHEMA n]`, alors que la règle du
  `CLAUDE.md` impose un alt descriptif : `seo-check` ne le classe pas en
  bloquant au stade `final`. À corriger dans le script ou dans la checklist du
  publieur.
