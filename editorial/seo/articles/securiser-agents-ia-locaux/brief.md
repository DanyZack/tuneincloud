# Brief SEO : agents IA locaux

Date : 2026-12-09. Étape SEO 0 de `/tic-pipeline`. Entrées : `sources.md`,
`cluster.md`, `serp.md` (même dossier), `editorial/seo/mots-cles.md`.

**Limite de méthode.** DataForSEO n'est pas branché. Les données de SERP sont des
estimations qualitatives (recherche web gratuite localisée US, sans volumes ni
positions). À confirmer dans Search Console après publication.

## 0. Cadre

| Point | Valeur |
|---|---|
| Format | Article presse |
| `category` / `subcategory` | `actualites` / `articles` |
| Longueur | 800-1500 mots (viser 1100-1300) |
| Source principale | Vidéo Microsoft Mechanics « Find and Secure Local Agents with Microsoft Agent 365 », 8 décembre 2026 (transcription dans `sources.md`) |
| Source complémentaire | Billet Tech Community « What's new in Microsoft Agent 365: Ignite 2026 » (17 novembre 2026, mis à jour le 2 décembre) : statuts GA/Preview et licences |
| Fil conducteur imposé (Daniel) | La démonstration de la vidéo, dans son ordre : inventaire Agent 365 → onglets de la fiche agent → MXC + Intune Agent containment → Entra accès conditionnel par niveau de risque → démo Claude Desktop / Snowflake → enquête Defender |
| Pilier / cluster | IA, Copilot et Defender / Gouvernance des agents (hub provisoire : dossier Entra Agent ID) |
| Auteur | Daniel POLÒNIO |

## 1. Mots-clés et intention

**Mot-clé principal : « agents IA locaux »** (variante d'intention dans le H1 et
l'introduction : « sécuriser les agents IA locaux »).

Mots-clés secondaires (placement naturel, sans bourrage) :

| # | Secondaire | Placement |
|---|---|---|
| 1 | agents locaux Agent 365 | introduction, H2 inventaire (ne jamais faire d'« Agent 365 » le sujet principal ni l'ouverture du titre) |
| 2 | Claude Code entreprise / Claude Code Intune | H2 inventaire (exemple de la fiche Claude Code) |
| 3 | Microsoft Execution Containers (MXC) | H2 confinement (aucune page FR sur cette SERP : opportunité) |
| 4 | Agent containment Intune | H2 confinement (nom du nœud de console, garder l'anglais) |
| 5 | accès conditionnel agents / risque de l'agent | H2 Entra |
| 6 | découverte des agents locaux Defender | H2 inventaire, avec le statut GA |
| 7 | protection runtime Defender | une phrase dans le H2 enquête ou limites (place laissée au futur guide) |
| 8 | injection de prompt | H2 démo et H2 enquête |
| 9 | shadow AI | une occurrence, intro ou avis |

**Intention.** Informationnelle dominante (comprendre ce que Microsoft propose
pour voir et contrôler les agents qui agissent sur le poste), avec une
sous-intention commerciale-investigation (quelle licence, quel statut, Microsoft
ou outil tiers). La SERP récompense l'article d'actualité expliquée, pas le
tutoriel : rester au niveau « ce que fait chaque brique, statut, licence,
limites », sans procédure pas à pas (réservée aux futurs guides Agent
containment Intune et protection runtime Defender).

## 2. Find (FLOW, étape Find seulement)

Framework and prompts © Daniel Agrici, CC BY 4.0: github.com/AgriciDaniel/flow

| Axe | Constat |
|---|---|
| Intention du chercheur | Admin Intune, RSSI, admin poste qui voit Claude Code ou GitHub Copilot CLI arriver sur le parc et veut savoir s'il peut le voir, le confiner, le couper |
| Preuves disponibles | Transcription Mechanics (démonstration complète), billet Ignite 2026 (statuts, licences), Learn Defender (découverte, protection runtime) |
| Trous de la SERP FR | Pas de chaîne complète sur un cas, statuts dépassés (articles FR de juin à octobre), licences floues, zéro page FR sur MXC / Agent containment, ambiguïté « LLM local » non levée |
| Priorités | 1) réponse directe + définition, 2) fil de la démo, 3) tableau statut/licence, 4) limites et avis |
| Mesure | Search Console J+7 et J+30 (`suivi.md`) sur « agents IA locaux », « Claude Code entreprise », « Microsoft Execution Containers », « Agent containment Intune » |
| Affirmations à vérifier avant publication | Statut GA de MXC sur Windows 11 (billet Windows de novembre), statut GA de la protection runtime (Windows seulement), couverture macOS de la découverte, chemin console Intune « Endpoint security > Agent containment », licence exacte de la découverte Defender (MDE P2 / E5 à confirmer sur Learn) |

