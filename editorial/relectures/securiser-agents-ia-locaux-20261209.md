# Rapport de relecture : Agents IA locaux, Agent 365 les trouve, Intune les isole

**Fichier** : `src/content/draft/2026-12-09-securiser-agents-ia-locaux.md` (brouillon, corrigé en place, aucun commit)
**Format** : Article presse (`actualites` / `articles`)
**Date de publication prévue** : 2026-12-09 (`pubDate` non modifiée)
**Date de relecture** : 2026-12-09
**Mot-clé principal** : « agents IA locaux »
**Verdict global** : ⚠️ Publiable après corrections (corrections appliquées, trois décisions restent à Daniel)

## Synthèse

Le brouillon tient sa promesse : il raconte la vidéo Microsoft Mechanics du 8 décembre et la recoupe avec la documentation, brique par brique, statut et licence compris. Chaque fait attribué à la démonstration figure dans la transcription horodatée. Les écarts trouvés portent sur les statuts : la DLP Purview pour agents locaux est « en Preview » selon le billet Ignite, mais le Message Center annonce une Preview publique fin janvier 2027. La GA de la découverte n'est pas datée d'Ignite. La protection runtime reste en Preview sur Learn. Le texte a été resserré (intro sous 100 mots, corps à 1 495 mots) et passe `style-check` et `seo-check` sans alerte.

## Pré-contrôles mécaniques

| Contrôle | Avant | Après |
|---|---|---|
| Tirets cadratins | 0 | 0 |
| Point-virgule | 0 | 0 |
| Liens internes (5) | tous existants (`2026-10-08-intune-baseline-windows-11-26h2`, `dossier-2026-04-15-entra-agent-id`, `2026-04-29-article-claude-copilot-m365`, `2026-07-20-purview-entrainternetaccess`, `2026-10-19-copilot-televersement-agents-avances`) | inchangés |
| Frontmatter | `actualites` / `articles` valides, title 57 car., description 150 car. | inchangé |
| « brebes » | 0 | 0 |
| Mots (corps hors frontmatter, `wc -w`) | 1 735 bruts, 1 419 selon seo-check | 1 495 selon seo-check (fourchette 800-1500) |
| `style-check` | 0 alerte | 0 alerte (une alerte « rythme monotone » apparue pendant les corrections a été traitée) |
| `seo-check --stage draft --keyword "agents IA locaux"` | 0 alerte | 0 alerte (alertes intermédiaires « 1579 mots » et « premier paragraphe de 133 mots » traitées) |

Frontmatter : **aucune modification** (title, description, pubDate, category, subcategory intacts). `heroImage` vide et bannière `article-defender3.png` absente : rôle de l'illustrateur, non traités.

## 1. Sources

| URL | État | Vérifiée le | Commentaire |
|---|---|---|---|
| youtube.com/watch?v=xBCxDEcCxH0 (Microsoft Mechanics) | ✅ OK | 2026-12-09 | WebFetch ne rend que le titre. Contrôle fait sur la transcription horodatée de `editorial/seo/articles/securiser-agents-ia-locaux/sources.md` |
| techcommunity…/whats-new-in-microsoft-agent-365-ignite-2026/4571753 | ✅ OK | 2026-12-09 | Lu au navigateur intégré. Publié le 17 nov., « Updated Dec 02, 2026 ». Confirme GA découverte Defender, Preview Entra Agent ID, gouvernance, risque dynamique, DLP, Intune ; GA runtime sur Windows ; licences premium Agent 365 ou ME7 ; Agent 365 = « observability platform for AI », lancé en mai 2026 |
| techcommunity…/a-guide-to-governing-local-ai-agents-with-intune/4573284 | ✅ OK | 2026-12-09 | Lu au navigateur intégré. MXC GA sur Windows 11, Agent containment (Deny, read-only, read-write) en Preview, couverture initiale GitHub Copilot CLI et OpenAI Codex CLI, conformité logicielle en Preview publique |
| blogs.windows.com/…/microsoft-execution-containers-… (7 oct. 2026) | ✅ OK | 2026-12-09 | MXC « now generally available ». Claude Code cité parmi les agents qui vont « releasing support » (prise en charge à venir). Aucune mention d'édition ni de licence Windows |
| learn…/defender-endpoint/local-agent-discovery-overview | ✅ OK | 2026-12-09 | MAJ 5 déc. Windows et macOS, MCP |
| learn…/defender-endpoint/discover-local-ai-agents | ✅ OK | 2026-12-09 | MAJ 5 déc. Licences confirmées : MDE P2 pour la découverte, E7 ou Agent 365 + MDE P2 pour le niveau de risque, E5 et E7 incluent MDE P2. Clouds souverains non pris en charge |
| learn…/defender-endpoint/ai-agent-support-matrix | ✅ OK | 2026-12-09 | MAJ 13 nov. Découverte « generally available » sauf scénarios Preview (extensions VS Code macOS, WSL). 66 entrées Windows, Ollama Desktop et LM Studio présents. Protection runtime : tableau « Windows (preview) » |
| learn…/defender-endpoint/ai-agent-runtime-protection-overview | ✅ OK | 2026-12-09 | MAJ 20 nov. Titre « (Preview) ». Défaut connu Claude Code en mode Block confirmé. Preuves de prompt envoyées « without redaction », activation par défaut dans une prochaine version de la plateforme Defender Antivirus. Aucune mention EU Data Boundary |

