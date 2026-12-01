# Analyse SXO : tuneincloud.fr (2026-12-01)

**SXO Gap Score** (distinct du SEO Health Score) : **63 / 100** en moyenne sur les 5 pages analysées (44 / 100 le 15/11, périmètre en partie différent, voir § 2).

Périmètre : home `/`, `/blog/`, `/blog/2026-11-19-intune-gestion-windows-server/`, `/blog/2026-11-17-panne-microsoft-365-12-novembre/`, `/blog/2026-10-08-intune-baseline-windows-11-26h2/`.
Rendu : `render_page.py --mode auto`, puis `parse_html.py` sur le HTML rendu. Aucune page n'est une SPA (`is_spa: false`) : le HTML brut fait foi, Playwright n'a pas été lancé, donc pas de question de sandbox navigateur.
Version auditée : **le site en ligne** (commit `14498cb`). Les modifications non committées du dépôt (dossier panne révisé le 22/11, `alt` des schémas) ne sont pas en ligne et ne sont pas comptées.

Règle : toute recommandation qui touche au texte, aux titres ou à la structure d'un article est marquée **fond, à valider** (Daniel). Les correctifs de gabarit sont marqués **technique**.

---

## 1. Constat principal : un mot-clé evergreen confié à une brève datée

| Page | Mot-clé cible | Type SERP dominant (estimé) | Type de la page | Sévérité |
|---|---|---|---|---|
| Brève baseline 26H2 | « baseline sécurité Windows 11 Intune » | Documentation / guide evergreen (≈ 70 % : Learn « Use security baselines », « Configure baselines », référentiels de paramètres, discussions Tech Community « How to deploy », Oneconsult « hardening with Intune ») | Brève d'actualité de version (577 mots) | **HAUTE** |
| Panne Microsoft 365 | « panne Microsoft 365 12 novembre » | Actualité presse FR (≈ 85 % : Malwarebytes FR, Le Monde Informatique, JDN, Next, Selectra, IT-Connect, Mac4Ever, FrenchWeb, ayinedjimi) | Dossier d'analyse long (3 596 mots) | **MOYENNE** (format plus profond que la SERP, donc différenciant, mais page périmée, voir C1) |
| Intune Windows Server | « Intune Windows Server » | Actualité / blog post analytique (≈ 60 % : IT-Connect, Anoop C Nair, Tech Community Ignite, AdminDroid, Netwrix FR), plus Q&A et docs Microsoft | Article d'analyse avec avis | **ALIGNÉ** |
| Home `/` | marque « TuneInCloud » | Marque non résolue (requête « TuneInCloud blog Microsoft Intune » : aucun résultat du site) | Index éditorial | **HAUTE** (inchangé) |
| `/blog/` | navigationnelle | n/a | Index avec H1 | ALIGNÉ (amélioré) |

Pourquoi c'est le constat principal : `editorial/seo/mots-cles.md` attribue le mot-clé générique « baseline sécurité Windows 11 Intune » à la brève 26H2. Sur cette requête, Google sert de la documentation et des procédures qui valent pour toutes les versions. Une brève de 577 mots centrée sur le delta 25H2 vers 26H2, datée du 8 octobre, ne répond pas à cette intention et perdra sa pertinence à la 27H2. Sur la requête de version (« baseline Windows 11 26H2 Intune »), la même page est en revanche alignée (Tech Community, Anoop C Nair, MarketScale, ElevenForum, myabt).

Recommandation (**fond, à valider**) : (a) re-cibler la brève sur « baseline Windows 11 26H2 Intune » dans `mots-cles.md`, et (b) créer un guide evergreen « Baseline de sécurité Windows 11 dans Intune : déployer, mettre à niveau, comparer à CIS » qui porte le mot-clé générique et que chaque brève de version renverra. Ce guide est aussi le rayon naturel du hub Intune « à créer ». `/seo cluster` pour l'arbitrage.

---

## 2. Comparaison au 15/11

