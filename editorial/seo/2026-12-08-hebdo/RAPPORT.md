# SEO hebdo : semaine du 2026-12-08

Passage `hebdo` (8 décembre, deuxième mardi du mois), lancé par la tâche
planifiée `tic-seo-hebdo`. URL auditée : https://tuneincloud.fr. Aucune
correction appliquée au site ni aux articles.

## Synthèse

- `seo-check --published` : 24 articles, 165 alertes (165 le 1er décembre),
  **0 bloquante**. 12 orphelins, liste inchangée.
- Drift : 35 URL du sitemap, **aucun écart** (0 critique, 0 warning, 0 info).
  Aucune baseline à recréer.
- Fraîcheur : 11 articles à revoir, les mêmes que le 1er décembre. Rien n'a été
  publié ni corrigé depuis. Deux points restent visibles en ligne : le dossier
  « Panne » annonce toujours un rapport définitif « pour le 20 novembre », et
  le dossier DSPM affiche toujours sa note interne « Points à re-vérifier ».
- Suivis : aucune ligne à échéance cette semaine. Trois J+30 tombent les 16, 17
  et 19 décembre : ils seront traités au passage du 22 décembre.
- Issue : `gh` n'est pas installé sur ce poste, aucune issue créée. L'issue du
  passage mensuel du 1er décembre n'existe pas non plus sur le dépôt. Le texte
  est dans `ISSUE.md`, à côté de ce rapport.

## 1. Contrôle déterministe (`node scripts/seo-check.mjs --published`)

24 fichiers, 165 alertes, 0 bloquante, code de sortie 0. Strictement identique
au passage du 1er décembre : aucun article publié ni modifié dans
`src/content/blog/` depuis.

| Type | Évolution | Remarque |
|---|---|---|
| title et description hors cible | stable | plan d'action de l'audit du 15 novembre |
| heroImage externe (11) ou vide (7 guides `old-*`) | stable | tolérées sur l'existant |
| alt générique « SCHEMA n » | stable, 3 articles, 7 images | `2026-07-08-dossier-dspm` (3), `dossier-2026-04-15-entra-agent-id` (3), `2026-10-12-entra-memberof-groupes-dynamiques` (1) |
| échéance passée dans le title | 1 | `2026-10-12-entra-memberof-groupes-dynamiques` (« avant le 3 novembre ») |
| description « à venir » | 1 | `2026-05-05-dspm-unifie` |
| moins de 3 liens internes | stable | dont `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` (2) et `2026-10-19-copilot-televersement-agents-avances` (2) |

Articles orphelins (12) : `2026-04-22-windows-entra-passkeys`,
`2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`,
`2026-07-08-dossier-dspm`, `2026-07-20-purview-entrainternetaccess`,
`2026-10-12-entra-memberof-groupes-dynamiques`,
`2026-10-19-copilot-televersement-agents-avances`,
`2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`,
`old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`.

## 2. Drift (`drift_compare.py --skip-cwv`, 35 URL de `sitemap-0.xml`)

Les 35 URL correspondent à leur baseline : aucune règle déclenchée sur les 17
contrôlées (canonical, noindex, H1, title, description, schémas, structure des
H2, empreinte du contenu). Aucune erreur réseau ni TLS cette semaine.

## 3. Fraîcheur

Référence : `updatedDate`, sinon `pubDate`. Date du jour : 8 décembre 2026.

