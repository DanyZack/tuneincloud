# SEO hebdo : semaine du 2026-12-15

Passage `hebdo` (15 décembre, troisième mardi du mois), lancé par la tâche
planifiée `tic-seo-hebdo`. URL auditée : https://tuneincloud.fr. Aucune
correction appliquée au site ni aux articles.

## Synthèse

- `seo-check --published` : 25 articles, 162 alertes (165 le 8 décembre),
  **0 bloquante**. 10 orphelins au lieu de 12.
- Drift : 36 URL du sitemap, 33 sans écart, 3 pages de liste avec deux écarts
  de niveau info chacune, tous attendus (carte du nouvel article). Baselines
  recréées sur ces trois pages.
- Fraîcheur : 11 articles à revoir, les mêmes que le 8 décembre. Les deux
  défauts visibles en ligne sont toujours là : le dossier « Panne » annonce un
  rapport définitif « pour le 20 novembre », et le dossier DSPM affiche sa note
  interne « Points à re-vérifier ».
- Suivis : aucune ligne à échéance ce jour. Quatre contrôles tombent entre le
  16 et le 19 décembre (un J+7, trois J+30) : passage du 22 décembre.
- Issue : `gh` toujours absent du poste, aucune issue créée. Le texte est dans
  `ISSUE.md`, à côté de ce rapport.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

25 fichiers, 162 alertes, 0 bloquante, code de sortie 0.

Ce qui a changé depuis le 8 décembre : la publication de
`2026-12-09-securiser-agents-ia-locaux` (1 426 mots, 5 liens internes, 3 liens
entrants) et le commit `seo: linking` qui l'accompagnait.

| Type | Évolution | Remarque |
|---|---|---|
| orphelins | 12 → 10 | `2026-07-20-purview-entrainternetaccess` et `2026-10-19-copilot-televersement-agents-avances` ont chacun un lien entrant |
| moins de 3 liens internes | en baisse | `2026-10-19-copilot-televersement-agents-avances` passe à 3. Reste `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` (2) |
| title et description hors cible | stable | plan d'action de l'audit du 15 novembre |
| heroImage externe ou vide (7 guides `old-*`) | stable | tolérées sur l'existant |
| alt générique « SCHEMA n » | stable, 3 articles, 7 images | `2026-07-08-dossier-dspm` (3), `dossier-2026-04-15-entra-agent-id` (3), `2026-10-12-entra-memberof-groupes-dynamiques` (1) |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` (« avant le 3 novembre ») |

Articles orphelins (10) : `2026-04-22-windows-entra-passkeys`,
`2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`,
`2026-07-08-dossier-dspm`, `2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`,
`old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`.

## 2. Drift (`drift_compare.py --skip-cwv`, 36 URL de `sitemap-0.xml`)

33 URL correspondent à leur baseline (17 règles, aucune déclenchée), dont le
nouvel article, dont la baseline date de sa publication.

| URL | Règles déclenchées | Lecture |
|---|---|---|
| `/blog/category/actualites/` | `h2_structure_changed` (13 → 14), `content_hash_changed`, info | attendu : carte de l'article du 9 décembre |
| `/blog/category/actualites/articles/` | `h2_structure_changed` (3 → 4), `content_hash_changed`, info | attendu : même cause |
| `/blog/page/2/` | `h2_structure_changed` (4 → 5), `content_hash_changed`, info | attendu : la pagination décale un article |

Aucun écart critique ni warning. `drift_baseline.py` relancé sur ces trois URL
(baselines 57, 58, 59), puis comparaison de contrôle : aucun écart.

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`. Date du jour : 15 décembre 2026.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 4 semaines | la version en ligne annonce le rapport définitif « pour le 20 novembre » (vérifié en ligne ce jour). La révision du 22 novembre attend en local, non commitée, depuis 23 jours | publier la révision avec `/tic-publier` (fond, à valider) |
| `2026-07-08-dossier-dspm` | 5 mois | note interne « Points à re-vérifier » toujours servie (vérifié en ligne ce jour), 14 mentions Preview. Seuil des 6 mois le 8 janvier 2027 | retirer la note, puis `/tic-relire` |
| `old-*` (7 guides Intune) | 2023 | guides de plus de 3 mois, sans sources ni hero | hub « Enrôlement Intune », puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 8 mois | dossier de plus de 6 mois, 21 mentions Preview | `/tic-relire` : statut et licences d'Entra Agent ID |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 9 semaines | échéance passée dans le title. Seuil des 3 mois (guide) le 12 janvier 2027 | nouveau title et `updatedDate` (fond, à valider) |
| `2026-10-19-copilot-televersement-agents-avances` | 8 semaines | échéances du 25 octobre et de fin novembre passées | `/tic-relire` |
| `2026-07-20-purview-entrainternetaccess` | 5 mois | « GA attendue » : échéance passée | `/tic-relire` : statut GA de la DLP réseau |
| `2026-04-14-entra-backupandrecovery` | 8 mois | « Public Preview » (title, description, corps) | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 8 mois | mentions Preview et GA | `/tic-relire` |
| `2026-05-05-dspm-unifie` | 7 mois | « Un dossier complet arrive bientôt » (publié le 8 juillet) | description et lien vers le dossier |
| `2026-10-08-intune-baseline-windows-11-26h2` | 2 mois | 1 mention Preview, v2 du package signalée par l'audit du 1er décembre | `/tic-relire` |

