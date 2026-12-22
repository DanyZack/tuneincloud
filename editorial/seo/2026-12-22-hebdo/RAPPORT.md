# SEO hebdo : semaine du 2026-12-22

Passage `hebdo` (22 décembre, quatrième mardi du mois), lancé par la tâche
planifiée `tic-seo-hebdo`. URL auditée : https://tuneincloud.fr. Aucune
correction appliquée au site ni aux articles.

## Synthèse

- `seo-check --published` : 25 articles, 162 alertes (162 le 15 décembre),
  **0 bloquante**. 10 orphelins, liste inchangée.
- Drift : 36 URL du sitemap, 36 sans écart (17 règles, aucune déclenchée).
  Aucune baseline recréée.
- Fraîcheur : 11 articles à revoir, les mêmes que le 15 décembre. Les deux
  défauts visibles en ligne sont toujours là : le dossier « Panne » annonce un
  rapport définitif « pour le 20 novembre », et le dossier DSPM affiche sa note
  interne « Points à re-vérifier ».
- Suivis : quatre contrôles traités (un J+7, trois J+30), tous sans Search
  Console, donc sans position ni clics. Décisions posées sur le maillage.
- Issue : `gh` toujours absent du poste (troisième semaine), aucune issue
  créée. Le texte est dans `ISSUE.md`, à côté de ce rapport.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

25 fichiers, 162 alertes, 0 bloquante, code de sortie 0. Aucun article publié
ni modifié depuis le 15 décembre (seul commit de la semaine : la revue de
veille du 21 décembre), le résultat est donc identique.

| Type | Évolution | Remarque |
|---|---|---|
| orphelins | 10 → 10 | liste ci-dessous |
| moins de 3 liens internes (articles récents) | stable | `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` (2 liens internes, 1 lien entrant) |
| title et description hors cible | stable | plan d'action de l'audit du 15 novembre |
| heroImage externe ou vide | stable | tolérées sur l'existant |
| alt générique « SCHEMA n » | stable, 3 articles, 7 images | dossier DSPM (3), Entra Agent ID (3), memberOf (1) |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` (« avant le 3 novembre ») |

Articles orphelins (10) : `2026-04-22-windows-entra-passkeys`,
`2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`,
`2026-07-08-dossier-dspm`, `2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`,
`old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`.

Le contrôle lit les fichiers locaux : pour le dossier « Panne », il porte sur
la révision locale non commitée, pas sur la version en ligne.

## 2. Drift (`drift_compare.py --skip-cwv`, 36 URL de `sitemap-0.xml`)

Les 36 URL correspondent à leur baseline : statut `ok`, 0 règle déclenchée sur
17, aucun écart critique, warning ou info. Aucun `drift_baseline.py` relancé.

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`. Date du jour : 22 décembre 2026.
Liste reprise du 15 décembre, aucun article n'ayant changé depuis.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 5 semaines | la version en ligne annonce le rapport définitif « pour le 20 novembre » (vérifié en ligne ce jour). La révision du 22 novembre attend en local, non commitée, depuis 30 jours | publier la révision avec `/tic-publier` (fond, à valider) |
| `2026-07-08-dossier-dspm` | 5 mois et demi | note interne « Points à re-vérifier » toujours servie (vérifié en ligne ce jour), 14 mentions Preview. Seuil des 6 mois le 8 janvier 2027 | retirer la note, puis `/tic-relire` |
| `old-*` (7 guides Intune) | 2023 | guides de plus de 3 mois, sans sources ni hero | hub « Enrôlement Intune », puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 8 mois | dossier de plus de 6 mois, 21 mentions Preview | `/tic-relire` : statut et licences d'Entra Agent ID |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 10 semaines | échéance passée dans le title. Seuil des 3 mois (guide) le 12 janvier 2027 | nouveau title et `updatedDate` (fond, à valider) |
| `2026-10-19-copilot-televersement-agents-avances` | 9 semaines | échéances du 25 octobre et de fin novembre passées | `/tic-relire` |
| `2026-07-20-purview-entrainternetaccess` | 5 mois | « GA attendue » : échéance passée | `/tic-relire` : statut GA de la DLP réseau |
| `2026-04-14-entra-backupandrecovery` | 8 mois | « Public Preview » (title, description, corps) | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 8 mois | mentions Preview et GA | `/tic-relire` |
| `2026-05-05-dspm-unifie` | 7 mois et demi | « Un dossier complet arrive bientôt » (publié le 8 juillet) | description et lien vers le dossier |
| `2026-10-08-intune-baseline-windows-11-26h2` | 2 mois et demi | 1 mention Preview, v2 du package signalée par l'audit du 1er décembre. Seuil des 3 mois (guide) le 8 janvier 2027 | `/tic-relire` |