Pages consultées pour vérification, **non ajoutées à l'article** (règle : le rédac chef n'enrichit pas) :
- learn…/defender-endpoint/configure-ai-agent-runtime-protection (MAJ 20 nov., Preview) : licences runtime MDE P2, M365 E5, Agent 365 ou M365 E7, confirmées.
- learn…/defender-endpoint/whats-new-in-microsoft-defender-endpoint (MAJ 4 déc.) : découverte GA listée en **octobre 2026**, aucune entrée GA pour la protection runtime.
- learn…/entra/identity/conditional-access/agent-id (MAJ 7 oct.) : accès conditionnel pour agents = Microsoft 365 E7 (qui « includes Agent 365 and Microsoft Entra Suite ») ou Agent 365 + Entra P1 ou M365 E3.
- MC1558037 (Message Center, 17 nov., lu via mc.merill.net) : DLP Purview pour agents locaux en Preview publique fin janvier à fin février 2027, GA fin mars à fin avril 2027, licence « requise » non précisée.

## 2. Exactitude technique

### Faits attribués à la démonstration (exigence de Daniel)

Tous vérifiés dans la transcription : registre filtré sur les agents locaux avec instances, risque, utilisateurs actifs, sessions, coût (1:46-2:07) ; fiche Claude Code High, onglets Instances, Data and tools (MCP distant, système de fichiers, MCP Git), Security (risque et « related cases from Microsoft Defender »), Activity, Access (non-conformité, sites, MXC) (2:12-3:21) ; factures et OneDrive bloqué (3:35-3:59) ; Endpoint security > Agent containment, agents MXC, Read/Write/Deny, troisième entrée (4:09-4:51) ; règles Medium (lecture) et High (blocage) (5:31-5:57) ; trois dimensions du risque (6:01-6:25) ; Claude Desktop, Snowflake, Q3-Close Reviewers, injection en deuxième ligne, Medium, lecture OK et création KO, numéro de sécurité sociale bloqué avec DLP endpoint, High, appel API non émis (6:46-8:57) ; Cases, graphe d'attaque, trois alertes risque interne Purview puis injections (9:20-9:49).

Deux formulations ajustées pour coller à la vidéo : « Purview Insider Risk Management » (la vidéo dit « flagged as insider risk by Microsoft Purview ») et la citation de clôture, qui omettait « supported ».

### Points transmis par le rédacteur

