# Audit Contenu et On-Page : tuneincloud.fr (2026-12-01)

Périmètre : 24 articles de `src/content/blog/` (17 de 2026, 7 guides `old-*` de 2023) et `src/pages/about.astro`. Brouillons exclus. Référence : audit du 2026-11-15 (`editorial/seo/2026-11-15-audit/findings/content.md`, Contenu 62, On-Page 46).

Méthode : `node scripts/seo-check.mjs --published` (24 fichiers, 165 alertes, 0 bloquante), extraction scriptée des métadonnées et des résidus de charte, `metadata_template.py` sur les 24 paires title/description (heuristique, sans modèle), rendu de la page en ligne `/blog/2026-11-19-intune-gestion-windows-server/` (récupération brute, sans navigateur), lecture complète des trois nouveaux contenus, historique git depuis le 2026-11-14. Aucun service payant. Aucun fichier du dépôt modifié hors de ce rapport.

Point d'attention préalable : la copie de travail contient une révision non commitée de `2026-11-17-panne-microsoft-365-12-novembre.md` (mise à jour du 22 novembre). Le site en ligne sert la version du 17 novembre. Les constats ci-dessous distinguent les deux.

## Scores

| Indicateur | 2026-11-15 | 2026-12-01 | Delta |
|---|---|---|---|
| **Contenu (E-E-A-T)** | 62 | **68** | +6 |
| **On-Page** | 46 | **61** | +15 |
| E-E-A-T pondéré (modèle interne du skill, Google ne publie aucune pondération) | 56 | 64 | +8 |
| Citabilité IA | 58 | 67 | +9 |
| Risque de métadonnées gabarisées | faible | faible (`site_risk: low`, `templated_ratio: 0.0`, `shared_cta_phrases` vide) | = |

### E-E-A-T détaillé

