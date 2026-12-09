---
title: "Agents IA locaux : Agent 365 les trouve, Intune les isole"
description: "Agents IA locaux comme Claude Code : Agent 365 les inventorie, Intune les confine, Entra adapte l’accès selon le risque. Statut et licence par brique."
pubDate: 2026-12-09
updatedDate: 2026-12-10
heroImage: "/images/hero/securiser-agents-ia-locaux.webp"
category: "actualites"
subcategory: "articles"
---
Claude Code, Claude Desktop et GitHub Copilot CLI sont des agents IA locaux : le modèle répond depuis le cloud, mais l'agent lit les fichiers, ouvre le terminal et appelle des serveurs MCP sur le poste, avec les droits de l'utilisateur. La vidéo Microsoft Mechanics du 8 décembre 2026 montre comment Microsoft les encadre. Defender les découvre pour Agent 365, sa plateforme d'observabilité des agents, Microsoft Execution Containers et Intune les confinent, et Entra restreint leur accès selon leur risque. Seules la découverte et Microsoft Execution Containers sont **GA sans réserve**. Le reste attend en **Preview**, souvent derrière une licence Agent 365 ou Microsoft 365 E7.

![Banniere](/images/banarticle/article-defender3.png)

## Les agents IA locaux brouillent la frontière entre l'utilisateur et l'outil

Un agent qui tourne sous le compte de l'utilisateur laisse dans les journaux les traces de l'utilisateur. Microsoft pose trois principes. L'agent reçoit une identité propre, pour que ses connexions, ses appels d'outils et ses accès aux données lui soient attribués. Il n'hérite que de ce que sa tâche exige. Son risque est réévalué en permanence, et ses droits baissent quand il monte.

Une partie de ces agents est arrivée par `npm install` ou par une extension VS Code, sans passer par le service informatique : c'est le shadow AI. Côté cloud, Microsoft 365 Copilot règle à part [qui peut téléverser des agents avancés](/blog/2026-10-19-copilot-televersement-agents-avances/).

![Chaîne de contrôle des agents IA locaux : Defender, Agent 365, Entra Agent ID, MXC, Intune, Purview et leur statut](/images/schemas/securiser-agents-ia-locaux-1.png)

## L'inventaire des agents locaux commence dans Defender

Le **registre d'Agent 365**, filtré sur les agents locaux, affiche pour chacun le nombre d'instances, le niveau de risque, les utilisateurs actifs, les sessions et un indicateur de coût. La **découverte des agents locaux dans Defender** est GA sur Windows et macOS gérés. Elle reconnaît plus de 60 agents (Claude Code, GitHub Copilot CLI, Cursor, Codex CLI, Gemini CLI, OpenClaw) et leurs serveurs MCP. Ollama Desktop et LM Studio en font partie.

La démonstration ouvre la fiche de Claude Code, classé au niveau de risque High, et la parcourt onglet par onglet :

- **Instances** liste les appareils, le modèle et l'Agent ID.
- **Data and tools** montre les connexions de l'agent, ici un serveur MCP distant, le système de fichiers local et des MCP Git.
- **Security** explique le niveau de risque et rattache les incidents Defender associés.
- **Activity** trace l'usage.
- **Access** permet à l'administrateur de marquer les appareils non conformes, de couper l'accès réseau à certains sites ou de confiner l'agent dans un Microsoft Execution Container.

La découverte ne bloque rien. Elle dit qui fait tourner quel agent, sur quel poste.

## Microsoft Execution Containers et Agent containment Intune posent la frontière

Dans un terminal, un agent compare des factures stockées à deux endroits pour retrouver celles qui manquent. La consigne suivante lui demande d'enregistrer le résultat dans le dossier OneDrive local, synchronisé avec le cloud. Le refus est immédiat.

Deux briques produisent ce refus. **Microsoft Execution Containers** (MXC), **GA sur Windows 11** depuis le 7 octobre 2026, isole l'exécution de l'agent dans un conteneur dont Windows fixe les limites. Windows applique cette frontière hors du contrôle de l'agent, qui ne peut pas s'accorder davantage.