Écartés : `2026-04-29-article-phishing-triage-agent` (mentions Preview
historiques), `2026-11-19-intune-gestion-windows-server`,
`2026-11-16-outlook-faille-ntlm-microsoft-365-apps` et
`2026-12-09-securiser-agents-ia-locaux` (moins de 2 mois, statut réel des
produits).

## 4. Suivis J+7 et J+30

Aucune ligne de `editorial/seo/suivi.md` n'est arrivée à échéance au
15 décembre. `suivi.md` et `mots-cles.md` ne sont pas modifiés.

| Échéance | Contrôle | Page |
|---|---|---|
| 16 décembre | J+7 | `/blog/2026-12-09-securiser-agents-ia-locaux/` |
| 16 décembre | J+30 | `/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps/` |
| 17 décembre | J+30 | `/blog/2026-11-17-panne-microsoft-365-12-novembre/` |
| 19 décembre | J+30 | `/blog/2026-11-19-intune-gestion-windows-server/` |

Ces quatre contrôles seront traités au passage du 22 décembre.

`google_auth.py --check` : toujours aucun jeton OAuth ni compte de service dans
`~/.config/claude-seo/tuneincloud/`. Sans Search Console, ces contrôles ne
mesureront ni position ni clics. `/seo google setup` reste à lancer avant le
22 décembre.

## 5. Contrôles en ligne

| URL | Code | Lecture |
|---|---|---|
| `/robots.txt`, `/sitemap-index.xml`, `/llms.txt` | 200 | correct |
| `/author/poloniodany/` | 404 | ancienne page auteur WordPress, redirection 301 vers `/about/` toujours à poser |
| `/feed/` | 404 | ancien flux WordPress, redirection 301 vers `/rss.xml` toujours à poser |

## 6. Constats écartés

- heroImage externes : tolérées sur l'existant (`CLAUDE.md`).
- Titles et descriptions hors cible : au plan d'action du 15 novembre, non
  renumérotés ici.
- Chantiers de l'audit mensuel (polices, JSON-LD CollectionPage, 404, menu
  mobile, `llms.txt`) : ils restent dans
  `editorial/seo/2026-12-01-audit/ISSUE.md`.

## 7. Hors routine

- **`gh` absent** pour la deuxième semaine : ni dans le `PATH` de Git Bash ni
  dans celui de PowerShell, pas d'installation dans
  `C:\Program Files\GitHub CLI` ni dans `%LOCALAPPDATA%\Programs`. Aucune issue
  SEO n'a donc été ouverte depuis le 1er décembre. Remède : installer GitHub
  CLI (`winget install GitHub.cli`), puis `gh auth login`.
- Le profil `.claude/seo-profile.md` n'a toujours pas de ligne pour l'audit du
  1er décembre (72/100) ni pour les passages hebdo.
- `git pull --ff-only` : réussi (un commit de veille du 14 décembre récupéré).
- Modifications locales non commitées laissées telles quelles (hors périmètre
  de la routine) : révision du dossier « Panne Microsoft 365 » (article, trois
  SVG et trois PNG), six fichiers `editorial/relectures/`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