| Article | Âge | Motif | Proposition |
|---|---|---|---|
| `2026-11-17-panne-microsoft-365-12-novembre` | 3 semaines | la version en ligne s'appuie sur le rapport préliminaire et annonce le définitif « pour le 20 novembre » (vérifié en ligne ce jour). La révision du 22 novembre attend en local, non commitée, depuis 16 jours | publier la révision avec `/tic-publier` (fond, à valider) |
| `2026-07-08-dossier-dspm` | 5 mois | note interne « Points à re-vérifier avant publication » toujours servie (vérifié en ligne ce jour), 14 mentions Preview. Seuil des 6 mois le 8 janvier 2027 | retirer la note, puis `/tic-relire` |
| `old-*` (7 guides Intune) | 2023 | guides de plus de 3 mois, sans sources ni hero | hub « Enrôlement Intune », puis `/tic-relire` guide par guide |
| `dossier-2026-04-15-entra-agent-id` | 8 mois | dossier de plus de 6 mois, 20 mentions Preview | `/tic-relire` : statut et licences d'Entra Agent ID |
| `2026-10-12-entra-memberof-groupes-dynamiques` | 8 semaines | échéance passée dans le title. Seuil des 3 mois (guide) le 12 janvier 2027 | nouveau title et `updatedDate` (fond, à valider) |
| `2026-10-19-copilot-televersement-agents-avances` | 7 semaines | échéances du 25 octobre et de fin novembre passées | `/tic-relire` |
| `2026-07-20-purview-entrainternetaccess` | 4 mois et demi | « GA attendue » : échéance passée | `/tic-relire` : statut GA de la DLP réseau |
| `2026-04-14-entra-backupandrecovery` | 8 mois | « Public Preview » (title, description, corps) | `/tic-relire` |
| `2026-04-22-windows-entra-passkeys` | 7 mois et demi | mentions Preview et GA | `/tic-relire` |
| `2026-05-05-dspm-unifie` | 7 mois | « Un dossier complet arrive bientôt » (publié le 8 juillet) | description et lien vers le dossier |
| `2026-10-08-intune-baseline-windows-11-26h2` | 2 mois | franchit le seuil des 2 mois, 1 mention Preview, v2 du package signalée par l'audit | `/tic-relire` |

Écartés : `2026-04-29-article-phishing-triage-agent` (mentions Preview
historiques), `2026-11-19-intune-gestion-windows-server` (16 mentions
« préversion », statut réel du produit, article de moins de 2 mois),
`2026-11-16-outlook-faille-ntlm-microsoft-365-apps` (1 mention, moins de
2 mois).

## 4. Suivis J+7 et J+30

Aucune ligne de `editorial/seo/suivi.md` n'arrive à échéance : les trois J+7
sont cochés, les J+30 tombent le 16 décembre (Outlook NTLM), le 17 (panne
Microsoft 365) et le 19 (Intune Windows Server). `suivi.md` et `mots-cles.md`
ne sont pas modifiés.

`google_auth.py --check` : toujours aucun jeton OAuth ni compte de service dans
`~/.config/claude-seo/tuneincloud/`. Sans Search Console, les J+30 de la
semaine du 22 décembre ne mesureront ni position ni clics. C'est le moment de
lancer `/seo google setup` pour que ces trois contrôles servent à quelque
chose.

## 5. Contrôles en ligne

| URL | Code | Lecture |
|---|---|---|
| `/robots.txt`, `/sitemap-index.xml`, `/llms.txt` | 200 | correct |
| `/author/poloniodany/` | 404 | ancienne page auteur WordPress, redirection 301 vers `/about/` toujours à poser |
| `/feed/` | 404 | ancien flux WordPress, redirection 301 vers `/rss.xml` toujours à poser |

## 6. Constats écartés

- heroImage externes : tolérées sur l'existant (`CLAUDE.md`).
- Titles et descriptions trop longs : au plan d'action du 15 novembre, non
  renumérotés ici.
- Chantiers de l'audit mensuel (polices, JSON-LD CollectionPage, 404, menu
  mobile, `llms.txt`) : ils restent dans
  `editorial/seo/2026-12-01-audit/ISSUE.md`, points 7 à 13, 15, 17 et 18.

## 7. Hors routine

- **`gh` absent** : ni dans le `PATH` de Git Bash ni dans celui de PowerShell,
  et pas d'installation dans `C:\Program Files\GitHub CLI`. La routine ne peut
  donc pas ouvrir d'issue, et le connecteur GitHub lui est interdit en écriture
  (formulaire bloquant). La liste des issues du dépôt (lecture seule) ne
  contient aucune issue « SEO hebdo » ni « SEO mensuel » : celle du
  1er décembre n'a pas été créée non plus. Remède : installer GitHub CLI
  (`winget install GitHub.cli`), puis `gh auth login`.
- Le profil `.claude/seo-profile.md` n'a pas de ligne pour l'audit du
  1er décembre (72/100) : c'est le point 20 de l'issue mensuelle, repris ici.
- Modifications locales non commitées laissées telles quelles (hors périmètre
  de la routine) : révision du dossier « Panne Microsoft 365 » (article, trois
  SVG et trois PNG), cinq rapports `editorial/relectures/`,
  `public/images/hero/copilot-televersement-agents-avances.jpg`.
