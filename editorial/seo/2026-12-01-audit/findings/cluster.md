# Clustering sémantique et maillage interne : tuneincloud.fr

Révision mensuelle du 2026-12-01. Périmètre : 24 articles publiés dans `src/content/blog/` (lecture seule), 2 brouillons dans `src/content/draft/` (cités comme brouillons, hors site). Référence : audit du 2026-11-15 (`editorial/seo/2026-11-15-audit/findings/cluster.md`, matrice de 37 liens) et carte `editorial/seo/mots-cles.md` (non modifiée par cette révision).

## 0. Méthode et limites

- 16 requêtes WebSearch (mode standard) sur les trous de cluster et les paires à risque.
- **L'index interrogé n'est pas google.fr.** L'outil renvoie un index localisé US, 12 à 18 URL par requête, sans rang organique garanti. Les scores de recouvrement sont donc **estimés** (URL et domaines communs observés), pas des comptages top 10. DataForSEO n'est pas branché, Search Console non plus : aucun volume, aucune position.
- Le maillage a été mesuré par grep des liens `](/blog/...)` dans `src/content/blog/*.md`. Plus aucun lien interne absolu vers `tuneincloud.fr/2023/...` n'est présent : les 5 liens cassés du 15/11 sont réglés (4 remplacés, celui d'`old-enrollabm` vers Apple Configurator supprimé).

## 1. État du maillage au 2026-12-01

Codes repris du 15/11, plus trois articles publiés depuis :

| Code | id (URL `/blog/<id>/`) | Format | Pilier |
|---|---|---|---|
| N | `2026-11-16-outlook-faille-ntlm-microsoft-365-apps` | brève | M365 transverse / Defender |
| PN | `2026-11-17-panne-microsoft-365-12-novembre` | dossier autre | M365 transverse |
| W | `2026-11-19-intune-gestion-windows-server` | article | Intune |
| (brouillon) | `2026-11-23-microsoft-perception-agents-securite` | article | Defender / IA |
| (brouillon) | `dossier-2026-04-26-purview-new-dspm` | dossier purview | doublon de P2 (voir K7) |

Liens internes valides : **21 occurrences, 20 paires distinctes** (6 au 15/11).

| Source | Cibles |
|---|---|
| I4 baseline 26H2 | I1, O1, W |
| E3 memberOf | E1, I4 |
| C2 téléversement agents | E4, C1 |
| N faille Outlook | I4, D1 |
| PN panne 12 novembre | N, D1, E1 |
| W Intune Windows Server | O2, I4, I2 |
| O1 inscription Windows | O2 (x2), O3 |
| O2 modes de jonction | W |
| O3 Autopilot | O1 |

Liens entrants actuels : I4 (3), O1 (2), O2 (2), W (2), E1 (2), D1 (2), I1, I2, O3, E4, C1, N (1 chacun).

**Orphelins (0 lien entrant) : 12**, conformes à la liste fournie : E2 `2026-04-22-windows-entra-passkeys`, P1 `2026-05-05-dspm-unifie`, I3 `2026-05-18-sso-linux-macos`, P2 `2026-07-08-dossier-dspm`, P3 `2026-07-20-purview-entrainternetaccess`, E3 `2026-10-12-entra-memberof-groupes-dynamiques`, C2 `2026-10-19-copilot-televersement-agents-avances`, PN `2026-11-17-panne-microsoft-365-12-novembre`, O4 `old-ios-entreprise`, O5 `old-enrollabm`, O6 `old-android-entreprise`, O7 `old-enrollkme`.

Le pilier Purview reste entièrement orphelin (P1, P2, P3) : aucun article ne pointe vers le hub DSPM, deuxième contenu le plus long du site.

## 2. Suivi de la matrice du 15/11 (37 liens)

| Statut | Liens |
|---|---|
| **En place (3)** | #1 O1→O2, #2 O1→O3, #3 O3→O1 |
| **Partiel (1)** | #4 O5→O4 : le lien cassé vers Configurator a été retiré, le lien de remplacement vers O4 n'a pas été posé |
| **Restent (33)** | #5 à #37, aucun posé |
| Hors matrice, posés depuis | I4→W, O2→W, W→O2, W→I4, W→I2, N→I4, N→D1, PN→N, PN→D1, PN→E1 (tous issus des publications du 16 au 19/11) |
| Préparé, non appliqué | I1→W (lien 2 de `editorial/seo/articles/intune-gestion-windows-server/liens-entrants.md`) |
| Préparés pour la publication de Perception | D1→Perception, E4→Perception, P2→Perception (`editorial/seo/articles/microsoft-perception-agents-securite/liens-entrants.md`) |