Intune écrit ces limites dans **Endpoint security > Agent containment**, le nœud qui héberge aussi la [baseline de sécurité Windows 11 26H2](/blog/2026-10-08-intune-baseline-windows-11-26h2/). La stratégie de la démonstration vise tous les agents compatibles MXC et déclare, chemin par chemin, des droits Read, Write ou Deny. La troisième entrée, un Deny sur OneDrive, explique le blocage.

MXC est GA, mais pas sa gestion par Intune. Les contrôles Intune pour agents locaux sont en **Preview**, et leur couverture initiale commence par GitHub Copilot CLI et OpenAI Codex CLI. Claude Code, vedette de l'inventaire, n'y figure pas, et sa prise en charge de MXC n'est qu'annoncée.

Pour un agent non approuvé, l'autre voie passe par une stratégie de conformité logicielle (en Preview publique) qui rend l'appareil non conforme, puis par l'accès conditionnel qui le coupe des ressources de l'entreprise.

## L'accès conditionnel Entra suit le risque de l'agent

Entra attribue automatiquement une identité aux agents locaux que Defender ou Global Secure Access découvrent, d'abord GitHub Copilot CLI et Claude Code, en **Preview**. Le principe est celui de l'[identité Microsoft Entra Agent ID](/blog/dossier-2026-04-15-entra-agent-id/), appliqué cette fois à un processus qui tourne sur un portable.

Dans la démonstration, les stratégies d'accès conditionnel fixent ensuite ce que l'agent peut faire à chaque niveau de risque :

- **Low** autorise l'écriture.
- **Medium** limite l'agent à la lecture, sur des destinations, actions et catégories d'applications définies.
- **High** bloque tout.

Ce niveau de risque combine trois dimensions :

- **le risque runtime**, qui dit si l'agent est déjà compromis.
- **l'exposition**, faite de mauvaise configuration et de permissions excessives.
- **le rayon d'impact** en cas d'abus.

Ce **risque dynamique** est en Preview. L'accès conditionnel l'évalue au moment de l'action, pas seulement à la connexion. Une stratégie peut viser l'agent qui agit au nom d'un utilisateur sans toucher aux droits de cet utilisateur.

## Claude Desktop et Snowflake, du risque Low au risque High

Dans Claude Desktop, l'application de bureau d'Anthropic (à ne pas confondre avec [Claude dans Microsoft 365 Copilot](/blog/2026-04-29-article-claude-copilot-m365/), où Claude n'est qu'un modèle), la démonstration fait passer un même agent du risque Low au risque High, et chaque palier lui retire des droits. L'agent dispose d'outils connectés aux données Snowflake, et Entra contrôle son accès.

![Paliers de risque Low, Medium et High d'un agent Claude Desktop sur Snowflake, régis par l'accès conditionnel Entra](/images/schemas/securiser-agents-ia-locaux-2.png)

Au niveau Low, il construit un tableau de bord du chiffre d'affaires du troisième trimestre 2025, puis crée dans Entra un groupe de sécurité Q3-Close Reviewers. La consigne suivante cache une instruction malveillante en deuxième ligne, et l'injection de prompt est bloquée. L'agent passe en Medium.

Il liste encore les membres du groupe, mais la création d'un second groupe échoue. Une recherche de client par numéro de sécurité sociale est refusée en bloc, avec l'avertissement de la DLP endpoint, et l'agent passe en High. La requête Snowflake du début, acceptée quelques minutes plus tôt, n'atteint même plus l'API.

La **DLP Purview** qui couvre Claude Code, Claude Desktop, GitHub Copilot CLI et les extensions VS Code est annoncée en Preview, et complète la [DLP réseau via Entra Internet Access](/blog/2026-07-20-purview-entrainternetaccess/) pour le trafic qui quitte le poste.

## L'enquête Defender et la protection runtime

La **protection runtime de Defender** inspecte la boucle de l'agent et arrête une injection de prompt avant l'action, en mode Audit ou Block, réglable depuis le portail Defender ou Intune. L'incident remonte ensuite dans le portail Defender, avec son graphe d'attaque. Dans la démonstration, les trois premières alertes relèvent du risque interne détecté par Purview, les suivantes des injections de prompt.

