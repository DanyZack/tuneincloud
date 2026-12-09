# Citabilité IA (GEO) : agents IA locaux

Date : 2026-12-09. Fichier analysé : `src/content/draft/2026-12-09-securiser-agents-ia-locaux.md`
(brouillon, pas en ligne). Mot-clé principal : « agents IA locaux ». Analyse sur fichier :
pas de robots.txt, llms.txt ni rendu à tester (déjà en place sur le site, règle 5 du CLAUDE.md).
DataForSEO non utilisé. Règle du site appliquée : sources et dates nommées une fois au début,
puis section Sources. Aucune recommandation d'attribution répétée.

## Score GEO : 74/100

| Dimension | Poids | Note | Commentaire |
|---|---|---|---|
| Citabilité | 25 | 19 | Intro définitionnelle excellente, tableau statut/licence très extractible. Trois sections narratives (fiche Claude Code, Snowflake, enquête Defender) dépendent du contexte « la démonstration » |
| Lisibilité structurelle | 20 | 15 | H2 déclaratifs porteurs d'entités, un tableau. Pas de liste là où le texte énumère (trois principes, plan d'action) |
| Multimodal | 15 | 8 | Un tableau. `heroImage` vide. La bannière `article-defender3.png` n'existe pas encore dans `public/images/banarticle/` (seules 1 et 2 existent) : à créer par l'illustrateur ou à remplacer |
| Autorité et marque | 20 | 16 | 8 sources Microsoft primaires (Learn, Tech Community, Windows Blog, Mechanics), statut GA/Preview et licence par brique, « à confirmer » honnêtes, avis d'auteur en « je ». Agent 365 et Microsoft 365 E7 jamais définis |
| Accessibilité technique | 20 | 16 | Astro statique (SSR), robots.txt et llms.txt en place. 5 liens internes vérifiés, tous existants. Pas de schéma JSON-LD propre à l'article vérifiable sur fichier |

Longueur corps : environ 1 350 mots hors tableau, dans la fourchette article presse.

## Analyse passage par passage

| Passage | Verdict | Détail |
|---|---|---|
| Introduction | Fort | Définition dans la première phrase (« sont des agents IA locaux : ... »), distinction Ollama utile, réponse en trois verbes (inventorient, confinent, restreignent). Dernière phrase « Presque tout est en Preview » trop vague pour être citée |
| Frontière utilisateur/outil | Moyen | Les trois principes sont bien énoncés mais noyés dans un paragraphe. « shadow AI » bien défini |
| Inventaire Defender | Fort puis faible | 1er paragraphe excellent (GA, Windows et macOS, plus de 60 agents, noms exacts). 2e paragraphe raconté depuis la vidéo (« La démonstration ouvre ») : non extractible seul |
| MXC et Agent containment | Fort | Chemin de menu exact, GA daté, nuance « MXC GA, gestion Intune en Preview », couverture initiale nommée. Meilleur bloc citable de l'article |
| Accès conditionnel Entra | Fort | Les trois dimensions du risque sont citables telles quelles. Statut Preview présent |
| Claude Desktop et Snowflake | Faible | Récit chronologique, aucune phrase-réponse. Un moteur ne peut pas en extraire « ce que fait l'accès conditionnel à chaque niveau » sans tout le passage |
| Enquête Defender et runtime | Moyen | Ouvre sur « L'incident arrive dans les cases Defender » : pas de réponse directe, et « cases » se lit comme un anglicisme (écrire « Cases » ou « incidents »). La contradiction GA/Preview est bien traitée (attribution ici nécessaire, elle oppose deux sources) |
| Tableau statut et licence | Très fort | Entités exactes (Defender for Endpoint P2, Microsoft 365 E5/E7, Agent 365). Passage le plus susceptible d'être repris par AI Overviews et Perplexity |
| Mon avis | Fort | « trois seulement sont GA » est extractible. Le plan d'action gagnerait à être une liste ordonnée |
| Alerte RGPD | Fort | Angle européen différenciant, citable tel quel |

