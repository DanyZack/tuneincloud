# SEO hebdo : semaine du 2026-11-24

Passage `hebdo` (24 novembre, quatrième mardi du mois), lancé par la tâche
planifiée `tic-seo-hebdo`. URL auditée : https://tuneincloud.fr. Aucune
correction appliquée au site ni aux articles.

## Synthèse

- `seo-check --published` : 24 articles, 165 alertes (172 la semaine passée),
  **0 bloquante**. La CI `seo-check.yml` passe.
- Drift : 35 URL du sitemap, **aucune régression**. 4 écarts INFO, tous
  attendus (révisions de l'article Intune Windows Server, nouvelle entrée dans
  les listes). Baselines recréées.
- Fraîcheur : mêmes articles que la semaine passée, plus un point nouveau : la
  révision du dossier « Panne Microsoft 365 » (rapport définitif du
  20 novembre) attend en local, non publiée. La version en ligne annonce encore
  un rapport définitif « pour le 20 novembre ».
- 12 articles orphelins, dont le dossier « Panne Microsoft 365 ».
- Suivis J+7 : 2 traités (Outlook NTLM, panne Microsoft 365), sans Search
  Console. Nouveau constat technique : `/author/poloniodany/` (ancienne URL
  WordPress encore indexée) renvoie une 404.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

24 fichiers, 165 alertes, 0 bloquante, code de sortie 0.

| Type | Évolution | Remarque |
|---|---|---|
| title et description hors cible | stable | plan d'action de l'audit du 15 novembre |
| heroImage externe (11) ou vide (7 guides `old-*`) | stable | tolérées sur l'existant |
| alt générique « SCHEMA n » | 3 articles, 7 images (12 la semaine passée) | `2026-07-08-dossier-dspm` (3), `dossier-2026-04-15-entra-agent-id` (3), `2026-10-12-entra-memberof-groupes-dynamiques` (1). Le dossier « Panne » n'en a plus dans sa version locale |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` (« avant le 3 novembre ») |
| description « à venir » | 1 | `2026-05-05-dspm-unifie` |
| `2026-11-19-intune-gestion-windows-server` | aucune alerte | publication de la semaine, conforme |
| `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` | 2 liens internes (cible 3) | |

Articles orphelins (12) : `2026-04-22-windows-entra-passkeys`,
`2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`,
`2026-07-08-dossier-dspm`, `2026-07-20-purview-entrainternetaccess`,
`2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-10-19-copilot-televersement-agents-avances`,
`2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`,
`old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`.
`2026-04-27-intune-datawarehouse` n'est plus orphelin (lien entrant ajouté par
le commit `0c5fef6`).

## 2. Drift (`drift_compare.py --skip-cwv`, 35 URL de `sitemap-0.xml`)

| URL | Règles déclenchées | Lecture |
|---|---|---|
| `/blog/2026-11-19-intune-gestion-windows-server/` | `h2_structure_changed` (9 → 9), `content_hash_changed` (INFO) | attendu : commits `45e776b` et `862209f` (version allégée, avis réorienté) |
| `/blog/category/actualites/`, `/blog/category/actualites/articles/`, `/blog/page/2/` | un H2 de plus, `content_hash_changed` (INFO) | attendu : l'article du 19 novembre entre dans les listes |
| 31 autres URL | aucune | |