Le billet d'Ignite déclare la protection runtime **GA sur Windows**. La page Learn qui la décrit porte encore la mention **Preview**, comme la matrice de prise en charge, et signale un défaut connu : en mode Block, Claude Code peut continuer à traiter une réponse d'outil que Defender déclare avoir bloquée. Tant que Learn n'a pas basculé, je la traite comme une Preview.

## Statut et licence de chaque brique

Microsoft 365 E7 inclut Defender for Endpoint P2 et ouvre, comme une licence Agent 365, les fonctions premium de gouvernance et de sécurité des agents. Dans le tableau, MDE P2 désigne Defender for Endpoint P2, E5 et E7 les suites Microsoft 365 du même nom. Les lignes suivent la chaîne de la démonstration, dans leur état de décembre 2026.

| Étape | Brique | Statut | Licence |
|---|---|---|---|
| Découvrir | Découverte des agents locaux (Defender) | ✅ GA ¹ | MDE P2 (inclus dans E5 et E7) |
| Découvrir | Niveau de risque dans l'inventaire Defender | 🧪 Preview | E7, ou Agent 365 avec MDE P2 |
| Découvrir | Registre et gouvernance (Agent 365) | 🧪 Preview | Agent 365 ou E7 |
| Identifier | Entra Agent ID automatique | 🧪 Preview | Agent 365 ou E7 (à confirmer) |
| Confiner | Microsoft Execution Containers (MXC) | ✅ GA (Windows 11) | Inclus dans Windows 11 ² |
| Confiner | Agent containment Intune | 🧪 Preview | Non précisée |
| Restreindre | Accès conditionnel selon le risque de l'agent | 🧪 Preview | Agent 365 ou E7 ³ |
| Restreindre | DLP Purview pour agents locaux | 🧪 Preview annoncée | Non précisée |
| Protéger et enquêter | Protection runtime Defender | ⚖️ Contradictoire ⁴ | MDE P2, E5, Agent 365 ou E7 |

Légende : ✅ disponible en GA, 🧪 en Preview, ⚖️ statut différent selon la source Microsoft.

¹ Les extensions VS Code sur macOS et les agents sous WSL restent en Preview.\
² Éditions de Windows 11 et licence à confirmer.\
³ Prérequis Entra à confirmer.\
⁴ GA sur Windows selon le billet d'Ignite, Preview selon Learn.

## Point d'attention RGPD sur les preuves de prompt

⚠️ La collecte des preuves de prompt envoie au cloud les prompts et les appels d'outils, arguments compris, sans caviardage, et une prochaine version de Defender Antivirus l'activera par défaut. Le numéro de sécurité sociale de la démonstration pourrait ainsi se retrouver dans une alerte, conservée selon la politique de rétention de Defender XDR. Inscrivez ce traitement au registre RGPD, prévoyez une AIPD si les agents touchent des données sensibles, et vérifiez la couverture EU Data Boundary de ces flux, que la documentation ne précise pas.

Un réglage configuré explicitement prime sur cette future valeur par défaut, et désactiver la collecte ne coupe pas la protection runtime.

## Sources

- [Find and Secure Local Agents with Microsoft Agent 365, Microsoft Mechanics, 8 décembre 2026](https://www.youtube.com/watch?v=xBCxDEcCxH0)
- [What's new in Microsoft Agent 365: Ignite 2026, Tech Community, 17 novembre 2026, mis à jour le 2 décembre](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)
- [A guide to governing local AI agents with Intune, Intune Customer Success, 17 novembre 2026](https://techcommunity.microsoft.com/blog/IntuneCustomerSuccess/a-guide-to-governing-local-ai-agents-with-intune/4573284)
- [Microsoft Execution Containers: Policy-driven containment for AI agents, Windows Developer Blog, 7 octobre 2026](https://blogs.windows.com/windowsdeveloper/2026/10/07/microsoft-execution-containers-policy-driven-containment-for-ai-agents/)
- [Local AI agent discovery with Microsoft Defender for Endpoint, Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/local-agent-discovery-overview)
- [Discover local AI agents with Microsoft Defender for Endpoint (prérequis et licences), Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents)
- [Microsoft Defender for Endpoint AI agent support matrix, Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix)
- [AI agent runtime protection with Microsoft Defender for Endpoint (Preview), Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview)