**Personas visés** (ordre de traitement) : admin poste utilisateur de Claude
Code (clarté), admin Intune (action), RSSI (licences, par où commencer), analyste
SOC (enquête). Lecteur venu pour « LLM locaux » : hors cible, à rediriger dès
l'introduction.

## 3. Title, description, slug

**Title proposé (57 caractères)** :
`Agents IA locaux : Agent 365 les trouve, Intune les isole`
Mot-clé en tête, pas d'échéance datée, pas de tiret cadratin. À arbitrer par le
rédac chef (le verbe « isole » renvoie à MXC + Intune, exact).

**Description proposée (150 caractères)** :
`Agents IA locaux comme Claude Code : Agent 365 les inventorie, Intune les confine, Entra adapte l’accès selon le risque. Statut et licence par brique.`
Mot-clé en tête, bénéfice concret, pas de guillemets, pas de tiret cadratin.

**H1** : reprend le title, ou variante d'intention :
« Sécuriser les agents IA locaux : la chaîne Microsoft de bout en bout » (à
arbitrer, le H1 est le `title` sur ce site).

**Slug** : `securiser-agents-ia-locaux`
**Fichier** : `src/content/draft/YYYY-MM-DD-securiser-agents-ia-locaux.md`
(date = `pubDate` fixée par `tic-publieur` à la publication). Images et rapports
nommés `securiser-agents-ia-locaux` sans date.

## 4. Plan H2 indicatif (fil = la démonstration)

Introduction (≈120 mots, sans H2) : **réponse directe dans les 100 premiers
mots**. Contient « agents IA locaux », la définition (agent qui agit sur le
poste géré avec les droits de l'utilisateur : Claude Code, GitHub Copilot CLI,
Claude Desktop), la phrase qui écarte le sens « LLM exécuté en local type
Ollama », et la réponse en une phrase : Microsoft les inventorie (Agent 365 +
Defender), les confine (MXC + Intune), ajuste leur accès selon le risque
(Entra), enquête dans Defender. Source nommée une fois ici : la vidéo Microsoft
Mechanics du 8 décembre, complétée par les annonces d'Ignite 2026. Ensuite, plus
de « selon la vidéo ».