Aucune règle critique ni warning. Baselines recréées : id 45
(`intune-gestion-windows-server`), 48 (`category/actualites`), 46
(`category/actualites/articles`), 47 (`page/2`). Incident ponctuel : la
première tentative sur `category/actualites` a échoué sur une erreur TLS
« hostname mismatch ». Relance réussie, certificat vérifié (CN
`tuneincloud.fr`, SAN `tuneincloud.fr` et `www.tuneincloud.fr`). À surveiller
seulement si l'erreur se répète.

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 1 semaine | **nouveau** : la version en ligne s'appuie sur le rapport préliminaire et annonce le définitif « pour le 20 novembre ». La révision d'après le rapport définitif (`updatedDate: 2026-11-22`, schémas refaits, relecture `editorial/relectures/panne-microsoft-365-12-novembre-20261122.md`) est en local, non commitée | publier la révision avec `/tic-publier` (fond, à valider) |
| `old-*` (7 guides Intune) | 2023 | guides de plus de 3 mois, sans sources ni hero | hub « Enrôlement Intune », puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 7 mois | dossier de plus de 6 mois, 20 mentions Preview | `/tic-relire` : statut et licences d'Entra Agent ID |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 6 semaines | échéance passée dans le title | nouveau title et `updatedDate` (fond, à valider) |
| `2026-07-20-purview-entrainternetaccess` | 4 mois | « GA attendue » : échéance passée | `/tic-relire` : statut GA de la DLP réseau Entra Internet Access |
| `2026-04-14-entra-backupandrecovery` | 7 mois | « Public Preview » (title, description, corps) | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 7 mois | mentions Preview / GA | `/tic-relire` |
| `2026-05-05-dspm-unifie` | 6 mois | « Un dossier complet arrive bientôt » (publié le 8 juillet) | description et lien vers le dossier |
| `2026-07-08-dossier-dspm` | 4 mois | 14 mentions Preview | seuil des 6 mois le 8 janvier 2027 |

Écartés : `2026-04-29-article-phishing-triage-agent` (mentions Preview
historiques), `2026-11-19-intune-gestion-windows-server` (16 mentions
« préversion », statut réel du produit, article de 5 jours),
`2026-10-08-intune-baseline-windows-11-26h2` (1 mention, moins de 2 mois).

## 4. Suivis J+7 et J+30

`google_auth.py --check` : aucun jeton OAuth ni compte de service dans
`~/.config/claude-seo/tuneincloud/`. **Mesure impossible sans Search Console.**
Colonnes Position et Clics de `mots-cles.md` laissées à `n/d`.

| Page | Échéance | Sitemap | Drift | Recherche `site:` (indicative) | Décision |
|---|---|---|---|---|---|
| `/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps/` | J+7 le 23/11 | présent | aucun écart | non trouvée | laisser, 3e lien interne via la proposition 2, recontrôle à J+30 |
| `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | J+7 le 24/11 | présent | aucun écart | non trouvée | publier la révision (proposition 1), puis lui donner des liens entrants (proposition 2) |

La recherche `site:` passe par un index tiers (résultats US) : l'absence n'est
pas une preuve de non-indexation Google. Pas d'autre ligne à échéance
(`intune-gestion-windows-server` : J+7 le 26 novembre, traité au passage du
1er décembre).

## 5. Constat technique nouveau

La recherche `site:tuneincloud.fr` renvoie encore d'anciennes URL WordPress :
- `/2023/03/24/i/` : 301 vers `/blog/old-enrollautopilotcloud/` (redirection
  en place, correct) ;
- `/author/poloniodany/` : **404**. Une redirection 301 vers `/about/`
  récupère le signal de cette page auteur (E-E-A-T) au lieu de le perdre.

## 6. Constats écartés

- heroImage externes : tolérées sur l'existant (`CLAUDE.md`).
- Titles et descriptions trop longs : déjà au plan d'action du 15 novembre,
  rappelés en un point.

## 7. Hors routine

- Le passage du 17 novembre a produit `editorial/seo/2026-11-17-hebdo/RAPPORT.md`
  et trois lignes de `suivi.md`, mais n'a ni commité ni ouvert d'issue (aucune
  issue « SEO hebdo » trouvée sur le dépôt). Ce rapport et ces lignes sont
  commités avec celui-ci.
- Modifications locales non commitées laissées telles quelles (hors périmètre
  de la routine) : révision du dossier « Panne Microsoft 365 » (article, trois
  SVG et trois PNG de schémas), rapports `editorial/relectures/*-issue.md` et
  `panne-microsoft-365-12-novembre-20261122.md`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