Les publications de novembre ont été bien maillées vers l'existant, mais la dette du 15/11 (orphelins anciens) n'a pas bougé. Seuls les correctifs P0 de liens cassés ont été faits.

Liens du 15/11 abandonnés faute de phrase d'ancrage naturelle (à reprendre lors d'une mise à jour de fond) : #16 I1→I2, #17 I2→I1, #18 I1→I4, #22 E2→O2, #26 E4→C1, #29 C1→D1, #31 P2→E4, #37 P2→C1.

## 3. Matrice de recouvrement SERP (estimée, index US)

| # | Requête A | Requête B | Score | Base observée | Décision |
|---|---|---|---|---|---|
| 1 | Purview DSPM unifié (P1) | Purview DSPM (P2) | **5** | Learn `data-security-posture-management-learn-about`, Tech Community `4470984` (cités par P1 et P2), `dspm-task-mapping` | cannibalisation K1 confirmée |
| 2 | étiquettes de sensibilité Copilot | DLP Copilot Purview | **5 à 6** | Learn training `sensitivity-labels-copilot`, `depmod-sc-agents-step2/3`, `dlp-microsoft365-copilot-location-learn-about`, `microsoft-365-copilot-e5-guide` | **même page** : un seul guide DLP Copilot, étiquettes incluses |
| 3 | Autopilot device preparation | Autopilot (O3) | 4 | Learn `device-preparation/compare`, petri, cloudinfra (stable depuis le 15/11) | même cluster, page distincte |
| 4 | déployer passkeys Entra ID | passkeys Entra Windows (E2) | 3 | Learn `how-to-enable-passkey-fido2`, `passkey-profiles` | interlien |
| 5 | Microsoft Agent 365 | Entra Agent ID (E4) | 2 | Learn `microsoft-agent-365` (overview, `capabilities-entra`), pages produit microsoft.com | séparés, interlien obligatoire |
| 6 | santé des services Microsoft 365 | panne Microsoft 365 (PN) | 2 | it-connect (panne mondiale), Learn `service-health` (cité par PN) | séparés, interlien |
| 7 | groupe dynamique Entra ID | memberOf (E3) | 2 | Learn `groups-dynamic-membership` (source d'E3), ninjaone.com/fr | séparés |
| 8 | Sentinel portail Defender | Microsoft Perception (brouillon) | 1 | billet Microsoft Security (ISOC) | séparés, même pilier Defender |
| 9 | désactiver NTLM | faille Outlook NTLM (N) | 1 | it-connect (domaine commun, URL différentes) | séparés, interlien |
| 10 | Endpoint Privilege Management | Intune Suite E3/E5 (I1) | 1 | Learn `intune/epm` | séparés |
| 11 | Security Copilot E5 | Microsoft Perception | 0 | (mesure du 23/11 reprise) | séparés |

Constat transversal inchangé : les SERP sont dominées par Learn et des blogs anglophones. Le français se limite à l'actualité (it-connect, lemondeinformatique, blogdumoderateur, next.ink, ayinedjimi-consultants) ou à un seul guide (ninjaone.com/fr pour les groupes dynamiques). Les guides evergreen restent une fenêtre ouverte.

## 4. Trous de cluster

Rapprochement avec les lignes « à créer » de `mots-cles.md`. « Nouveau » = absent de la carte.

| P | Mot-clé principal | Pilier / cluster | Format proposé | Statut carte | Justification |
|---|---|---|---|---|---|
| 1 | enrôlement Intune | Intune (hub) | dossier `intune`, 3000-3500 mots | à créer (existant) | 4 des 12 orphelins sont des old-* Apple/Android. Le hub les relie tous d'un coup. Toujours aucun hub Intune |
| 2 | **Microsoft Agent 365** | IA/Copilot, futur hub du pilier | dossier `ia`, 2500-3500 mots | **nouveau** | GA du 1er mai 2026, cité dans E4, P1, P2, C2 sans page dédiée. SERP FR = actualités (LMI, BDM) seulement. Score 2 avec Entra Agent ID : page distincte. Donne au pilier IA un vrai hub (E4 redevient le pont Entra) |
| 3 | DLP Copilot Purview (étiquettes de sensibilité incluses) | Purview / DLP et IA | guide `purview`, 1500-1800 mots | à créer (existant, élargi) | Score 5-6 avec « étiquettes de sensibilité Copilot » : une seule page. Statut de l'emplacement DLP Copilot (preview sur Learn) à vérifier avant rédaction |
| 4 | Security Copilot Microsoft 365 E5 | Defender / agents de sécurité | guide `defender`, 1400-1800 mots | à créer (existant) | Learn `security-copilot-inclusion` vise désormais E5 **et E7** (400 SCU par tranche de 1 000 licences, plafond 10 000). Renommer la ligne « Security Copilot E5 et E7 » |
| 5 | **Sentinel portail Defender** (migration) | Defender | guide `defender`, 1400-1800 mots | **nouveau** | Fin de Sentinel dans le portail Azure repoussée au 31 mars 2027 (Tech Community, à confirmer sur Learn). Aucun guide FR. Déjà pressenti par le cluster Perception du 23/11 |
| 6 | Autopilot device preparation | Intune / Windows | guide `intune`, 1500 mots | à créer (existant) | SERP 100 % anglophone, O3 date de 2023 |
| 7 | déployer passkeys Entra ID | Entra / authentification | guide `entra`, 1600 mots | à créer (existant) | Learn + tech-insider, corbado. Aucun FR. Donne à E2 un pair de cluster |
| 8 | groupe dynamique Entra ID | Entra / gouvernance | guide `entra`, 1400 mots | à créer (existant) | ninjaone.com/fr seul. E3 (memberOf) est périmé depuis le 3 novembre, le guide prend le relais evergreen |
| 9 | Endpoint Privilege Management Intune | Intune / sécurité et licences | guide `intune`, 1400 mots | à créer (existant) | Learn seul. Lien naturel avec I1 (EPM inclus en E5) |
| 10 | **désactiver NTLM** | Defender / sécurité Windows (transverse) | guide `autre`, 1200-1500 mots | **nouveau** | Feuille de route Microsoft en trois phases (janvier 2026), désactivation par défaut annoncée pour la prochaine version majeure de Windows Server (W cite Windows Server 2028 en préversion). FR = actualités it-connect seulement. Prolonge N (avis d'expert « Restrict NTLM ») |
| 11 | santé des services Microsoft 365 | M365 transverse / résilience | guide `autre`, 1200 mots | **nouveau** (option) | PN contient déjà la section « Suivre la santé du service hors du service ». À ne créer que si PN prend des positions sur la requête d'actualité et pas sur la requête pratique (à mesurer avec Search Console) |
| opt. | accès conditionnel stratégies de base | Entra / authentification | guide `entra` | option (15/11) | SERP FR concurrentiel, après les guides ci-dessus |

Architecture qui en découle :
- **Pilier Defender** : avec Perception (brouillon), D1 et N, il atteint 3 pages à la publication de Perception. Proposer à Daniel de le séparer du pilier IA dans `mots-cles.md`, avec Perception comme tête de cluster et les guides 4, 5 et 10 comme rayons.
- **Pilier IA/Copilot** : hub Agent 365 (trou 2), rayons C1, C2, E4 (pont Entra).
- **Pilier Entra** : hub toujours à créer (priorité 2, après les guides 7 et 8).
- **Pilier Purview** : 3 pages pour un hub, le guide 3 complète le cluster DLP et IA.

## 5. Cannibalisations

| # | Pages | Requête disputée | Gravité | État au 01/12 | Action |
|---|---|---|---|---|---|
| K1 | P1 `2026-05-05-dspm-unifie` vs P2 `2026-07-08-dossier-dspm` | Purview DSPM unifié | **Haute** (score 5) | **Ouverte.** P1 annonce toujours « Un dossier complet arrive bientôt » (description) et « À venir sur TuneInCloud » (l.44), sans lien | P1 → P2 (lien 2), recentrer titre et description de P1 sur la GA de mai 2026 (validation Daniel) |
| K2 | O4 `old-ios-entreprise` vs O5 `old-enrollabm` | inscription ADE Intune | Moyenne (score 5) | **Ouverte.** O4 l.30 « Voir article sur l'inscription automatique ADE » sans lien, section « A. Profils d'enrôlement ADE » intacte | lien 1, puis réduire la section ADE d'O4 à un résumé (validation Daniel) |
| K7 | brouillon `dossier-2026-04-26-purview-new-dspm` vs P2 publié | Purview DSPM | **Haute si publié** | **Nouvelle.** Même titre exact que P2. Version d'avril jamais retirée de `draft/` | sortir le fichier de `draft/` (archive `editorial/`) ou le supprimer, décision de Daniel. Ne jamais le publier |
| K8 | E4 vs futur dossier Agent 365 | Microsoft Agent 365 | Faible à moyenne (score 2) | Anticipée. E4 consacre deux H3 à Agent 365 (GA du 1er mai, « Ne pas confondre Agent 365… ») | E4 garde « Entra Agent ID ». À la création du dossier, réduire ces H3 à un résumé avec lien |
| K9 | N vs futur guide NTLM | NTLM | Faible (score 1) | Anticipée | N garde la CVE et le correctif Office, le guide prend la feuille de route et l'audit |
| K10 | PN vs futur guide santé des services | panne / service health | Faible (score 2) | Anticipée | voir trou 11 |
| K11 | D1 vs Perception (brouillon) | agent de triage Defender | Faible | Traitée le 23/11 (cluster Perception) | Perception évite « Phishing Triage Agent » en titre et H2 : vérifié dans le brouillon |
| K3 à K6 | (15/11) | | | inchangées, toutes anticipées | |

Écart de la carte à signaler (non corrigé ici) : `mots-cles.md` marque « Microsoft Perception » en `planifié` alors que le brouillon existe (statut `brouillon`).

Signaux de fraîcheur qui affaiblissent des rayons (hors maillage, décision de Daniel) : E3 titre « avant le 3 novembre » (échéance passée), C2 « Choix au 25/10 » (passé), P2 section « Compte à rebours vers septembre 2026 » (passé), P3 GA « entre fin septembre et fin octobre 2026 » (à vérifier).

## 6. Liens à poser

Règle : un ajout d'ancre sur une phrase existante, sans nouveau paragraphe. Les numéros de ligne sont ceux du 2026-12-01. P0 = orphelin ou cannibalisation, P1 = même cluster, P2 = croisé. « M#n » renvoie à la matrice du 15/11.

### 6.1 Liens prioritaires (orphelins d'abord)

| # | Source (fichier) | Phrase d'ancrage existante (ancre en gras) | Cible | P | Réf. |
|---|---|---|---|---|---|
| 1 | `old-ios-entreprise.md` l.30 | « _Voir article sur l'**inscription automatique ADE** pour plus d'informations._ » | `/blog/old-enrollabm/` | P0 | M#6, K2 |
| 2 | `2026-05-05-dspm-unifie.md` l.44 | « un **dossier complet sur le nouveau DSPM unifié**, avec déploiement pas à pas » | `/blog/2026-07-08-dossier-dspm/` | P0 | M#5, K1 |
| 3 | `2026-07-08-dossier-dspm.md` l.52 | « Le nouveau DSPM est en **disponibilité générale mondiale depuis fin mai 2026** » | `/blog/2026-05-05-dspm-unifie/` | P0 | M#35 |
| 4 | `2026-07-20-purview-entrainternetaccess.md` l.49 | « Pour les organisations déjà engagées sur le **nouveau DSPM unifié** » | `/blog/2026-07-08-dossier-dspm/` | P0 | M#34 |
| 5 | `2026-07-08-dossier-dspm.md` l.265 | « Elle nécessite **une intégration SASE ou SSE** configurée dans les paramètres DLP. » | `/blog/2026-07-20-purview-entrainternetaccess/` | P0 | M#33 |
| 6 | `dossier-2026-04-15-entra-agent-id.md` l.185 | « Via l'intégration avec Global Secure Access (**Microsoft Entra Internet Access**), des contrôles réseau » | `/blog/2026-07-20-purview-entrainternetaccess/` | P0 | M#32 |
| 7 | `2026-04-29-article-claude-copilot-m365.md` l.42 | « exclusion des données les plus sensibles via **classification Purview** » | `/blog/2026-07-08-dossier-dspm/` | P0 | M#36 |
| 8 | `dossier-2026-04-15-entra-agent-id.md` l.43 | « Un agent peut être **créé dynamiquement par un utilisateur en quelques clics** (Copilot Studio) » | `/blog/2026-10-19-copilot-televersement-agents-avances/` | P0 | M#23 |
| 9 | `2026-04-29-article-claude-copilot-m365.md` l.40 | « Microsoft propose en outre **un ciblage par utilisateurs ou groupes Entra ID** » | `/blog/2026-10-19-copilot-televersement-agents-avances/` | P0 | M#28 |
| 10 | `2026-05-18-SSO-Linux-MacOS.md` l.43 | « L'expérience utilisateur s'aligne donc enfin sur **ce qui est disponible côté Windows** et macOS » | `/blog/2026-04-22-windows-entra-passkeys/` | P0 | M#21 |
| 11 | `old-modejonctionwindows.md` l.76 | « Les appareils en mode "Azure AD Registered" sont généralement des **appareils personnels** » | `/blog/2026-04-22-windows-entra-passkeys/` | P0 | nouveau |
| 12 | `old-modejonctionwindows.md` l.18 | « Concernant les autres systèmes d'exploitation (Android, iOS, **macOS, Linux**, ...) » | `/blog/2026-05-18-sso-linux-macos/` | P0 | nouveau |
| 13 | `2026-05-18-SSO-Linux-MacOS.md` l.17 | « pour les appareils macOS enrôlés via **Automated Device Enrollment (ADE)** » | `/blog/old-enrollabm/` | P0 | M#12 |
| 14 | `old-enrollabm.md` l.12 | « Il s'agit de l'unique point d'entrée (avec **Apple Configurator**) » | `/blog/old-ios-entreprise/` | P0 | M#4 |
| 15 | `old-android-entreprise.md` l.250 | « Ce jeton sera nécessaire pour **configurer le profil KME côté Samsung Knox** » | `/blog/old-enrollkme/` | P0 | M#10 |
| 16 | `old-enrollkme.md` l.67 | « d'un **profil d'enrôlement Android Entreprise** déjà créé dans Microsoft Intune (COPE, COBO ou COSU) » | `/blog/old-android-entreprise/` | P0 | M#11 |
| 17 | `2026-04-14-entra-backupandrecovery.md` l.28 | « ne pas en faire un composant critique de **votre plan de continuité** avant la GA » | `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | P0 | nouveau |
| 18 | `2026-04-29-article-phishing-triage-agent.md` l.54 | « des SCU disponibles, et **un tenant Defender en ordre de marche** » | `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | P0 | nouveau |
| 19 | `2026-04-14-entra-backupandrecovery.md` l.19 | « Les objets concernés incluent […] les utilisateurs, **les groupes**, les applications » | `/blog/2026-10-12-entra-memberof-groupes-dynamiques/` | P0 | M#19 |
| 20 | `2026-11-19-intune-gestion-windows-server.md` l.69 | « aux utilisateurs ou à **des groupes dynamiques** atteignent les serveurs dès leur inscription » | `/blog/2026-10-12-entra-memberof-groupes-dynamiques/` | P0 | nouveau |

### 6.2 Liens de cluster (P1) et croisés (P2)

| # | Source (fichier) | Phrase d'ancrage existante (ancre en gras) | Cible | P | Réf. |
|---|---|---|---|---|---|
| 21 | `old-ios-entreprise.md` l.18 | « Contrairement à Android qui propose un **mode COPE** » | `/blog/old-android-entreprise/` | P1 | M#14 |
| 22 | `old-enrollabm.md` l.46 | « À la différence des **méthodes d'enrôlement automatiques Android** » | `/blog/old-enrollkme/` | P1 | nouveau |
| 23 | `old-android-entreprise.md` l.360 | « créer un **groupe dynamique AAD** récupérant le nom du profil créé » | `/blog/2026-10-12-entra-memberof-groupes-dynamiques/` (puis futur guide 8) | P1 | nouveau |
| 24 | `2026-04-29-article-phishing-triage-agent.md` l.26 | « L'agent fonctionne sous une **identité dédiée** dans Entra ID » | `/blog/dossier-2026-04-15-entra-agent-id/` | P1 | M#25 |
| 25 | `2026-04-29-article-claude-copilot-m365.md` l.52 | « Le sujet est **la maturité du dispositif de gouvernance AI** dans l'organisation » | `/blog/dossier-2026-04-15-entra-agent-id/` | P1 | M#27 |
| 26 | `dossier-2026-04-15-entra-agent-id.md` l.362 | tableau : « Intégration native \| Copilot Studio, Foundry, **Security Copilot** » | `/blog/2026-04-29-article-phishing-triage-agent/` | P1 | M#24 |
| 27 | `dossier-2026-04-15-entra-agent-id.md` l.329-330 | « la DSI (…), **les équipes conformité (audit, RGPD)** » | `/blog/2026-07-08-dossier-dspm/` | P1 | M#30 |
| 28 | `old-modejonctionwindows.md` l.102 | « L'inscription d'un poste depuis le cloud (**via Autopilot**) puis sa jonction automatique » | `/blog/old-enrollautopilotcloud/` | P1 | M#8 |
| 29 | `old-enrollautopilotcloud.md` l.111 | « L'objet ordinateur existera donc **dans l'Azure AD et dans l'AD on-premise** » | `/blog/old-modejonctionwindows/` | P1 | M#9 |
| 30 | `old-modejonctionwindows.md` l.130 | « Les périphériques ayant effectué une **inscription BYOD** via l'application "Portail d'Entreprise Intune" » | `/blog/old-windowsenroll/` | P1 | M#7 |
| 31 | `old-enrollkme.md` l.10 | « A l'instar de **Autopilot** pour les périphériques Windows » | `/blog/old-enrollautopilotcloud/` | P2 | nouveau |
| 32 | `2026-04-16-IntuneSuite-in-M365.md` l.33 | ajout préparé le 18/11 : « La **gestion de Windows Server par Intune**, en préversion depuis novembre 2026, attend encore sa licence définitive. » | `/blog/2026-11-19-intune-gestion-windows-server/` | P1 | préparé, non appliqué |
| 33 | `2026-04-29-article-phishing-triage-agent.md` l.52 | « L'agent traite uniquement les **emails signalés par les utilisateurs** » | `/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps/` | P2 | nouveau |
| 34 | `2026-04-22-windows-entra-passkeys.md` l.23 | « l'**authentification passwordless résistante au phishing** sur des appareils non-Entra-joined » | `/blog/2026-05-18-sso-linux-macos/` | P2 | M#20 |
| 35 | `old-windowsenroll.md` l.225 et l.227 | liste des plateformes : « **Android Entreprise** », « **iOS/iPadOS** » | `/blog/old-android-entreprise/`, `/blog/old-ios-entreprise/` | P2 | nouveau |

Tous les fichiers source et cible existent (vérifiés dans `src/content/blog/`, id en minuscules : `2026-05-18-SSO-Linux-MacOS.md` donne `/blog/2026-05-18-sso-linux-macos/`, `2026-04-16-IntuneSuite-in-M365.md` donne `/blog/2026-04-16-intunesuite-in-m365/`).

Avant pose : vérifier la charte sur chaque ancre (pas de tiret cadratin ni de point-virgule ajoutés), puis `node scripts/seo-check.mjs <fichier> --stage final` et `npm run build`. Commit `seo: linking — ...` via `/tic-seo`, après OK de Daniel.

### 6.3 Liens entrants après application

| Page | Avant | Après 6.1 + 6.2 | Après publication de Perception |
|---|---|---|---|
| P2 dossier DSPM | 0 | 4 (P1, P3, C1, E4) | 5 |
| E3 memberOf | 0 | 3 (E1, W, O6) | 3 |
| O6 Android Enterprise | 0 | 3 (O7, O4, O1) | 3 |
| E2, I3, O4, O5, O7, P3, C2, PN | 0 | 2 chacun | 2 |
| P1 DSPM unifié | 0 | 1 (P2, volontaire : page subordonnée, K1) | 1 |
| E4, D1, O1, O2, O3, W | 1 à 2 | 3 chacun | E4 et D1 : 4 |
| I4 | 3 | 3 | 3 |
| N, E1 | 1 à 2 | 2 | 2 |
| I1, I2, C1 | 1 | 1 | 1 |

**Orphelins après application : 0** (12 aujourd'hui). Pages à 3 liens entrants ou plus : 10 sur 24 (contre 1 aujourd'hui). I1, I2 et C1 restent à 1 faute de phrase naturelle : le hub Intune (trou 1) et le dossier Agent 365 (trou 2) les relèveront.

### 6.4 Liens à prévoir dans les pages à créer

- Hub Intune → O1 à O7, I1, I3, I4, W, futurs guides 6 et 9. Chaque old-* → hub.
- Dossier Agent 365 → E4, C1, C2, P2, D1, Perception. E4 et C2 → Agent 365.
- Guide DLP Copilot → P2, P3, C1. P2 et P3 → guide.
- Guide Security Copilot E5/E7 → D1, Perception, I1, E4.
- Guide Sentinel portail Defender → Perception, D1, PN (Defender XDR touché le 12/11).
- Guide NTLM → N, W, I4. N → guide (avis d'expert « Restrict NTLM »).
- Guides passkeys et groupes dynamiques : repris du 15/11 (E2, I3, O2 / E3, O3, I4, O6).
- Brouillon Perception : ses trois liens sortants (E4, D1, C2) sont déjà dans le texte.

## 7. Checklist

- [x] Aucun mot-clé principal partagé entre deux pages publiées, sous réserve de K1 et K2 (ouvertes) et de K7 (brouillon à retirer)
- [x] Chaque nouveau trou a un mot-clé distinct de la carte (Agent 365, Sentinel portail Defender, désactiver NTLM, santé des services)
- [x] Fusion étiquettes de sensibilité + DLP Copilot justifiée par le recouvrement (5-6)
- [x] Aucun orphelin après application des 35 liens
- [ ] 3 liens entrants par page : 10/24 après application, le reste dépend des hubs Intune et Agent 365
- [x] Gabarits conformes au schéma Zod (`dossiers`/`guides`, subcategory `intune`, `entra`, `purview`, `defender`, `ia`, `autre`)
- [~] Recouvrement ≥ 4 entre pairs de cluster : vérifié pour Apple (5), DSPM (5), DLP Copilot (5-6), Autopilot (4). Les clusters Defender et IA tiennent par cohérence de pilier (scores 0-2), assumé

## 8. Données structurées (Content Architecture, pour audit-data.json)

```json
{
  "category": "Content Architecture",
  "audit_date": "2026-12-01",
  "previous_audit": "2026-11-15",
  "site": "https://tuneincloud.fr",
  "serp_method": "WebSearch index US (pas google.fr), recouvrement estime, sans rang ni volume",
  "articles_total": 24,
  "drafts_considered": ["2026-11-23-microsoft-perception-agents-securite", "dossier-2026-04-26-purview-new-dspm"],
  "internal_links_valid": 21,
  "internal_links_broken": 0,
  "orphans": ["2026-04-22-windows-entra-passkeys","2026-05-05-dspm-unifie","2026-05-18-sso-linux-macos","2026-07-08-dossier-dspm","2026-07-20-purview-entrainternetaccess","2026-10-12-entra-memberof-groupes-dynamiques","2026-10-19-copilot-televersement-agents-avances","2026-11-17-panne-microsoft-365-12-novembre","old-android-entreprise","old-enrollabm","old-enrollkme","old-ios-entreprise"],
  "matrix_2026_11_15": {"total": 37, "done": 3, "partial": 1, "pending": 33, "dropped_no_anchor": 8},
  "links_to_add": 35,
  "links_to_add_p0": 20,
  "inbound_after_matrix": {"gte3": 10, "eq2": 10, "eq1": 4, "orphans": 0},
  "cluster_gaps": [
    {"keyword": "enrolement Intune", "pillar": "Intune", "format": "dossier intune", "status": "existing_to_create", "priority": 1},
    {"keyword": "Microsoft Agent 365", "pillar": "IA/Copilot (hub)", "format": "dossier ia", "status": "new", "priority": 2},
    {"keyword": "DLP Copilot Purview (+ etiquettes de sensibilite)", "pillar": "Purview", "format": "guide purview", "status": "existing_extended", "priority": 3},
    {"keyword": "Security Copilot Microsoft 365 E5 et E7", "pillar": "Defender", "format": "guide defender", "status": "existing_to_create", "priority": 4},
    {"keyword": "Sentinel portail Defender", "pillar": "Defender", "format": "guide defender", "status": "new", "priority": 5},
    {"keyword": "Autopilot device preparation", "pillar": "Intune", "format": "guide intune", "status": "existing_to_create", "priority": 6},
    {"keyword": "deployer passkeys Entra ID", "pillar": "Entra", "format": "guide entra", "status": "existing_to_create", "priority": 7},
    {"keyword": "groupe dynamique Entra ID", "pillar": "Entra", "format": "guide entra", "status": "existing_to_create", "priority": 8},
    {"keyword": "Endpoint Privilege Management Intune", "pillar": "Intune", "format": "guide intune", "status": "existing_to_create", "priority": 9},
    {"keyword": "desactiver NTLM", "pillar": "Defender / securite Windows", "format": "guide autre", "status": "new", "priority": 10},
    {"keyword": "sante des services Microsoft 365", "pillar": "M365 transverse", "format": "guide autre", "status": "new_optional", "priority": 11}
  ],
  "cannibalization": [
    {"id": "K1", "pages": ["2026-05-05-dspm-unifie","2026-07-08-dossier-dspm"], "overlap": 5, "severity": "high", "status": "open", "target": "2026-07-08-dossier-dspm"},
    {"id": "K2", "pages": ["old-ios-entreprise","old-enrollabm"], "overlap": 5, "severity": "medium", "status": "open", "target": "old-enrollabm"},
    {"id": "K7", "pages": ["draft:dossier-2026-04-26-purview-new-dspm","2026-07-08-dossier-dspm"], "severity": "high_if_published", "status": "new", "action": "retirer le brouillon de draft/"},
    {"id": "K8", "pages": ["dossier-2026-04-15-entra-agent-id","A CREER: agent-365"], "overlap": 2, "severity": "low", "status": "anticipated"},
    {"id": "K9", "pages": ["2026-11-16-outlook-faille-ntlm-microsoft-365-apps","A CREER: desactiver-ntlm"], "overlap": 1, "severity": "low", "status": "anticipated"},
    {"id": "K10", "pages": ["2026-11-17-panne-microsoft-365-12-novembre","A CREER: sante-services-m365"], "overlap": 2, "severity": "low", "status": "anticipated"}
  ],
  "keyword_map_discrepancies": ["Microsoft Perception: statut planifie alors que le brouillon existe", "Security Copilot E5: l'offre couvre aussi E7", "pilier Defender: 3 pages a la publication de Perception, a separer du pilier IA"]
}
```

## Sources consultées (SERP, 2026-12-01)

- Microsoft Learn : `microsoft-agent-365` (overview, capabilities-entra), `entra/agent-id`, `copilot/security/security-copilot-inclusion`, `azure/sentinel/microsoft-sentinel-defender-portal`, `autopilot/device-preparation/compare`, `entra/identity/authentication/how-to-enable-passkey-fido2` et `passkey-profiles`, `entra/identity/users/groups-dynamic-membership`, `intune/epm/deployment-planning`, `purview/dlp-microsoft365-copilot-location-learn-about`, `purview/data-security-posture-management-learn-about`, `purview/dspm-task-mapping`.
- Tech Community : calendrier de transition Sentinel vers le portail Defender (`4490464`), « Advancing Windows security: disabling NTLM by default » (`4489526`), DSPM (`4470984`), Perception Ignite 2026 (`4571834`).
- Presse et tiers (titres et extraits de SERP) : lemondeinformatique.fr, blogdumoderateur.com, petri.com, futurumgroup.com, helpnetsecurity.com, neowin.net, it-connect.fr, heise.de, next.ink, ayinedjimi-consultants.fr, ninjaone.com/fr, cloudinfra.net, tech-insider.org, corbado.com, clubic.com.