| # | H2 (indicatif) | Mots | Contenu | Mot-clé |
|---|---|---|---|---|
| 1 | Pourquoi les agents IA locaux sont un angle mort | 120 | Les trois principes de la vidéo : identité propre de l'agent (ses actions ne se confondent pas avec celles de l'utilisateur), limites d'accès (l'agent n'hérite pas de tout), risque évalué en continu. Une phrase sur le shadow AI | principal dans le H2 |
| 2 | L'inventaire dans Agent 365, alimenté par Defender | 200 | Filtre « local », colonnes (instances, niveau de risque, utilisateurs actifs, sessions, coût). Fiche Claude Code à risque High et ses onglets : Instances (appareils, modèle, Agent ID), Data and tools (serveurs MCP distants, système de fichiers local, MCP Git), Security (pourquoi le risque est High, cases Defender liés), Activity (tendances, sources de trafic), Access (bloquer, restreindre, confiner). Plus de 60 agents détectés | « découverte des agents locaux Defender », « agents locaux Agent 365 », « Claude Code » |
| 3 | Confiner l'agent : Microsoft Execution Containers et Agent containment Intune | 220 | Démo des factures : l'agent veut écrire dans OneDrive synchronisé, refus immédiat. MXC (Windows 11) + politique Intune « Endpoint security > Agent containment », portée « agents compatibles MXC », chemins Read / Write / Deny, la troisième règle (Deny OneDrive) explique le blocage. Point fort : la frontière s'applique hors du contrôle de l'agent. Option alternative : marquer l'appareil non conforme. Pas de pas à pas | « Microsoft Execution Containers », « Agent containment Intune » |
| 4 | Accès conditionnel Entra : des droits qui baissent avec le risque | 180 | Agent ID unique, règles par niveau (Medium = lecture seule sur destinations et catégories d'apps, High = blocage total). Les trois dimensions du risque : runtime, exposition, rayon d'impact. Évaluation au moment de l'action, pas seulement à la connexion (apport Ignite). Lien obligatoire vers le dossier Entra Agent ID en deux phrases, sans réexpliquer | « accès conditionnel agents », « risque de l'agent » |
| 5 | La démonstration Claude Desktop et Snowflake, du risque Low au risque High | 200 | Récit en séquence : tableau de bord Q3 2025 autorisé, création de groupe Entra en Low, injection de prompt bloquée et passage en Medium, lecture OK mais écriture refusée, demande avec numéro de sécurité sociale bloquée et alerte DLP endpoint, passage en High, la requête Snowflake initiale n'atteint même plus l'API. Une phrase pour distinguer Claude Desktop / Claude Code / Claude comme modèle de Copilot (lien) | « injection de prompt » |
| 6 | L'enquête dans Defender | 120 | Cases, incident « prompt injection », graphe d'attaque, trois premières alertes Insider Risk Purview, alertes d'injection. Une phrase sur la protection runtime Defender (GA Windows, modes Audit / Block) | « protection runtime Defender » |
| 7 | Statut et licence de chaque brique | 150 | **Tableau GEO** (voir section 6). Rappel : Preview = pas de production sans pilote | « agents IA locaux » dans la phrase d'introduction du tableau |
| 8 | Mon avis : inventorier avant de bloquer | 180 | Lecture critique de Daniel (voir section 5). Par où commencer. Limites | aucune contrainte |
| — | Sources | — | Vidéo Mechanics, billet Ignite 2026, Learn Defender (découverte, protection runtime), billet Windows MXC. MC éventuels ici seulement | — |

Total indicatif : ≈1 490 mots avec l'introduction. Si dépassement, raccourcir
le H2 1 et le H2 6 en premier.

H2 en forme de question possibles si le rédacteur préfère (FAQPage) :
« Quelle licence pour sécuriser les agents IA locaux ? » pour le H2 7. Pas de
bloc FAQ séparé : un article presse n'en a pas besoin.

## 5. Questions à traiter (une ou deux phrases autonomes chacune)

1. **Agent IA local ou LLM local ?** Un agent IA local, ici, est un outil comme
   Claude Code, GitHub Copilot CLI ou Claude Desktop qui agit sur le poste avec
   des outils, des fichiers et des serveurs MCP. Rien à voir avec l'exécution
   d'un modèle en local type Ollama ou LM Studio : le modèle peut être dans le
   cloud, c'est l'agent qui est local. (À poser dès l'introduction.)
2. Comment savoir quels agents tournent sur mes postes ? (découverte Defender,
   inventaire Agent 365)
3. La découverte bloque-t-elle les agents ? Non : bloquer passe par l'onglet
   Access, MXC, Intune, Entra ou la protection runtime.
4. Quelle licence faut-il ? (tableau)
5. MXC est-il GA, et que gère Intune dessus ? (MXC GA, contrôles Intune Preview)
6. Que règle-t-on dans Agent containment ? (chemins Read / Write / Deny)
7. Comment est calculé le risque d'un agent ? (runtime, exposition, rayon
   d'impact, niveaux Low / Medium / High)
8. Windows seulement ? (découverte Windows et macOS, protection runtime et MXC
   Windows)
9. Que se passe-t-il en cas d'injection de prompt ? (blocage, passage en
   Medium, alerte Defender, DLP endpoint)
10. Claude Code, Claude Desktop, Claude for Intune, Claude dans Copilot : de quoi
    parle-t-on ? (une phrase, lien vers l'article Claude Copilot)

## 6. Apport original attendu (Information Gain)

Ce qu'aucune page FR ne donne aujourd'hui, et que l'article doit apporter :

1. **La chaîne complète sur un seul cas**, en français, dans l'ordre de la
   démonstration. Les articles FR repérés (eWeek FR, eSecurityPlanet FR, Next)
   traitent une brique à la fois et datent de juin à octobre.
2. **Le tableau statut / licence par brique**, à jour de décembre 2026 :

| Brique | Ce qu'elle fait | Statut (déc. 2026) | Licence |
|---|---|---|---|
| Découverte des agents locaux (Defender) | Détecte plus de 60 agents et leurs serveurs MCP, Windows et macOS gérés | GA | Defender for Endpoint (P2 / E5 à confirmer sur Learn) |
| Inventaire des agents locaux dans Agent 365 | Registre, fiches, onglets, actions Access | Preview (gouvernance agents locaux et shadow) | Agent 365 ou ME7 (agents non Microsoft) |
| Entra Agent ID automatique (Claude Code, GitHub Copilot CLI) | Identité propre de l'agent | Preview | Agent 365 ou ME7 |
| Microsoft Execution Containers | Isolement de l'exécution sur Windows 11 | GA | Windows 11 (à confirmer) |
| Contrôles Intune pour agents locaux (Agent containment) | Chemins Read / Write / Deny appliqués par MXC | Preview | Agent 365 ou ME7 (à confirmer) |
| Risque dynamique de l'agent | Niveau Low / Medium / High (runtime, exposition, rayon d'impact) | Preview | Agent 365 ou ME7 |
| Accès conditionnel Entra par niveau de risque | Droits restreints puis coupés, évalués à l'action | Preview | Agent 365 ou ME7 (Entra ID P1/P2 à confirmer) |
| DLP Purview pour agents locaux | Claude Code, Claude Desktop, GitHub Copilot CLI, extensions VS Code | Preview | à confirmer |
| Protection runtime Defender | Bloque les instructions malveillantes avant l'action, Audit ou Block | GA sur Windows | Defender for Endpoint (à confirmer) |

   Les cellules « à confirmer » sont à vérifier sur Learn par le rédacteur et le
   rédac chef. Ne pas publier une licence non sourcée : écrire « non précisé par
   Microsoft » si rien n'est trouvé.
3. **La lecture critique de Daniel** :
   - la démo montre un scénario de bout en bout, mais presque toute la chaîne
     est en Preview : en production aujourd'hui, seuls la découverte, MXC et la
     protection runtime sont GA ;
   - le confinement ne bloque que ce que la politique interdit : un transfert
     autorisé reste autorisé ;
   - « agents pris en charge » seulement (plus de 60) : un outil maison ou rare
     échappe à la découverte ;
   - la facture : les fonctions qui comptent pour des agents tiers exigent
     Agent 365 ou ME7 ;
   - par où commencer : inventaire d'abord, mode Audit ensuite, blocage enfin ;
     articulation avec les paramètres gérés de Claude Code côté Anthropic.
4. **Le contexte RGPD et européen** : un agent local qui lit des fichiers et
   appelle des serveurs MCP distants est un traitement à documenter (registre,
   AIPD si données sensibles, comme le numéro de sécurité sociale de la démo).
   La télémétrie de découverte et le risque dynamique transitent par les
   services Microsoft : vérifier la couverture EU Data Boundary (à confirmer,
   ne rien affirmer sans source). Rappel bref de l'AI Act si utile, sans
   développer.
5. **Marqueur d'expérience first-hand** : une phrase de Daniel sur ce qu'il
   observe chez ses clients (Claude Code ou Copilot CLI installés hors
   inventaire), à fournir par Daniel, ne pas inventer.

## 7. Liens internes sortants (fichiers vérifiés le 2026-12-09)

| Priorité | URL | Ancre proposée | Emplacement |
|---|---|---|---|
| Obligatoire | `/blog/dossier-2026-04-15-entra-agent-id/` | « identité Microsoft Entra Agent ID » | H2 4 (accès conditionnel) |
| Recommandé | `/blog/2026-04-29-article-claude-copilot-m365/` | « Claude dans Microsoft 365 Copilot » | H2 5 ou introduction (lever la confusion) |
| Recommandé | `/blog/2026-10-19-copilot-televersement-agents-avances/` | « qui peut téléverser des agents dans Copilot » | H2 8 (gouvernance des agents cloud d'abord) |
| Recommandé | `/blog/2026-07-20-purview-entrainternetaccess/` | « DLP réseau via Entra Internet Access » | H2 5 ou 6 (DLP, Global Secure Access) |
| Optionnel | `/blog/2026-10-08-intune-baseline-windows-11-26h2/` | « baseline de sécurité Windows 11 26H2 » | H2 3 (même nœud Endpoint security) |

Fichiers présents dans `src/content/blog/` : `dossier-2026-04-15-entra-agent-id.md`,
`2026-04-29-article-claude-copilot-m365.md`,
`2026-10-19-copilot-televersement-agents-avances.md`,
`2026-07-20-purview-entrainternetaccess.md`,
`2026-10-08-intune-baseline-windows-11-26h2.md`. Le brouillon Microsoft
Perception n'est pas publié : aucun lien vers lui tant qu'il n'est pas en ligne.

Liens externes (section Sources) : vidéo Mechanics, billet Ignite 2026, Learn
`defender-endpoint/local-agent-discovery-overview`,
`defender-endpoint/ai-agent-runtime-protection-overview`, billet Windows MXC du
7 octobre 2026.

Liens entrants à poser à la publication (`seo: linking`) : voir `cluster.md`
section 6 (dossier Entra Agent ID obligatoire, téléversement Copilot et DLP
réseau recommandés).

## 8. Éléments GEO (sous la règle « Sources et dates sans lourdeur »)

- **Réponse directe dans les 100 premiers mots** : définition de l'agent IA
  local, distinction avec les LLM locaux, la chaîne Microsoft en une phrase.
- **Source et date nommées une seule fois**, dans l'introduction (« la vidéo
  Microsoft Mechanics du 8 décembre, complétée par les annonces d'Ignite
  2026 »). Ensuite, les faits sont énoncés sans « selon », « d'après la vidéo »,
  « le billet précise ». Tout renvoie à la section Sources. Cette règle prime
  sur la recommandation GEO « source dans la phrase ».
- **Tableau statut / licence** (section 6) : l'élément le plus citable, absent
  de la SERP FR.
- **Chiffres et entités précis, sans lourdeur** : plus de 60 agents détectés,
  trois dimensions du risque, trois niveaux (Low, Medium, High), trois types de
  règles (Read, Write, Deny), noms exacts (Microsoft Execution Containers,
  Agent containment, Entra Agent ID, Agent 365, ME7). Dates à la granularité
  utile (« mi-novembre » pour Ignite), dites une fois.
- **Phrases extractibles** de 15 à 30 mots dans chaque H2, une idée par phrase,
  formulées de façon autonome (les questions 3, 4, 5 et 8 sont les plus mal
  servies en français).
- **Schéma** (rôle de l'illustrateur, article presse : pas de schéma obligatoire
  ; s'il en fait un) : chaîne inventaire → confinement → accès → enquête, `alt`
  de 80 à 125 caractères contenant « agents IA locaux ».
- Pas de numéro MC dans le corps. Pas de tiret cadratin. Pas de point-virgule.
  Pas de « nous ».

## 9. E-E-A-T

- Signature Daniel POLÒNIO, `pubDate` réelle.
- Statut GA/Preview et licence sur chaque brique, cellules non sourcées
  signalées.
- Une phrase d'expérience terrain fournie par Daniel.
- Sources primaires Microsoft en fin d'article (vidéo, Tech Community, Learn,
  blog Windows).

## 10. Contrôles avant relecture

- `node scripts/style-check.mjs <brouillon>` sans alerte bloquante.
- `node scripts/seo-check.mjs <brouillon> --stage draft` : title 50-65 (cible
  55-60), description 140-160, mot-clé « agents IA locaux » dans le title et la
  description, longueur 800-1500 mots, 3 liens internes au moins.