1. **Protection runtime GA ou Preview** : billet (MAJ 2 déc.) = GA Windows ; overview et configure Learn (MAJ 20 nov.), matrice (13 nov.) et What's new Defender (4 déc.) = Preview, aucune annonce GA. Tranché dans le texte : les deux sources restent nommées (l'attribution est nécessaire puisqu'elles se contredisent), et Daniel prend position (« Tant que Learn n'a pas basculé, je la traite comme une Preview »). L'intro dit « GA sans réserve » pour la découverte et MXC seulement.
2. **Défaut Claude Code en mode Block** : confirmé mot pour mot sur Learn. Conservé.
3. **MXC GA, Intune en Preview, Copilot CLI et Codex CLI d'abord** : confirmé (guide Intune et blog Windows). Ajout d'une demi-phrase sourcée par le blog Windows déjà cité : la prise en charge de MXC par Claude Code « n'est qu'annoncée ». Elle éclaire l'onglet Access de la démo, qui propose de confiner Claude Code dans MXC.
4. **Licences** : découverte MDE P2 ✅, niveau de risque E7 ou Agent 365 + MDE P2 ✅, runtime MDE P2 / E5 / Agent 365 / E7 ✅.
5. **Cellules « à confirmer »** :
   - Entra Agent ID automatique : aucune licence trouvée sur Learn pour les agents locaux. « À confirmer » conservé.
   - Prérequis de l'accès conditionnel : trouvés sur Learn (E7, ou Agent 365 + Entra P1 ou M365 E3), mais sur une page absente des Sources. **Décision Daniel** (voir plus bas). « À confirmer » conservé en attendant.
   - MXC dans Windows 11 : la vidéo dit « available in Windows 11 », aucune source ne précise éditions ni licence. Cellule reformulée : « Disponible dans Windows 11, éditions et licence à confirmer ».
   - DLP Purview agents locaux : le Message Center parle de « required licensing » sans la nommer. « Non précisée par Microsoft » est exact.
   - Agent containment Intune : aucune licence trouvée. « Non précisée par Microsoft » conservé.
6. **RGPD** : envoi sans caviardage et activation par défaut à venir confirmés. EU Data Boundary absente des pages Learn. Phrase sur le numéro de sécurité sociale passée au conditionnel : la démo ne montre pas cette donnée dans une alerte, Learn dit seulement que le contenu capturé « peut » y figurer.
7. **« Plus de 60 agents »** : billet = « more than 60 » ; matrice = 66 entrées sous Windows (dont 9 extensions VS Code), 58 sous macOS, 3 sous WSL. « Plus de 60 » est exact. Conservé.
8. **Citation anglaise** : traduite. La version d'origine omettait « supported », ce qui faussait la juxtaposition. Nouvelle phrase : « Microsoft promet de ranger les agents locaux pris en charge sous les outils d'identité, de stratégie, de sécurité et de réponse « que vous utilisez déjà » ». Daniel peut revenir à l'anglais (12 mots, pas 13) s'il préfère la citation brute.

### Imprécisions trouvées en plus

- « GA depuis Ignite 2026 » pour la découverte : le What's new de Defender la place en octobre 2026. Date supprimée, le statut GA reste.
- DLP Purview « en Preview » : le Message Center annonce la Preview publique pour fin janvier 2027. Corrigé en « annoncée en Preview » dans le texte et « Preview annoncée » dans le tableau. **Décision Daniel** pour aller plus loin.
- Statut de la découverte dans le tableau : la Preview des agents sous WSL manquait. Ajoutée.
- « n'apparaît nulle part » (agent maison) : la découverte réseau Global Secure Access (Preview) pourrait le voir. Restreint à « reste invisible à Defender ».

## 3. Style et ton

Grille de la section 9 passée. Écarts corrigés :
- Intro de 133 mots, monotone sur cinq phrases, qui se terminait sur une approximation (« Presque tout est en Preview »). Ramenée sous 100 mots, avec un fait vérifiable à la fin.
- « La démonstration la plus parlante » : adjectif d'appréciation. Supprimé.
- « les cases Defender » : anglicisme. Devient « les incidents Defender associés ».
- « Beaucoup de ces agents » : quantité non sourcée. Devient « Une partie de ces agents » (le billet dit « Some of the agents »).
- « Reste un problème plus prosaïque. » : transition de mise en scène. Supprimée.
- « Voici l'état des briques… » : remplacé par une phrase de définition de Microsoft 365 E7, suivie d'une amorce courte du tableau.
- Paragraphe d'avis : trois suites de phrases de même longueur. Rythme retravaillé, phrase courte « Je commencerais donc par l'inventaire. »
- « préversion publique » contre « Preview » ailleurs : terme unifié en « Preview publique ».
- Le « je » apparaît deux fois (protection runtime, avis), aucun « nous ». Un seul ⚠️.