| Facteur | Poids | 11-15 | 12-01 | Constat |
|---|---|---|---|---|
| Experience | 20 % | 55 | 63 | Les trois nouveaux contenus portent un avis à la première personne argumenté (Intune Windows Server : deux sections « Mon avis » et une recommandation NIS2, brève Outlook : atténuation pratiquée, dossier panne : plan d'action administrateur). Les brèves d'avril à juillet restent sans signal d'expérience. |
| Expertise | 25 % | 70 | 74 | Niveau de précision rare sur le récent : builds Office par canal, build Windows Server 29621.1000, licences Defender requises, tableau Intune, Arc et ConfigMgr. Sources Microsoft Learn et MSRC systématiques. |
| Authoritativeness | 25 % | 50 | 66 | Corrigé : signature « Par Daniel POLÒNIO » liée à `/about/` (`rel="author"`), JSON-LD `Person` avec `jobTitle`, `worksFor` Cladéys, `knowsAbout`, `sameAs` LinkedIn et GitHub, vérifié en ligne. Reste : la page About ne mentionne toujours pas Cladéys, ni certification, ni photo. |
| Trustworthiness | 30 % | 50 | 56 | Progrès : `updatedDate` utilisé sur 2 articles, liens morts corrigés, 301 WordPress en place. Freins : 6 contenus annoncent des échéances passées sans mise à jour, la version en ligne du dossier panne annonce encore le rapport « du 20 novembre » comme à venir, page About sans adresse mail et avec deux coquilles. |

## Ce qui a évolué depuis le 2026-11-15

| Constat du 11-15 | Statut | Preuve |
|---|---|---|
| 1. Auteur invisible et non balisé (Critique) | **Corrigé** | `src/layouts/BlogPost.astro` (byline), `src/lib/schema` (graphe `BlogPosting` + `Person`), commits `50f2e6b`, `de41a3b`, vérifié sur la page en ligne |
| 6. `og:image` placeholder, `og:type: website` | **Corrigé** | En ligne : `og:type=article`, `og:image` = hero de l'article |
| 5. Liens internes morts vers `/2023/...` | **Corrigé** | Commit `771b802`, plus aucune occurrence de `tuneincloud.fr/20` dans les articles, `public/_redirects` en 301 |
| Images cassées des guides `old-*` | **Corrigé** | Commit `6d4c5e8`, images rapatriées en `/images/old/` |
| 2. Contenu périmé sans `updatedDate` | **Reste, aggravé** | 0 mise à jour sur les 5 articles cités, deux échéances supplémentaires passées (voir H2) |
| 3. Cannibalisation DSPM | **Reste** | `2026-05-05-dspm-unifie.md` promet toujours « Un dossier complet arrive bientôt », 0 lien vers le dossier |
| 4. Maillage interne faible | **Partiellement corrigé** | 19 liens contextuels (contre 6), orphelins 12 sur 24 (contre 15 sur 21), mais 15 articles sans aucun lien sortant |
| 7. Titles et descriptions hors cible | **Reste** | 6 titles sur 24 et 6 descriptions sur 24 en 55-60 et 140-160 : uniquement les contenus d'octobre et novembre |
| 8. Guides `old-*` datés | **Reste** | 32 « Azure AD » (24 dans `old-modejonctionwindows.md`), 5 « en cours de rédaction » dans `old-windowsenroll.md` |
| 9. Brèves au format article, dossiers sans `subcategory` | **Reste** | SSO (1032 mots), Purview EIA (1002), DSPM unifié (690) toujours en `breves`, `2026-07-08-dossier-dspm.md` et `dossier-2026-04-15-entra-agent-id.md` toujours sans `subcategory` |
| 10. Expérience faible dans les brèves anciennes | **Reste** (le neuf est conforme) | |
| 11. Page About | **Reste** | « leparc », « séucrité », « mail pro à venir », Cladéys absent du texte |
| 12. Hero images tierces | **Reste** | 11 articles en `heroImage` externe, 7 `old-*` sans hero |
| 14. Résidus de charte | **Reste** | Tirets cadratins : `dossier-2026-04-15-entra-agent-id.md` (26), `old-enrollkme.md` (5), `2026-04-27-intune-datawarehouse.md` (3). Numéros MC dans le corps : `2026-07-08-dossier-dspm.md` (14 occurrences, Sources comprises) |
| **Nouveau** : dossier panne en ligne périmé, mise à jour prête mais non publiée | Nouveau | voir H1 |
| **Nouveau** : dossier panne orphelin | Nouveau | 0 lien entrant |
| **Nouveau** : `alt` génériques « SCHEMA n » | Nouveau constat (préexistant) | 7 images de schémas, désormais lues par les moteurs IA |
| **Nouveau** : section « Source » ou « Sources » selon l'article | Nouveau | intitulé non homogène |

## Tableau des métadonnées (cible title 55-60, description 140-160)

Longueurs en caractères Unicode, hors guillemets.

| Fichier | Title | Description | Mots |
|---|---|---|---|
| 2026-04-14-entra-backupandrecovery.md | 80 long | 166 long, tiret cadratin | 313 |
| 2026-04-16-IntuneSuite-in-M365.md | 64 long | 168 long | 386 |
| 2026-04-22-windows-entra-passkeys.md | 81 long | 261 long | 481 |
| 2026-04-27-intune-datawarehouse.md | 89 long | 203 long | 480 |
| 2026-04-29-article-claude-copilot-m365.md | 96 long | 197 long | 1240 |
| 2026-04-29-article-phishing-triage-agent.md | 81 long | 220 long | 1631 |
| 2026-05-05-dspm-unifie.md | 88 long | 236 long, promesse « à venir » | 690 |
| 2026-05-18-SSO-Linux-MacOS.md | 72 long | 290 long | 1032 |
| 2026-07-08-dossier-dspm.md | 88 long | 197 long | 4144 |
| 2026-07-20-purview-entrainternetaccess.md | 63 long | 214 long | 1002 |
| 2026-10-08-intune-baseline-windows-11-26h2.md | 56 OK | 155 OK | 497 |
| 2026-10-12-entra-memberof-groupes-dynamiques.md | 60 OK mais échéance passée | 159 OK | 1155 |
| 2026-10-19-copilot-televersement-agents-avances.md | 59 OK | 148 OK | 525 |
| 2026-11-16-outlook-faille-ntlm-microsoft-365-apps.md | 56 OK | 160 OK | 506 |
| 2026-11-17-panne-microsoft-365-12-novembre.md | 58 OK | 152 OK | 3367 |
| 2026-11-19-intune-gestion-windows-server.md | 58 OK | 157 OK | 1484 |
| dossier-2026-04-15-entra-agent-id.md | 85 long | 191 long | 2683 |
| old-android-entreprise.md | 30 court | 56 court | 2638 |
| old-enrollabm.md | 69 long | 50 court | 762 |
| old-enrollautopilotcloud.md | 79 long | 47 court | 1810 |
| old-enrollkme.md | 53 court | 110 court | 1027 |
| old-ios-entreprise.md | 22 court | 116 court | 1719 |
| old-modejonctionwindows.md | 46 court | 86 court | 944 |
| old-windowsenroll.md | 19 court | 84 court | 1662 |

Les propositions de titles et descriptions du 2026-11-15 restent valables (section « Pistes de titles » de l'audit précédent). La chaîne éditoriale actuelle produit des métadonnées conformes à chaque publication : le stock d'avant octobre est le seul à reprendre.

## Structure H1/H2 et lisibilité

- H1 unique par page, généré par la bannière à partir du `title` (vérifié en ligne). Conforme.
- Nouveaux contenus : H2 descriptifs et porteurs d'entité (« Intune Windows Server : quels serveurs et quelles versions ? », « Quelle licence faut-il pour gérer Windows Server avec Intune ? »). Les H2 en question sont exactement ce que les moteurs IA extraient. Le dossier panne a une hiérarchie H2/H3 propre (« Les impacts mesurés » avec trois H3, plan d'action en cinq H3) et une synthèse en tableau.
- Lisibilité : phrases courtes, vocabulaire technique maîtrisé, aucune tournure marketing relevée dans le neuf. Le dossier panne (3367 mots) reste lisible grâce à sa chronologie en tableau et à ses cinq schémas.
- Les brèves d'avril à octobre gardent les H2 génériques « Ce qui change concrètement » et « Points d'attention » (constat 13 du 11-15, inchangé).
- `old-android-entreprise.md` : H2 « Prérequis » et « Étapes de configuration » répétés au lieu de H3 (inchangé).

## Contenu mince et format

Aucun contenu mince. Le plus court (`2026-04-14-entra-backupandrecovery.md`, 313 mots) est une brève dans sa fourchette. Les trois nouveaux contenus respectent leur format : brève Outlook 506 mots (limite haute), article Intune 1484 mots (fourchette 800-1500), dossier panne 3367 mots (1500-4000).

## Constats classés

### Critique

Aucun. L'unique constat critique du 11-15 (auteur non balisé) est corrigé.

### Haute

1. **Dossier panne en ligne périmé, révision prête mais non publiée.** La version servie depuis le 17 novembre annonce « Le rapport définitif est annoncé pour le 20 novembre 2026 » et sa synthèse donne « Prochaine échéance : Rapport définitif le 20 novembre 2026 ». Elle explique aussi la propagation par des cloisons défaillantes, explication que le rapport définitif abandonne. La copie de travail contient une révision complète (`updatedDate: 2026-11-22`, quatre facteurs, cinq schémas avec `alt` descriptifs, rapport `editorial/relectures/panne-microsoft-365-12-novembre-20261122.md`) qui n'a jamais été commitée. Pour un dossier qui vise la citation, c'est une information fausse servie aux moteurs IA depuis onze jours. Fichier : `src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md`. Correctif : relecture de Daniel puis publication par `tic-publieur` (fond, à valider).
2. **Échéances passées sans mise à jour (aggravé).** Au 1er décembre :
   - `2026-10-12-entra-memberof-groupes-dynamiques.md` : title « avant le 3 novembre » faux depuis un mois.
   - `2026-10-19-copilot-televersement-agents-avances.md` : choix du 25 octobre et bouton Plugins « d'ici fin novembre », tous deux dépassés.
   - `2026-07-20-purview-entrainternetaccess.md` : description « GA attendue entre fin septembre et fin octobre 2026 », conseil « avant fin octobre 2026 ».
   - `2026-07-08-dossier-dspm.md` et `2026-05-05-dspm-unifie.md` : calendriers 2026 dépassés.
   Correctif : vérifier l'état actuel sur Microsoft Learn ou le Message Center, réécrire les passages concernés au passé, ajouter `updatedDate` (fond, à valider). Pour memberOf, le title seul peut devenir « Entra ID : remplacer les règles memberOf après le gel du 3 novembre » ou équivalent (fond, à valider).
3. **Cannibalisation DSPM inchangée.** `2026-05-05-dspm-unifie.md` promet dans sa description et dans « Et après » un dossier publié depuis le 8 juillet, sans lien vers lui. Correctif : remplacer la promesse par un lien vers `/blog/2026-07-08-dossier-dspm/` et retirer « Un dossier complet arrive bientôt sur TuneInCloud » de la description (fond, à valider pour le texte, la description relève des métadonnées).
4. **Maillage interne encore à moitié construit.** 19 liens contextuels sur 24 articles. 12 orphelins : `2026-04-22-windows-entra-passkeys`, `2026-05-05-dspm-unifie`, `2026-05-18-sso-linux-macos`, `2026-07-08-dossier-dspm`, `2026-07-20-purview-entrainternetaccess`, `2026-10-12-entra-memberof-groupes-dynamiques`, `2026-10-19-copilot-televersement-agents-avances`, `2026-11-17-panne-microsoft-365-12-novembre`, `old-android-entreprise`, `old-enrollabm`, `old-enrollkme`, `old-ios-entreprise`. 15 articles n'ont aucun lien sortant (les 10 contenus d'avril à juillet, `dossier-2026-04-15-entra-agent-id`, et 4 `old-*`). La liste de liens à créer du 11-15 reste à appliquer. Ajouts pour le neuf : `2026-10-19-copilot-televersement-agents-avances` vers `dossier-2026-04-15-entra-agent-id` (agents et identités), et, pour sortir le dossier panne de l'orphelinat, un renvoi retour depuis `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` (le dossier cite déjà la brève, même cycle de Patch Tuesday). Correctif : `/tic-seo linking` (simple phrase de renvoi, fond, à valider au cas par cas).