| Page | 15/11 | 01/12 | Écart | Ce qui a bougé |
|---|---|---|---|---|
| Home | 42 | 63 | +21 | JSON-LD `WebSite` + `Organization` + `Person` (avec LinkedIn), dates en français, 5 visuels sur 6 hébergés localement |
| `/blog/` | 34 | 48 | +14 | H1 « Tous les articles », title et description propres (« Les 24 articles… sur Intune, Entra, Defender, Purview… »), dates en français |
| Brève baseline 26H2 | 57 | 54 | -3 | `BlogPosting` + `BreadcrumbList`, `og:image` = hero. Mais le mot-clé assigné est evergreen (§ 1) et H5 (v2 du package) n'est toujours pas traité |
| Intune Windows Server | n/a | 78 | nouveau | |
| Panne Microsoft 365 | n/a | 71 | nouveau | |
| `/about/`, guide Autopilot | 49, 36 | non réanalysés | | hors périmètre de ce mois |

Constats du 15/11 : **résolus** C2 en partie (schema), H2 (`og:image` des articles), M1 (H1 et dates de `/blog/`). **Partiellement résolus** H4 (1 visuel tiers sur la home, 6 sur `/blog/`). **Ouverts** H1 (title home), H5 (baseline v2), M2 (home sans entrée par produit), M3 (RSS non visible, pas de « À lire aussi »), byline visible absente. C1 (guide Autopilot) et H3 (`/about/`) non revérifiés ce mois.

---

## 3. Constats classés

### Critique

**C1. Dossier panne : la version en ligne est périmée depuis le 20 novembre**
- En ligne, le dossier s'appuie sur le rapport préliminaire et affiche « Prochaine échéance : rapport définitif le 20 novembre 2026 », « Deux questions restent ouvertes d'ici là ». Au 1er décembre, la promesse de suivi est échue depuis onze jours.
- La SERP a basculé sur la cause : la seconde vague (IT-Connect « rapport post-incident bug Windows », Clubic, Petri, BleepingComputer, Mac4Ever, JustGeek, eSecurityPlanet) traite le rapport et sa cause. Le dossier est le seul contenu FR à reconstruire la mécanique (passerelle, facteurs, chronologie UTC). C'est son avantage, mais une page qui annonce une échéance passée perd la confiance du lecteur et la citabilité IA.
- Une révision existe dans le dépôt (non committée, `updatedDate: 2026-11-22`, « Quatre facteurs », impacts Defender et Purview, `alt` descriptifs des 5 schémas). Elle règle aussi les `alt="SCHEMA n"` actuellement en ligne.
- Action : publier la révision après relecture (**fond, à valider**, Daniel). Hors de mon rôle de la committer.

### Haute

**H1. Brève baseline : mot-clé evergreen sur une brève datée** (§ 1). **Fond, à valider.**

**H2. Brève baseline : « Deux changements, pas davantage » toujours non vérifié** (report de H5 du 15/11)
- Une nouvelle recherche confirme la mention d'un package v2 republié pour ajouter les réglages Administrator protection (UAC, mode d'approbation administrateur). L'article n'a pas d'`updatedDate`. Si la v2 existe, l'affirmation du premier H2 devient fausse.
- À vérifier sur Tech Community (navigateur, pas WebFetch), puis paragraphe et `updatedDate` (**fond, à valider**).

**H3. Home : marque toujours non résolue, title inchangé**
- `<title>` = « TuneInCloud » (11 caractères), `og:title` idem, meta description « Blog Expertise par Daniel Polònio — Actualités… » (tiret cadratin, pas de produit cité). Le JSON-LD `WebSite` dit pourtant très bien « Blog d'expertise Microsoft (Intune, Entra ID, Defender, Purview, Copilot) en français » : il suffit de reprendre ce texte (**fond, à valider** pour la formulation, **technique** pour le gabarit).
- `og:image` de la home et de `/blog/` = `blog-placeholder-1.jpg` (Astro). Les articles sont corrigés, pas les index. **Technique.**

**H4. Aucune signature visible ni encart auteur sur les articles**
- Le `Person` est en JSON-LD (bon pour les machines), mais le lecteur ne voit que « par Daniel Polònio » dans l'en-tête générique du site, identique sur toutes les pages. Pas de byline sous le H1, pas d'encart en fin d'article, pas de lien vers `/about/` depuis le corps. Pour le RSSI et le DSI, « qui le dit » reste à chercher. **Technique** (gabarit `BlogPost.astro`), contenu de l'encart **à valider**.

### Moyenne