Écartés : `2026-04-29-article-phishing-triage-agent` (mentions Preview
historiques), `2026-11-19-intune-gestion-windows-server`,
`2026-11-16-outlook-faille-ntlm-microsoft-365-apps` et
`2026-12-09-securiser-agents-ia-locaux` (moins de 2 mois, statut réel des
produits).

## 4. Suivis J+7 et J+30

`google_auth.py --check` : toujours aucun jeton OAuth ni compte de service dans
`~/.config/claude-seo/tuneincloud/`. **Mesure impossible sans Search Console** :
ni indexation, ni requêtes, ni position, ni clics. L'agent `seo-google` n'a pas
été lancé. Les colonnes Position et Clics de `mots-cles.md` restent à `n/d`,
le fichier n'est pas modifié.

Contrôles de repli : code HTTP, présence dans `sitemap-0.xml`, drift, et une
recherche web `site:tuneincloud.fr <mot-clé>`. Cette dernière ne renvoie aucune
page du site pour les quatre requêtes, mais le moteur utilisé (index US) ne
semble pas respecter l'opérateur `site:` : le résultat n'est pas une preuve de
non-indexation.

| Échéance | Contrôle | Page | HTTP | Sitemap | Drift | Décision |
|---|---|---|---|---|---|---|
| 16 décembre | J+7 | `/blog/2026-12-09-securiser-agents-ia-locaux/` | 200 | oui | aucun écart | laisser (5 liens internes, 3 liens entrants) |
| 16 décembre | J+30 | `/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps/` | 200 | oui | aucun écart | relier davantage : 3e lien interne, un seul lien entrant |
| 17 décembre | J+30 | `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | 200 | oui | aucun écart | relier davantage (orphelin), après publication de la révision du 22 novembre |
| 19 décembre | J+30 | `/blog/2026-11-19-intune-gestion-windows-server/` | 200 | oui | aucun écart | laisser, poser le lien préparé depuis Intune Suite. it-connect.fr est positionné sur le sujet |

Ces décisions reposent sur le maillage seul, faute de données de recherche.
Les quatre cases sont cochées dans `editorial/seo/suivi.md`. Prochaine
échéance : J+30 de l'article du 9 décembre, le 8 janvier 2027 (passage du
12 janvier).

Sur la panne du 12 novembre, la recherche montre une concurrence dense
(it-connect.fr, next.ink, lemondeinformatique.fr, selectra.info) : un dossier
orphelin dont le texte en ligne est périmé a peu de chances d'y remonter.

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

- **`gh` absent** pour la troisième semaine (ni dans le `PATH`, ni dans
  `C:\Program Files\GitHub CLI`). Aucune issue SEO n'a été ouverte depuis le
  1er décembre. Remède : `winget install GitHub.cli`, puis `gh auth login`.
- **Search Console non branchée** : les suivis J+7 et J+30 restent aveugles.
  `/seo google setup` à lancer avant le 8 janvier 2027.
- Le profil `.claude/seo-profile.md` n'a toujours pas de ligne pour l'audit du
  1er décembre (72/100) ni pour les passages hebdo. La routine ne peut pas le
  commiter (hors des fichiers autorisés).
- `git pull --ff-only` : réussi (commit de veille du 21 décembre récupéré).
- Le passage a démarré à 14 h 40 au lieu de 11 h.
- Modifications locales non commitées laissées telles quelles : révision du
  dossier « Panne Microsoft 365 » (article, trois SVG et trois PNG), six
  fichiers `editorial/relectures/`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
