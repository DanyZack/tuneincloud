# SEO hebdo : semaine du 2026-12-29

Passage `hebdo` (cinquième mardi du mois), lancé par la tâche planifiée
`tic-seo-hebdo`. Prévu le mardi 29 décembre à 11 h, exécuté le mercredi
30 décembre à 0 h 07 : le dossier garde la date du mardi. URL auditée :
https://tuneincloud.fr. Aucune correction appliquée au site ni aux articles.

## Synthèse

- `seo-check --published` : 25 articles, 162 alertes (162 le 22 décembre),
  **0 bloquante**. 10 orphelins, liste inchangée.
- Drift : 36 URL du sitemap, 36 sans écart. Aucune baseline recréée.
- Fraîcheur : 12 entrées, les 11 du 22 décembre et une nouvelle
  (`old-windowsenroll`, échéance Intune du 15 janvier signalée par la veille).
  Les deux défauts visibles en ligne sont toujours là (dossiers « Panne » et
  DSPM).
- Suivis : aucun contrôle arrivé à échéance. Prochain : J+30 de l'article du
  9 décembre, le 8 janvier 2027.
- Issue : `gh` toujours absent du poste, aucune issue créée. Le texte est dans
  `ISSUE.md`.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

25 fichiers, 162 alertes, 0 bloquante, code de sortie 0. Aucun article publié
ni modifié depuis le 22 décembre (seul commit : la revue de veille du
28 décembre).

| Type | Évolution | Remarque |
|---|---|---|
| orphelins | 10 → 10 | liste ci-dessous |
| title et description hors cible | stable | plan d'action de l'audit du 15 novembre |
| heroImage externe ou vide | stable | tolérées sur l'existant |
| alt générique « SCHEMA n » | stable, 3 articles, 7 images | dossier DSPM (3), Entra Agent ID (3), memberOf (1) |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` (« avant le 3 novembre ») |
| description « à venir » | 1 | `2026-05-05-dspm-unifie`, dossier publié depuis le 8 juillet |

Articles orphelins (10) : `2026-04-22-windows-entra-passkeys`,
`2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`,
`2026-07-08-dossier-dspm`, `2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`,
`old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`.

Le contrôle lit les fichiers locaux : pour le dossier « Panne », il porte sur
la révision locale non commitée, pas sur la version en ligne.

## 2. Drift (`drift_compare.py --skip-cwv`, 36 URL de `sitemap-0.xml`)

Les 36 URL correspondent à leur baseline : statut `ok`, 0 règle déclenchée sur
17. Aucun `drift_baseline.py` relancé.

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`. Les statuts Preview et GA n'ont pas
été revérifiés sur Microsoft Learn pendant ce passage : c'est l'objet des
relectures proposées.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 6 semaines | la version en ligne annonce le rapport définitif « pour le 20 novembre 2026 » (vérifié en ligne ce jour). La révision du 22 novembre attend en local, non commitée | publier la révision avec `/tic-publier` (fond, à valider) |
| `2026-07-08-dossier-dspm` | 5 mois et demi | note interne « Points à re-vérifier avant publication » toujours servie (vérifié en ligne ce jour). Seuil des 6 mois le 8 janvier 2027 | retirer la note, puis `/tic-relire` |
| `old-windowsenroll` (**nouveau**) | 2023 | la veille du 28 décembre signale la fin de la découverte par CNAME EnterpriseEnrollment le 15 janvier 2027 (MC1509780, non relu ici). Le guide ne parle pas du CNAME : rien n'y est faux sur ce point, mais l'information manque | `/tic-relire` avant le 15 janvier, ajout d'un avertissement après vérification sur Learn |
| `old-*` (7 guides Intune, dont le précédent) | 2023 | guides de plus de 3 mois, sans section Sources ni hero | hub « Enrôlement Intune », puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 8 mois et demi | dossier de plus de 6 mois, nombreuses mentions Preview | `/tic-relire` : statut et licences |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 11 semaines | échéance passée dans le title et la description. Seuil des 3 mois (guide) le 12 janvier 2027 | nouveau title et `updatedDate` (fond, à valider) |
| `2026-10-19-copilot-televersement-agents-avances` | 10 semaines | échéance du 25 octobre passée (title et description) | `/tic-relire` |
| `2026-07-20-purview-entrainternetaccess` | 5 mois | description : « GA attendue entre fin septembre et fin octobre 2026 », échéance passée | `/tic-relire` : statut GA |
| `2026-04-14-entra-backupandrecovery` | 8 mois et demi | mentions Public Preview | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 8 mois | mentions Preview et GA | `/tic-relire` |
| `2026-05-05-dspm-unifie` | 8 mois | « Un dossier complet arrive bientôt » (publié le 8 juillet) | description et lien vers le dossier |
| `2026-10-08-intune-baseline-windows-11-26h2` | 2 mois et demi | 1 mention Preview, v2 du package signalée par l'audit du 1er décembre | `/tic-relire` |