**M1. Intune Windows Server : deux H2 « Mon avis » successifs**
- « Mon avis : ce que la préversion règle, et pour qui » puis « Mon avis : pourquoi je n'y vois pas de plus-value ». Le lecteur qui survole les titres voit deux avis qui semblent se contredire, et un moteur IA extrait mal une position. Le verdict (« Non, pas pour l'instant ») n'arrive qu'au 7e H2. Piste : un H2 « Pour qui la préversion a un sens » et un H2 « Mon avis : pas de plus-value face à Azure Arc », plus une phrase de verdict dans l'introduction (elle y est en partie). **Fond, à valider.**
- La SERP contient des tutoriels d'activation (IT-Connect, Anoop). L'article ne donne pas le chemin de la restriction d'inscription « Server devices » pas à pas. C'est cohérent avec le parti pris (ne pas encourager le bêta-test), à garder tel quel sauf avis contraire.

**M2. Pas de parcours de lecture après l'article**
- Aucun bloc « À lire aussi » ni lien vers la catégorie en fin d'article. Les liens internes contextuels existent (Windows Server renvoie à la baseline, la baseline renvoie à Windows Server : bon maillage croisé), mais seulement dans le corps. Flux RSS déclaré dans `<head>`, toujours aucun lien visible. **Technique** (gabarit), choix éditorial **à valider**.

**M3. Dossier panne : la question du crédit SLA n'est pas traitée**
- IT-Connect ressort sur « panne Microsoft 365 crédit SLA » (date limite de demande 31 décembre 2026, à confirmer côté Microsoft). Ni la version en ligne ni la révision locale ne mentionnent le SLA. Pour le DSI, c'est la seule action à échéance qui découle de la panne. **Fond, à valider** (une ligne dans « Ce que l'incident enseigne aux administrateurs », sourcée Microsoft).