### Moyenne

5. **Titles et descriptions hors cible sur 18 articles sur 24.** Inchangé, voir tableau. Correctif : appliquer les pistes du 11-15, en commençant par les articles à fort potentiel de requête (`2026-04-22-windows-entra-passkeys.md`, `2026-07-08-dossier-dspm.md`, `dossier-2026-04-15-entra-agent-id.md`, `old-windowsenroll.md`, `old-ios-entreprise.md`). Le title est aussi le H1 affiché.
6. **`alt` génériques « SCHEMA n » sur 7 schémas.** `2026-07-08-dossier-dspm.md` (3), `dossier-2026-04-15-entra-agent-id.md` (3), `2026-10-12-entra-memberof-groupes-dynamiques.md` (1), plus les 3 schémas de la version en ligne du dossier panne (corrigés dans la copie de travail). Les moteurs IA lisent l'`alt`, la règle du `CLAUDE.md` impose 80 à 125 caractères descriptifs. Correctif : réécrire les `alt` (pas de changement de fond).
7. **Guides `old-*` datés.** 32 occurrences d'« Azure AD », 5 sous-guides « en cours de rédaction » depuis 2023 dans `old-windowsenroll.md`, aucune section Sources (7 sur 7), aucune source Microsoft dans `old-enrollkme.md` et `old-modejonctionwindows.md`, 54 images sans `alt`. Correctif : retirer les mentions « en cours de rédaction » (fond, à valider), renommer Azure AD en Entra ID avec `updatedDate`, ajouter les `alt`.
8. **Formats incohérents.** Trois brèves au-delà de 690 mots en `breves`, deux dossiers sans `subcategory`. Correctif : `subcategory: "articles"` pour SSO et Purview EIA, `purview` et `entra` (ou `ia`) pour les dossiers. L'URL ne change pas (fond, à valider pour le reclassement).
9. **Page About.** Coquilles « leparc » (ligne 62) et « séucrité » (ligne 76), « mail pro à venir », Cladéys absent du texte alors que le JSON-LD `Person` le déclare en `worksFor`. Un évaluateur compare les deux. Correctif : `src/pages/about.astro`, corriger les coquilles, nommer Cladéys, ajouter une adresse de contact.