Rectification : le rapport du 22 décembre appliquait à la baseline 26H2 le
seuil de 3 mois des guides. C'est une actualité (`category: "actualites"`),
seul le motif Preview et v2 la concerne.

Écartés : `2026-04-29-article-phishing-triage-agent` (mentions Preview
historiques, voir toutefois la section 5), `2026-11-19-intune-gestion-windows-server`,
`2026-11-16-outlook-faille-ntlm-microsoft-365-apps` et
`2026-12-09-securiser-agents-ia-locaux` (moins de 2 mois).

## 4. Suivis J+7 et J+30

Aucune ligne de `editorial/seo/suivi.md` à échéance : les sept contrôles échus
sont cochés, il reste le J+30 du 8 janvier 2027. Vu le calendrier, il sera
traité au passage du 12 janvier (celui du 5 janvier est le passage mensuel).

`google_auth.py --check` : aucun identifiant configuré. L'agent `seo-google`
n'a pas été lancé. `suivi.md` et `mots-cles.md` ne sont pas modifiés.

## 5. Contrôles en ligne

| Contrôle | Résultat | Lecture |
|---|---|---|
| `/robots.txt`, `/sitemap-index.xml`, `/llms.txt` | 200 | correct |
| `/author/poloniodany/` | 404 | redirection 301 vers `/about/` toujours à poser |
| `/feed/` | 404 | redirection 301 vers `/rss.xml` toujours à poser |
| `2026-04-29-article-phishing-triage-agent` (**nouveau**) | commentaire HTML « Notes de livraison » servi dans le code source | invisible pour le lecteur, lisible par les robots : points à vérifier, décompte de mots, consignes de style. À retirer (lignes 71 à 88 du fichier) |

## 6. Constats écartés

- heroImage externes : tolérées sur l'existant (`CLAUDE.md`).
- Titles et descriptions hors cible : au plan d'action du 15 novembre.
- Chantiers de l'audit mensuel : ils restent dans
  `editorial/seo/2026-12-01-audit/ISSUE.md`, à réévaluer le 5 janvier.

## 7. Hors routine

- **`gh` absent** pour la quatrième semaine. Le dépôt GitHub compte 16 issues
  (veille et relecture), **aucune issue SEO** : les corrections proposées
  depuis novembre ne sont visibles que dans les fichiers `ISSUE.md`. Remède :
  `winget install GitHub.cli`, puis `gh auth login`.
- **Search Console non branchée** : `/seo google setup` à lancer avant le
  8 janvier 2027.
- L'historique de `.claude/seo-profile.md` n'a pas de ligne depuis le
  16 novembre. La routine ne peut pas le commiter.
- `git pull --ff-only` : réussi (commit de veille du 28 décembre récupéré).
- Modifications locales non commitées laissées telles quelles : révision du
  dossier « Panne Microsoft 365 » (article, trois SVG, trois PNG), six fichiers
  `editorial/relectures/`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