**M4. `/blog/` : liste plate et visuels tiers**
- 24 entrées en ordre chronologique, sans regroupement par produit ni par format, `alt=""` sur toutes les vignettes. 6 visuels encore chargés depuis `sbd.org.uk`, `i0.wp.com`, `i.ytimg.com`, `ordunix.net`, etc. (tolérés sur l'existant). Aucun JSON-LD (`CollectionPage` ou `BreadcrumbList`). **Technique** pour le schema, **à valider** pour le regroupement.

**M5. Home : pas d'entrée par produit ni de dossiers de référence** (report de M2 du 15/11). 6 derniers articles seulement, H1 « Maîtrisez votre environnement Microsoft. » qui ne nomme aucun produit. **Fond, à valider.**

### Basse

- **B1.** Intune Windows Server : `updatedDate` = `pubDate` (19/11), d'où « Mis à jour le 19 novembre 2026 » affiché le jour même de la publication. Signal de fraîcheur vide. **Technique** (retirer le champ ou ne l'afficher que s'il diffère).
- **B2.** Vignettes hero avec `alt=""` sur les trois articles, bannières `alt="Banniere"`. Décoratif acceptable pour le hero, mais « Banniere » ne décrit rien. **Technique.**
- **B3.** Brève baseline : « Microsoft annonce « plusieurs changements » ; le tableau en compte deux. » contient un point-virgule, contraire à la charte. **Fond, à valider** (signalé ici parce que la phrase porte aussi l'affirmation contestée par H2).
- **B4.** Hero de la brève baseline nommé avec date (`2026-10-07-intune-baseline-windows-11-26h2.webp`), contraire à la règle de nommage `<slug>`. Sans effet SXO, à ne pas renommer sans raison.

---

## 4. Analyse SERP (résumé)

Source : WebSearch, **index US et non google.fr**, requêtes formulées en français. Pourcentages estimés sur les résultats renvoyés, pas de positions réelles.

| Requête | Résultats observés | Type dominant | Signaux |
|---|---|---|---|
| Intune Windows Server gestion | IT-Connect (préversion), Tech Community (Ignite, support tip serveurs, Defender sur serveurs), AdminDroid, Netwrix FR, Anoop C Nair, Learn Q&A, Nerdio | Actualité / analyse (≈ 60 %) | Préversion Insider, restrictions d'inscription, Azure Arc comme alternative. Sources anciennes (Q&A 2024 « pas de plan ») en conflit avec Ignite 2026 : l'article tranche bien ce point. TuneInCloud non visible. |
| panne Microsoft 365 12 novembre | Malwarebytes FR, Le Monde Informatique, Next, Selectra (×3), JDN, IT-Connect (crédit SLA, panne mondiale), Mac4Ever, FrenchWeb, ayinedjimi, Blog Nouvelles Technologies | Actualité presse FR (≈ 85 %) | Angles : durée, cause (bug de juillet), 74 pays, crédit SLA. TuneInCloud non visible. |
| panne Microsoft 365 rapport post-incident cause | IT-Connect, Clubic, eSecurityPlanet FR, BleepingComputer, Petri, Mac4Ever, JustGeek, ITPro, Network World, PDF du rapport sur next.ink | Actualité d'analyse | La SERP reste sur le préliminaire, peu de contenus sur le définitif : place à prendre si la révision est publiée vite. |
| baseline sécurité Windows 11 Intune | Learn (overview, settings MDM, Windows 365), Tech Community (forum « How to deploy », baseline 25H2), Learn Training, Oneconsult, Zero Trust Assessment | Documentation / guide (≈ 70 %) | Intention procédurale et evergreen, comparaison CIS. Aucun résultat francophone indépendant. |
| Intune security baseline Windows 11 26H2 | Tech Community (×3), Anoop C Nair, MarketScale, myabt, ElevenForum, Learn | Actualité de version (≈ 60 %) | v2 du package (Administrator protection), « profils non mis à jour seuls ». |
| TuneInCloud blog Microsoft Intune | Tech Community, Learn, blogs.microsoft.com, TechTarget | n/a | Marque toujours non reconnue. |

PAA, extraits optimisés, AI Overview, publicités : non observables avec l'outil disponible.

---

## 5. User stories (dérivées des signaux SERP)

1. **Admin poste de travail, considération.** Je veux savoir si je peux gérer mes serveurs d'agence avec Intune dès maintenant, parce que je veux une seule console. Je suis bloqué par des sources contradictoires (Q&A 2024 « aucun plan », Ignite 2026 « préversion »).
   *Signal :* coexistence dans la SERP de la réponse Learn Q&A et des billets Ignite. *Couverture :* très bonne (prérequis, exclusions, tableau Intune / Arc / ConfigMgr, verdict).
2. **RSSI, décision.** Je veux connaître le risque d'inscrire un serveur dans Intune, parce qu'un administrateur Intune obtient un pouvoir d'effacement et d'exécution en SYSTEM. Je suis bloqué par des billets qui présentent la fonction sans ses limites.
   *Signal :* billets « extends device management to Windows Servers » (Anoop, Tech Community) sans section risques. *Couverture :* bonne (Multi Admin Approval, RBAC, NIS2), mais l'avis est éclaté sur deux H2 (M1).
3. **DSI, décision.** Je veux savoir ce que la panne du 12 novembre me coûte et ce que je peux réclamer, parce que je dois rendre compte à ma direction. Je suis bloqué par une presse qui raconte l'incident sans dire quoi faire.
   *Signal :* IT-Connect « crédit SLA » dans la SERP, presse FR dominante. *Couverture :* partielle (leçons d'exploitation solides, rien sur le SLA, M3).
4. **Admin M365, awareness puis considération.** Je veux la cause définitive de la panne et savoir si j'ai quelque chose à corriger chez moi, parce que la cause est un défaut Windows. Je suis bloqué par des articles restés sur le rapport préliminaire.
   *Signal :* SERP « rapport post-incident » centrée sur le préliminaire (Clubic, Petri, Bleeping). *Couverture :* manquante en ligne, prête dans la révision locale (C1).
5. **Admin Intune, considération.** Je veux déployer et maintenir la baseline Windows 11 d'une version à l'autre, parce que chaque version fige mes profils. Je suis bloqué par une documentation en anglais et des billets qui ne valent que pour une version.
   *Signal :* SERP générique dominée par Learn et le forum « How to deploy Win11 security baseline ». *Couverture :* insuffisante (brève de version seulement, H1).

---

## 6. SXO Gap Score par page

| Dimension | Home | /blog/ | Intune Windows Server | Panne M365 | Brève baseline |
|---|---|---|---|---|---|
| Type de page (0-15) | 11 | 12 | 14 | 12 | 6 |
| Profondeur (0-15) | 5 | 6 | 13 | 14 | 6 |
| Signaux UX (0-15) | 10 | 9 | 11 | 10 | 10 |
| Schema (0-15) | 12 | 2 | 13 | 13 | 13 |
| Médias (0-15) | 9 | 6 | 7 | 8 | 6 |
| Autorité (0-15) | 8 | 5 | 11 | 11 | 9 |
| Fraîcheur (0-10) | 8 | 8 | 9 | 3 | 4 |
| **Total /100** | **63** | **48** | **78** | **71** | **54** |

Justifications :
- **Intune Windows Server (78)** : type aligné, 1 719 mots, tableau comparatif, question de licence en H2 interrogatif (bon pour les IA), 12 sources Microsoft. Pénalisé par les deux H2 « Mon avis », l'absence de byline visible, de schéma illustratif et de bloc de suite.
- **Panne (71)** : la meilleure profondeur du site (3 596 mots, 8 H3, chronologie UTC/Paris, 5 schémas, 20 liens externes). Fraîcheur à 3 parce que la version en ligne annonce une échéance passée et repose sur un rapport remplacé. `alt="SCHEMA n"` en ligne. Remonterait vers 82 avec la révision locale publiée et une ligne SLA.
- **Brève baseline (54)** : bonne brève de version, schema complet, mais 6/15 en type pour le mot-clé générique qui lui est assigné, et fraîcheur réduite par la v2 non traitée.
- **Home (63)** : schema d'entité complet (`WebSite`, `Organization`, `Person`). Title de 11 caractères, `og:image` placeholder, H1 sans produit, pas d'entrée par produit.
- **`/blog/` (48)** : H1 et description corrects. Aucun schema, liste plate, visuels tiers, `og:image` placeholder.

---

## 7. Personas (triés du plus faible au plus fort)

Pertinence / Clarté / Confiance / Action (25 chacun), sur l'ensemble des 5 pages. « Action » pour un publisher : lire un deuxième article, suivre l'auteur, revenir.

| Persona | Signal SERP d'origine | Pert. | Clarté | Conf. | Action | Total | 15/11 |
|---|---|---|---|---|---|---|---|
| **DSI** | presse FR sur la panne, crédit SLA, question « faut-il y aller » | 16 | 15 | 14 | 7 | **52** | 46 |
| **RSSI** | risques RBAC, Defender sur serveurs, baseline Administrator protection | 17 | 15 | 15 | 8 | **55** | 51 |
| **Admin M365 / Intune** | forum « How to deploy », tutoriels d'activation, cause de la panne | 19 | 15 | 13 | 10 | **57** | 63 |
| **Architecte / consultant** | comparatif Intune / Arc / ConfigMgr, passerelle réseau | 19 | 16 | 15 | 9 | **59** | 58 |

La baisse de l'admin (63 vers 57) vient de la confiance : deux des trois articles analysés contiennent une information dépassée en ligne (rapport préliminaire, baseline v1).

Améliorations (toutes **fond, à valider** sauf mention) :
- **DSI (52)** : ajouter au dossier panne une ligne « crédit de service SLA, date limite » sourcée Microsoft (M3). Un encadré « À décider » en tête des articles à impact (licence, échéance, risque), le modèle existe déjà dans l'article Claude Sonnet / Copilot. Mettre les dossiers en avant sur la home (M5).
- **RSSI (55)** : byline et encart auteur visibles (H4, technique pour le gabarit). Fusionner les deux « Mon avis » de l'article Windows Server pour rendre la position extractible (M1). Traiter Administrator protection dans la brève baseline (H2).
- **Admin (57)** : publier la révision du dossier panne (C1). Vérifier et corriger la brève baseline (H2). Créer le guide evergreen baseline (H1). Bloc « À lire aussi » par produit (M2, technique).
- **Architecte (59)** : un schéma « Intune / Azure Arc / ConfigMgr : qui gère quel serveur » dans l'article Windows Server, au style de la charte. Lier le dossier panne à un futur contenu « résilience Microsoft 365 » si le sujet est retenu.

---

## 8. Limites

- **Pas de SERP google.fr.** WebSearch est localisé US. Requêtes en français, mais classement, PAA, extraits optimisés, AI Overview et publicités de google.fr non observés. Pourcentages de consensus estimés. Pas de DataForSEO (choix de Daniel), aucun service payant utilisé.
- Pas de Search Console : positions et clics réels inconnus (`n/d` dans `mots-cles.md`). L'absence de TuneInCloud dans les résultats WebSearch ne prouve pas l'absence de classement sur google.fr.
- Le contenu du rapport post-incident définitif n'a pas été vérifié ici (je me fonde sur la révision locale et sur la presse). La v2 du package baseline vient d'une synthèse de recherche, à confirmer sur Tech Community dans le navigateur.
- Comportement réel des lecteurs (scroll, rebond) non mesurable. `/about/` et les guides `old-*` non réanalysés ce mois.
- Les scores du 15/11 et du 01/12 portent sur des paniers de pages différents : la moyenne (44 vers 63) mesure aussi un effet de périmètre. La comparaison page à page (home, `/blog/`, baseline) est la plus fiable.
- Wireframes IST/SOLL non produits (non demandés).

## 9. Renvois

- Guide evergreen baseline, arbitrage des mots-clés : `/seo cluster`.
- Byline, encart auteur, E-E-A-T : `/seo content`.
- `CollectionPage` / `BreadcrumbList` sur `/blog/` : `/seo schema`.
- Rapport PDF : `/seo google report`.

---

## 10. Données structurées (audit-data.json, catégorie Search Experience)

```json
{
  "category": "Search Experience",
  "date": "2026-12-01",
  "sxo_gap_score": 63,
  "previous": {"date": "2026-11-15", "sxo_gap_score": 44},
  "serp_source": "WebSearch (index US, pas google.fr), estimations",
  "pages": [
    {"url": "https://tuneincloud.fr/", "keyword": "TuneInCloud", "page_type": "editorial-index", "serp_type": "brand-unresolved", "mismatch": "HIGH", "score": 63, "previous": 42},
    {"url": "https://tuneincloud.fr/blog/", "keyword": "navigationnelle", "page_type": "listing", "serp_type": "n/a", "mismatch": "ALIGNED", "score": 48, "previous": 34},
    {"url": "https://tuneincloud.fr/blog/2026-11-19-intune-gestion-windows-server/", "keyword": "Intune Windows Server", "page_type": "blog-post/analysis", "serp_type": "news/analysis (~60%)", "mismatch": "ALIGNED", "score": 78},
    {"url": "https://tuneincloud.fr/blog/2026-11-17-panne-microsoft-365-12-novembre/", "keyword": "panne Microsoft 365 12 novembre", "page_type": "long-form dossier", "serp_type": "news FR (~85%)", "mismatch": "MEDIUM", "score": 71},
    {"url": "https://tuneincloud.fr/blog/2026-10-08-intune-baseline-windows-11-26h2/", "keyword": "baseline sécurité Windows 11 Intune", "page_type": "news brief (version)", "serp_type": "documentation/guide evergreen (~70%)", "mismatch": "HIGH", "score": 54, "previous": 57}
  ],
  "findings": [
    {"id": "C1", "severity": "critical", "title": "Dossier panne en ligne périmé : rapport préliminaire, échéance du 20/11 affichée au 01/12 ; révision locale non publiée", "url": "/blog/2026-11-17-panne-microsoft-365-12-novembre/", "validation": "fond, à valider"},
    {"id": "H1", "severity": "high", "title": "Mot-clé evergreen « baseline sécurité Windows 11 Intune » assigné à une brève de version ; guide evergreen à créer", "url": "/blog/2026-10-08-intune-baseline-windows-11-26h2/", "validation": "fond, à valider"},
    {"id": "H2", "severity": "high", "title": "Brève baseline : « deux changements » non revérifié (v2 du package, Administrator protection), pas d'updatedDate", "url": "/blog/2026-10-08-intune-baseline-windows-11-26h2/", "validation": "fond, à valider"},
    {"id": "H3", "severity": "high", "title": "Home : title « TuneInCloud », meta générique, og:image placeholder sur home et /blog/, marque non résolue", "url": "/, /blog/", "validation": "technique + fond, à valider"},
    {"id": "H4", "severity": "high", "title": "Pas de byline ni d'encart auteur visibles (Person seulement en JSON-LD)", "url": "articles", "validation": "technique + fond, à valider"},
    {"id": "M1", "severity": "medium", "title": "Intune Windows Server : deux H2 « Mon avis » successifs, verdict au 7e H2", "url": "/blog/2026-11-19-intune-gestion-windows-server/", "validation": "fond, à valider"},
    {"id": "M2", "severity": "medium", "title": "Pas de bloc À lire aussi, RSS non visible", "url": "site", "validation": "technique + fond, à valider"},
    {"id": "M3", "severity": "medium", "title": "Dossier panne : crédit SLA absent", "url": "/blog/2026-11-17-panne-microsoft-365-12-novembre/", "validation": "fond, à valider"},
    {"id": "M4", "severity": "medium", "title": "/blog/ : liste plate, visuels tiers, pas de schema", "url": "/blog/", "validation": "technique + fond, à valider"},
    {"id": "M5", "severity": "medium", "title": "Home : H1 sans produit, pas d'entrée par produit ni de dossiers", "url": "/", "validation": "fond, à valider"},
    {"id": "B1", "severity": "low", "title": "updatedDate = pubDate affiché « Mis à jour le 19 novembre »", "url": "/blog/2026-11-19-intune-gestion-windows-server/", "validation": "technique"},
    {"id": "B2", "severity": "low", "title": "alt hero vides, bannières alt « Banniere »", "url": "articles", "validation": "technique"},
    {"id": "B3", "severity": "low", "title": "Point-virgule dans la brève baseline", "url": "/blog/2026-10-08-intune-baseline-windows-11-26h2/", "validation": "fond, à valider"},
    {"id": "B4", "severity": "low", "title": "Hero baseline nommé avec date", "url": "/blog/2026-10-08-intune-baseline-windows-11-26h2/", "validation": "aucune action"}
  ],
  "personas": {"DSI": 52, "RSSI": 55, "Admin M365": 57, "Architecte": 59},
  "personas_previous": {"DPO": 34, "DSI": 46, "RSSI": 51, "Architecte": 58, "Admin Intune": 63}
}
```

Sources SERP consultées : [IT-Connect, Intune et Windows Server en préversion](https://www.it-connect.fr/intune-gerer-serveurs-windows-server-preversion/), [Tech Community, Intune à Ignite](https://techcommunity.microsoft.com/blog/microsoftintuneblog/whats-new-in-microsoft-intune-at-ignite/4570003), [Anoop C Nair, Intune et Windows Server](https://www.anoopcnair.com/?p=386726), [Learn Q&A, Intune sur serveurs](https://learn.microsoft.com/en-us/answers/questions/1555354/intune-what-can-intune-manage-on-servers), [Netwrix FR](https://netwrix.com/fr/resources/blog/intune-vs-group-policy-gaps/), [Malwarebytes FR](https://www.malwarebytes.com/fr/blog/news/2026/11/worldwide-microsoft-365-outage-disrupts-outlook-sharepoint-teams-and-more), [Le Monde Informatique](https://www.lemondeinformatique.fr/applications-developpement/panne-mondiale-de-microsoft-365-outlook-perturbe-p), [IT-Connect, crédit SLA](https://www.it-connect.fr/panne-microsoft-365-credit-sla/), [IT-Connect, rapport post-incident](https://www.it-connect.fr/panne-microsoft-365-rapport-post-incident-bug-windows/), [Clubic](https://www.clubic.com/actualite-639652-panne-microsoft-365-un-bug-interne-vieux-de-plusieurs-mois-a-l-origine-du-chaos.html), [Selectra](https://selectra.info/telecom/actualites/marche/panne-microsoft-365-2026-cause-bug-juillet), [BleepingComputer](https://bleepingcomputer.com/news/microsoft/microsoft-says-months-old-bug-caused-global-microsoft-365-outage), [Petri](https://petri.com/?p=781476), [Learn, security baselines](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview), [Tech Community, forum « How to deploy »](https://techcommunity.microsoft.com/discussions/microsoft-intune/how-to-deploy-win11-security-baseline-with-intune/4466984), [Oneconsult](https://www.oneconsult.com/en/blog/cybersecurity/windows-11-hardening-with-intune-methods-and-recommendations-for-a-secure-environment/), [Tech Community, baseline 26H2](https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-26h2-security-baseline/4560382), [MarketScale](https://www.marketscale.com/industries/software-and-technology/intunes-windows-11-26h2-security-baseline-wont-update-existing-profiles-on-its-own), [Anoop C Nair, baseline 26H2](https://www.anoopcnair.com/?p=381862).