### Basse

10. **Intitulé de section des sources non homogène.** « Source » dans la brève Outlook et le dossier panne, « Sources » dans l'article Intune. Le contrôle `seo-check` cherche « Sources ». Correctif : harmoniser sur « Sources » dans le gabarit des skills.
11. **Identifiants d'incident dans le corps du dossier panne.** EX1550543 et MO1550821 apparaissent 8 fois. Ce ne sont pas des numéros MC, la règle de charte ne s'applique pas à la lettre, mais l'esprit (« sources et dates sans lourdeur ») invite à les citer une fois puis dans la synthèse et les Sources (fond, à valider).
12. **Hero images externes** sur 11 articles et absentes sur les 7 `old-*` (l'`og:image` retombe alors sur le placeholder). Rapatrier à chaque mise à jour.
13. **Résidus de charte** sur l'ancien : 26 tirets cadratins dans `dossier-2026-04-15-entra-agent-id.md`, 14 numéros MC dans `2026-07-08-dossier-dspm.md`, « nous » dans `old-modejonctionwindows.md` et `old-windowsenroll.md`, tiret cadratin dans la description de `2026-04-14-entra-backupandrecovery.md`.
14. **`dateModified` égal à `datePublished`** sur l'article Intune (`updatedDate: 2026-11-19` posé le jour de la publication). Sans effet négatif, mais le champ n'a de valeur que s'il signale une vraie révision. Correctif : ne poser `updatedDate` qu'à la première révision réelle.

## Citabilité IA (67/100)

Progrès : JSON-LD `BlogPosting` complet (`headline`, `datePublished`, `dateModified`, `author` relié à un `Person` riche, `image`), `llms.txt` généré au build avec la liste des articles, H2 formulés en questions sur l'article Intune, tableaux de synthèse (Intune, Arc, ConfigMgr, synthèse de la panne), paragraphes d'ouverture qui répondent seuls à la question du title sur les trois nouveaux contenus (statut, version, date, périmètre).

Freins : contenus périmés servis comme actuels (constats 1 et 2), `alt` génériques, ancien stock sans paragraphe-réponse en tête ni H2 porteur d'entité. La règle locale « sources et dates sans lourdeur » prime : ne pas réintroduire la source dans chaque phrase, le JSON-LD et la section Sources suffisent à l'attribution.

## Données structurées pour audit-data.json (catégorie Content Quality)

```json
{
  "category": "Content Quality",
  "date": "2026-12-01",
  "scores": {"content": 68, "on_page": 61, "eeat": 64, "experience": 63, "expertise": 74, "authoritativeness": 66, "trustworthiness": 56, "ai_citation": 67},
  "previous": {"date": "2026-11-15", "content": 62, "on_page": 46},
  "metadata_template": {"site_risk": "low", "templated_ratio": 0.0, "shared_cta_phrases": {}},
  "stats": {"articles": 24, "titles_in_range": 6, "descriptions_in_range": 6, "contextual_internal_links": 19, "articles_without_inbound": 12, "articles_without_outbound": 15, "dead_internal_links": 0, "articles_with_updatedDate": 2, "seo_check_alerts": 165, "seo_check_blocking": 0},
  "findings": [
    {"severity": "high", "id": "outage-dossier-live-stale-update-uncommitted", "status": "new", "files": ["src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md"]},
    {"severity": "high", "id": "stale-content-no-updatedDate", "status": "remaining-worse", "files": ["2026-10-12-entra-memberof-groupes-dynamiques.md", "2026-10-19-copilot-televersement-agents-avances.md", "2026-07-20-purview-entrainternetaccess.md", "2026-07-08-dossier-dspm.md", "2026-05-05-dspm-unifie.md"]},
    {"severity": "high", "id": "cannibalisation-dspm", "status": "remaining", "files": ["2026-05-05-dspm-unifie.md", "2026-07-08-dossier-dspm.md"]},
    {"severity": "high", "id": "weak-internal-linking", "status": "partial", "files": ["12 orphelins, 15 sans lien sortant"]},
    {"severity": "medium", "id": "title-description-length", "status": "remaining", "files": ["18 articles"]},
    {"severity": "medium", "id": "generic-schema-alt", "status": "new", "files": ["2026-07-08-dossier-dspm.md", "dossier-2026-04-15-entra-agent-id.md", "2026-10-12-entra-memberof-groupes-dynamiques.md"]},
    {"severity": "medium", "id": "legacy-guides-outdated", "status": "remaining", "files": ["old-*.md"]},
    {"severity": "medium", "id": "format-mismatch", "status": "remaining", "files": ["2026-05-18-SSO-Linux-MacOS.md", "2026-07-20-purview-entrainternetaccess.md", "2026-05-05-dspm-unifie.md", "2026-07-08-dossier-dspm.md", "dossier-2026-04-15-entra-agent-id.md"]},
    {"severity": "medium", "id": "about-page-trust", "status": "remaining", "files": ["src/pages/about.astro"]},
    {"severity": "low", "id": "sources-heading-inconsistent", "status": "new", "files": ["2026-11-16-outlook-faille-ntlm-microsoft-365-apps.md", "2026-11-17-panne-microsoft-365-12-novembre.md"]},
    {"severity": "low", "id": "incident-ids-repeated-in-body", "status": "new", "files": ["2026-11-17-panne-microsoft-365-12-novembre.md"]},
    {"severity": "low", "id": "third-party-hero-images", "status": "remaining", "files": ["11 articles"]},
    {"severity": "low", "id": "style-charter-residue", "status": "remaining", "files": ["dossier-2026-04-15-entra-agent-id.md", "2026-07-08-dossier-dspm.md"]},
    {"severity": "low", "id": "updatedDate-equals-pubDate", "status": "new", "files": ["2026-11-19-intune-gestion-windows-server.md"]}
  ],
  "fixed_since_previous": ["author-not-marked-up", "og-image-placeholder", "dead-legacy-internal-links", "broken-legacy-images"]
}
```