## 4. Évolutions depuis la publication

Sans objet : brouillon daté du jour.

## SEO

### Recommandations GEO appliquées
- **Réécriture 1 (intro)** : le statut GA est nommé (« Seules la découverte et Microsoft Execution Containers sont GA sans réserve »), avec une nuance pour la protection runtime.
- **Réécriture 2 (fiche Agent 365)** : le paragraphe s'ouvre désormais sur la fiche d'un agent local, puis la démonstration. Le compte « cinq onglets » a été écarté, car la vidéo ne garantit pas qu'il n'y en a que cinq.
- **Réécriture 3 (Snowflake)** : phrase-règle en tête de section (« Chaque palier lui retire des droits : écriture permise en Low, lecture seule en Medium, blocage complet en High »).
- **Réécriture 4 (Defender)** : la section commence par la définition de la protection runtime, et la redite du second paragraphe est retirée.
- **Agent 365 défini** (« sa plateforme d'observabilité des agents », billet Ignite), **Microsoft 365 E7 défini** (inclut MDE P2 et ouvre les fonctions premium comme Agent 365, d'après Learn et le billet).

### Écartées
- **Réécriture 5 (plan d'action en liste numérotée)** : la charte interdit de transformer une section d'avis en liste. Le plan reste en prose et suit l'ordre recommandé par Microsoft (Audit puis Block).
- **Trois principes en liste à puces** : ils forment un raisonnement et non une énumération de prérequis. Ils restent en prose.
- **« Cinq onglets »** : nombre non garanti par la source.

### Laissées à Daniel
- E-E-A-T : l'article ne contient aucun retour terrain. Faut-il ajouter une expérience vécue (inventaire Defender sur un tenant, test de la protection runtime en mode Audit) ? Je n'ai rien inventé.

## Corrections appliquées

### Correction N°1 : Technique (intro, statut)
**Avant** : « Defender et Agent 365 inventorient ces agents, Microsoft Execution Containers et Intune les confinent, Entra restreint leur accès selon leur risque. Presque tout est en Preview, et sous licence Agent 365 ou Microsoft 365 E7. »
**Après** : « Defender les découvre pour Agent 365, sa plateforme d'observabilité des agents, Microsoft Execution Containers et Intune les confinent, et Entra restreint leur accès selon leur risque. Seules la découverte et Microsoft Execution Containers sont GA sans réserve. Le reste attend en Preview, souvent derrière une licence Agent 365 ou Microsoft 365 E7. »
**Raison** : statut précis (GEO n°1), Agent 365 défini, rôle exact de Defender (il découvre, Agent 365 affiche). « Rien à voir avec un LLM exécuté sous Ollama » a été retiré pour tenir sous 100 mots, et la distinction reste portée par la première phrase.

### Correction N°2 : Source (date de la GA de la découverte)
**Avant** : « est GA depuis Ignite 2026 sur Windows et macOS gérés »
**Après** : « est GA sur Windows et macOS gérés »
**Raison** : le What's new de Defender place la GA en octobre 2026, avant Ignite.

### Correction N°3 : Style et GEO (fiche Agent 365)
**Avant** : « La démonstration ouvre la fiche de Claude Code… « Security » explique la montée en High et rattache les cases Defender. »
**Après** : « La fiche d'un agent local dans Agent 365 se lit onglet par onglet, et la démonstration l'ouvre sur Claude Code… « Security » explique le niveau de risque et rattache les incidents Defender associés. »
**Raison** : bloc extractible (GEO n°2), anglicisme supprimé. « Defender alimente cette liste », redondant avec l'intro, a été supprimé.

### Correction N°4 : Technique (Claude Code et MXC)
**Avant** : « Claude Code, vedette de l'inventaire, ne figure pas dans cette première liste. »
**Après** : « Claude Code, vedette de l'inventaire, n'y figure pas, et sa prise en charge de MXC n'est qu'annoncée. »
**Raison** : le blog Windows du 7 octobre (déjà en Sources) range Claude Code parmi les agents qui vont prendre en charge MXC. Cette précision éclaire l'onglet Access de la démo.

### Correction N°5 : Style (terminologie)
**Avant** : « (en préversion publique) » **Après** : « (en Preview publique) »
**Raison** : un même terme technique dans tout l'article.

### Correction N°6 : Style et GEO (Snowflake)
**Avant** : « La démonstration la plus parlante se déroule dans Claude Desktop, l'application de bureau d'Anthropic, à ne pas confondre avec […], où Claude n'est qu'un modèle. »
**Après** : « Dans Claude Desktop, l'application de bureau d'Anthropic (à ne pas confondre avec […], où Claude n'est qu'un modèle), la démonstration fait passer un même agent du risque Low au risque High. Chaque palier lui retire des droits : écriture permise en Low, lecture seule en Medium, blocage complet en High. »
**Raison** : adjectif d'appréciation supprimé, règle citable placée en tête (GEO n°3).

### Correction N°7 : Source (DLP Purview)
**Avant** : « … et les extensions VS Code est en Preview » / tableau « Preview »
**Après** : « … est annoncée en Preview » / tableau « Preview annoncée »
**Raison** : le billet dit « now in preview », mais le Message Center (MC1558037) fixe le début de la Preview publique à fin janvier 2027.

### Correction N°8 : Style, GEO et technique (enquête Defender)
**Avant** : « L'incident arrive dans les cases Defender. […] Les trois premières alertes viennent de Purview Insider Risk Management […] Le blocage en temps réel vient de la protection runtime de Defender, qui… Le billet d'Ignite la déclare GA sur Windows. […] Elle signale un défaut connu… »
**Après** : « La protection runtime de Defender inspecte la boucle de l'agent et arrête une injection de prompt avant l'action, en mode Audit ou Block, réglable depuis le portail Defender ou Intune. L'incident remonte ensuite dans le portail Defender, avec son graphe d'attaque. Dans la démonstration, les trois premières alertes relèvent du risque interne détecté par Purview, les suivantes des injections de prompt. » puis « Le billet d'Ignite déclare la protection runtime GA sur Windows. La page Learn […] porte encore la mention Preview, comme la matrice de prise en charge, et signale un défaut connu : […]. Tant que Learn n'a pas basculé, je la traite comme une Preview. »
**Raison** : réponse directe en tête de section (GEO n°4), fidélité à la vidéo (« insider risk by Microsoft Purview »), position tranchée sur le statut, sujet de « Elle signale » clarifié.

### Correction N°9 : Technique et GEO (tableau)
**Avant** : « Voici l'état des briques qui sécurisent les agents IA locaux en décembre 2026. » ; découverte « GA (extensions VS Code sur macOS en Preview) » ; MXC « Inclus dans Windows 11 (à confirmer) » ; runtime « GA sur Windows (billet Ignite), Preview (Learn) » ; « Non précisé »
**Après** : « Microsoft 365 E7 inclut Defender for Endpoint P2 et ouvre, comme une licence Agent 365, les fonctions premium de gouvernance et de sécurité des agents. Voici l'état de chaque brique en décembre 2026. » ; « GA (extensions VS Code sur macOS et agents sous WSL en Preview) » ; « Disponible dans Windows 11, éditions et licence à confirmer » ; « GA sur Windows selon le billet Ignite, Preview selon Learn » ; « Non précisée »
**Raison** : définition de E7 tirée des sources citées, Preview WSL dans la matrice, la vidéo dit « available in Windows 11 », accord grammatical.

### Correction N°10 : Technique et style (avis)
**Avant** : « En production, trois seulement sont GA : la découverte, MXC et, selon la source consultée, la protection runtime. […] Microsoft promet de mettre les agents locaux « under the identity, policy, security, and response capabilities that you already use ». Les capacités que vous possédez déjà, si votre contrat s'arrête à E5, se limitent à l'inventaire et à la protection runtime. Un agent maison, ou absent de la matrice de prise en charge, n'apparaît nulle part. Je commencerais donc par là, puisque Defender for Endpoint P2 suffit. »
**Après** : « En production, deux seulement sont GA sans réserve, la découverte et MXC, et le statut de la protection runtime dépend de la page consultée. Le scénario Snowflake tourne entièrement en Preview. Il repose sur un risque dynamique réservé à Agent 365 et Microsoft 365 E7. Microsoft promet de ranger les agents locaux pris en charge sous les outils d'identité, de stratégie, de sécurité et de réponse « que vous utilisez déjà ». Avec un contrat E5, ces outils se limitent, d'après les licences documentées, à l'inventaire et à la protection runtime. Un agent maison, ou absent de la matrice de prise en charge, reste invisible à Defender. Je commencerais donc par l'inventaire. Defender for Endpoint P2 suffit à l'ouvrir, et il dira si […] tournent sur vos postes, sous quels comptes. Puis la protection runtime en mode Audit sur un groupe pilote, avant tout blocage. »
**Raison** : cohérence avec la correction N°8, « supported » rétabli dans la citation (traduite), portée exacte (Defender), « là » ambigu remplacé, rythme corrigé.

### Correction N°11 : Technique (RGPD)
**Avant** : « Le numéro de sécurité sociale de la démonstration finirait conservé dans une alerte. […] que Microsoft ne précise pas. »
**Après** : « Le numéro de sécurité sociale de la démonstration pourrait ainsi se retrouver dans une alerte, conservée selon la politique de rétention de Defender XDR. […] que la documentation ne précise pas. »
**Raison** : Learn dit que le contenu capturé « peut » apparaître dans les alertes, avec la rétention de Defender XDR. L'absence de mention EU Data Boundary vaut pour les pages consultées, pas pour tout Microsoft.

### Correction N°12 : Style (section 1)
**Avant** : « Reste un problème plus prosaïque. Beaucoup de ces agents sont arrivés par… »
**Après** : « Une partie de ces agents est arrivée par… »
**Raison** : formule de mise en scène retirée, quantité non sourcée remplacée par la formulation du billet (« Some of the agents »).

### Correction N°13 : Style (accès conditionnel, longueur)
**Avant** : « Au niveau Medium, la règle de la démonstration limite l'agent à la lecture sur un ensemble de destinations, d'actions et de catégories d'applications. Au niveau High, tout est bloqué. »
**Après** : « Dans la démonstration, la règle Medium le limite à la lecture sur des destinations, actions et catégories d'applications définies, et la règle High bloque tout. »
**Raison** : resserrement pour passer sous 1 500 mots, sans perte d'information.

Récapitulatif : 13 corrections, dont 6 techniques, 2 de source et 5 de style ou GEO. Plusieurs corrections relèvent de deux catégories.

## Décisions pour Daniel

1. **DLP Purview pour agents locaux** : ajouter MC1558037 en Sources (sans lien, URL Microsoft non vérifiée) et écrire « Preview publique à partir de fin janvier 2027, GA visée au printemps 2027 » ? Pour l'instant, le texte dit « annoncée en Preview ».
2. **Licence de l'accès conditionnel pour agents** : ajouter la page Learn `entra/identity/conditional-access/agent-id` en Sources et remplir la cellule par « Microsoft 365 E7, ou Agent 365 avec Entra ID P1 ou Microsoft 365 E3 » ? « Prérequis Entra à confirmer » est conservé en attendant.
3. **Protection runtime** : l'article prend position (« je la traite comme une Preview »). Gardez-vous cette position ?
4. **Citation de clôture** : version traduite appliquée. Préférez-vous l'anglais d'origine (12 mots, avec « supported ») ?
5. **Retour terrain (E-E-A-T)** : ajouter une expérience vécue sur l'inventaire ou la protection runtime ?

## Ce que je n'ai PAS pu vérifier

- La vidéo elle-même (YouTube ne rend que son titre à WebFetch). Le contrôle repose sur la transcription horodatée fournie dans `sources.md`.
- La licence de l'identité Entra Agent ID automatique pour les agents locaux, de l'Agent containment Intune et de MXC (éditions de Windows 11).
- La couverture EU Data Boundary des preuves de prompt.
- L'URL officielle Microsoft de MC1558037 (lu via le miroir mc.merill.net).
- La raison pour laquelle le billet Ignite (MAJ 2 déc.) annonce la GA de la protection runtime alors que Learn n'a pas suivi.
- Bannière `article-defender3.png` et hero : hors périmètre (illustrateur).