Entités nommées : exactes et cohérentes (Microsoft Execution Containers, Endpoint security >
Agent containment, Global Secure Access, Purview Insider Risk Management, DLP endpoint). Seuls
manques : une demi-phrase qui dit ce qu'est Agent 365 (plan de gouvernance des agents de
Microsoft) et Microsoft 365 E7, à formuler depuis les sources (non trouvé dans `sources.md`,
à vérifier avant d'écrire).

## 5 réécritures prioritaires

### 1. Intro, dernière phrase (effort : 2 min, impact fort)

Avant : « Presque tout est en Preview, et sous licence Agent 365 ou Microsoft 365 E7. »

Après : « Seules la découverte Defender et Microsoft Execution Containers sont GA. Le reste est
en Preview, et sous licence Agent 365 ou Microsoft 365 E7. »

Raison : un fait vérifiable au lieu d'une approximation, repris par les réponses « est-ce GA ? ».

### 2. Inventaire, 2e paragraphe (effort : 5 min, impact fort)

Avant : « La démonstration ouvre la fiche de Claude Code, classé au niveau de risque High.
L'onglet « Instances » liste... »

Après : « La fiche d'un agent local dans Agent 365 compte cinq onglets. Instances liste les
appareils, le modèle et l'Agent ID. Data and tools montre les serveurs MCP et les accès aux
fichiers. Security explique le niveau de risque et rattache les cas Defender. Activity trace
l'usage. Access permet de marquer les appareils non conformes, de couper l'accès réseau à
certains sites ou de confiner l'agent dans un Microsoft Execution Container. Dans la
démonstration, Claude Code apparaît au niveau High. »

Raison : bloc autonome qui répond à « que montre Agent 365 sur un agent local ».

### 3. Claude Desktop et Snowflake, phrase d'ouverture (effort : 3 min, impact fort)

Ajouter en tête du 2e paragraphe : « À chaque niveau de risque, l'accès conditionnel retire
des droits à l'agent : tout est permis en Low, la lecture seule s'applique en Medium, tout est
bloqué en High. »

Raison : le récit qui suit devient l'illustration d'une règle énoncée, et la règle est citable.

### 4. Enquête Defender, ouverture (effort : 3 min, impact moyen)

Avant : « L'incident arrive dans les cases Defender. »

Après : « La protection runtime de Defender inspecte la boucle de l'agent et bloque une
injection de prompt avant l'action, en mode Audit ou Block. L'incident remonte ensuite dans le
portail Defender, avec son graphe d'attaque. »

Puis alléger la phrase du 2e paragraphe qui redit la définition. Raison : réponse directe dans
les 40 premiers mots de la section, et suppression de l'anglicisme « cases ».

### 5. Mon avis, plan d'action en liste (effort : 3 min, impact moyen)

Après : « Je commencerais donc par là, puisque Defender for Endpoint P2 suffit :

1. activer l'inventaire, pour savoir si Claude Code ou GitHub Copilot CLI tournent sur vos
   postes, et sous quels comptes
2. déployer la protection runtime en mode Audit sur un groupe pilote
3. passer en mode Block »

Items sans ponctuation finale (pas de point-virgule, charte). Raison : les listes ordonnées sont la forme la plus reprise
par AI Overviews et ChatGPT pour les questions « par où commencer ».

## Hors priorité

- Les trois principes (section 1) pourraient devenir une liste à puces courte.
- Bannière `article-defender3.png` absente : bloquant visuel, pas GEO, à traiter par l'illustrateur.
- Pas de H2 en question : acceptable pour un article presse, l'intro répond déjà à
  « qu'est-ce qu'un agent IA local ».

## Scores par plateforme (estimation)

| Plateforme | Score | Atout | Frein |
|---|---|---|---|
| Google AI Overviews | 72 | Tableau statut/licence, définition en intro | Requête FR peu volumineuse, récit de démo |
| ChatGPT Search | 74 | Sources Microsoft primaires, avis tranché | Peu de présence de marque hors site |
| Perplexity | 78 | Faits datés, liens Learn, tableau | Aucun |
| Bing Copilot | 73 | Entités Microsoft exactes | Sections narratives |
