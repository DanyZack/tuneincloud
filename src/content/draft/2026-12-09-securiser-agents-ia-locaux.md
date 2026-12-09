---
title: "Agents IA locaux : Agent 365 les trouve, Intune les isole"
description: "Agents IA locaux comme Claude Code : Agent 365 les inventorie, Intune les confine, Entra adapte l’accès selon le risque. Statut et licence par brique."
pubDate: 2026-12-09
heroImage: "/images/hero/securiser-agents-ia-locaux.webp"
category: "actualites"
subcategory: "articles"
---
Claude Code, Claude Desktop et GitHub Copilot CLI sont des agents IA locaux : le modèle répond depuis le cloud, mais l'agent lit les fichiers, ouvre le terminal et appelle des serveurs MCP sur le poste, avec les droits de l'utilisateur. La vidéo Microsoft Mechanics du 8 décembre 2026 montre comment Microsoft les encadre. Defender les découvre pour Agent 365, sa plateforme d'observabilité des agents, Microsoft Execution Containers et Intune les confinent, et Entra restreint leur accès selon leur risque. Seules la découverte et Microsoft Execution Containers sont GA sans réserve. Le reste attend en Preview, souvent derrière une licence Agent 365 ou Microsoft 365 E7.

![Banniere](/images/banarticle/article-defender3.png)

## Les agents IA locaux brouillent la frontière entre l'utilisateur et l'outil

Un agent qui tourne sous le compte de l'utilisateur laisse dans les journaux les traces de l'utilisateur. Microsoft pose trois principes. L'agent reçoit une identité propre, pour que ses connexions, ses appels d'outils et ses accès aux données lui soient attribués. Il n'hérite que de ce que sa tâche exige. Son risque est réévalué en permanence, et ses droits baissent quand il monte.

Une partie de ces agents est arrivée par `npm install` ou par une extension VS Code, sans passer par le service informatique : c'est le shadow AI.

## L'inventaire des agents locaux commence dans Defender

Le registre d'Agent 365, filtré sur les agents locaux, affiche pour chacun le nombre d'instances, le niveau de risque, les utilisateurs actifs, les sessions et un indicateur de coût. La découverte des agents locaux dans Defender est GA sur Windows et macOS gérés. Elle reconnaît plus de 60 agents (Claude Code, GitHub Copilot CLI, Cursor, Codex CLI, Gemini CLI, OpenClaw) et leurs serveurs MCP. Ollama Desktop et LM Studio en font partie.

La fiche d'un agent local dans Agent 365 se lit onglet par onglet, et la démonstration l'ouvre sur Claude Code, classé au niveau de risque High. « Instances » liste les appareils, le modèle et l'Agent ID. « Data and tools » montre ses connexions, ici un serveur MCP distant, le système de fichiers local et des MCP Git. « Security » explique le niveau de risque et rattache les incidents Defender associés. « Activity » trace l'usage. Dans l'onglet **Access**, l'administrateur marque les appareils non conformes, coupe l'accès réseau à certains sites, ou confine l'agent dans un Microsoft Execution Container.

La découverte ne bloque rien. Elle dit qui fait tourner quel agent, sur quel poste.

## Microsoft Execution Containers et Agent containment Intune posent la frontière

Dans un terminal, un agent compare des factures stockées à deux endroits pour retrouver celles qui manquent. La consigne suivante lui demande d'enregistrer le résultat dans le dossier OneDrive local, synchronisé avec le cloud. Le refus est immédiat.

Deux briques produisent ce refus. Microsoft Execution Containers (MXC), GA sur Windows 11 depuis le 7 octobre 2026, isole l'exécution de l'agent dans un conteneur dont Windows fixe les limites. Intune écrit ces limites dans **Endpoint security > Agent containment**. Le même nœud héberge la [baseline de sécurité Windows 11 26H2](/blog/2026-10-08-intune-baseline-windows-11-26h2/). La stratégie de la démonstration vise tous les agents compatibles MXC et déclare, chemin par chemin, des droits Read, Write ou Deny. La troisième entrée, un Deny sur OneDrive, explique le blocage. Windows applique cette frontière hors du contrôle de l'agent, qui ne peut pas s'accorder davantage.

MXC est GA, mais pas sa gestion par Intune. Les contrôles Intune pour agents locaux sont en Preview, et leur couverture initiale commence par GitHub Copilot CLI et OpenAI Codex CLI. Claude Code, vedette de l'inventaire, n'y figure pas, et sa prise en charge de MXC n'est qu'annoncée. Pour un agent non approuvé, l'autre voie passe par une stratégie de conformité logicielle (en Preview publique) qui rend l'appareil non conforme, puis par l'accès conditionnel qui le coupe des ressources de l'entreprise.

## L'accès conditionnel Entra suit le risque de l'agent

Entra attribue automatiquement une identité aux agents locaux que Defender ou Global Secure Access découvrent, d'abord GitHub Copilot CLI et Claude Code (Preview). Le principe est celui de l'[identité Microsoft Entra Agent ID](/blog/dossier-2026-04-15-entra-agent-id/), appliqué cette fois à un processus qui tourne sur un portable.

Les stratégies d'accès conditionnel fixent ensuite ce que l'agent peut faire à chaque niveau. Dans la démonstration, la règle Medium le limite à la lecture sur des destinations, actions et catégories d'applications définies, et la règle High bloque tout. Le niveau Low, Medium ou High combine trois dimensions : le risque runtime (l'agent est-il déjà compromis), l'exposition (mauvaise configuration, permissions excessives) et le rayon d'impact en cas d'abus. Ce risque dynamique est en Preview. L'accès conditionnel l'évalue au moment de l'action, pas seulement à la connexion, et une stratégie peut viser l'agent qui agit au nom d'un utilisateur sans toucher aux droits de cet utilisateur.

## Claude Desktop et Snowflake, du risque Low au risque High

Dans Claude Desktop, l'application de bureau d'Anthropic (à ne pas confondre avec [Claude dans Microsoft 365 Copilot](/blog/2026-04-29-article-claude-copilot-m365/), où Claude n'est qu'un modèle), la démonstration fait passer un même agent du risque Low au risque High. Chaque palier lui retire des droits : écriture permise en Low, lecture seule en Medium, blocage complet en High. L'agent dispose d'outils connectés aux données Snowflake, et Entra contrôle son accès.

Au niveau Low, il construit un tableau de bord du chiffre d'affaires du troisième trimestre 2025, puis crée dans Entra un groupe de sécurité Q3-Close Reviewers. La consigne suivante cache une instruction malveillante en deuxième ligne, et l'injection de prompt est bloquée. L'agent passe en Medium. Il liste encore les membres du groupe, mais la création d'un second groupe échoue. Une recherche de client par numéro de sécurité sociale est refusée en bloc, avec l'avertissement de la DLP endpoint, et l'agent passe en High. La requête Snowflake du début, acceptée quelques minutes plus tôt, n'atteint même plus l'API.

La DLP Purview qui couvre Claude Code, Claude Desktop, GitHub Copilot CLI et les extensions VS Code est annoncée en Preview, et complète la [DLP réseau via Entra Internet Access](/blog/2026-07-20-purview-entrainternetaccess/) pour le trafic qui quitte le poste.

## L'enquête Defender et la protection runtime

La protection runtime de Defender inspecte la boucle de l'agent et arrête une injection de prompt avant l'action, en mode Audit ou Block, réglable depuis le portail Defender ou Intune. L'incident remonte ensuite dans le portail Defender, avec son graphe d'attaque. Dans la démonstration, les trois premières alertes relèvent du risque interne détecté par Purview, les suivantes des injections de prompt.

Le billet d'Ignite déclare la protection runtime GA sur Windows. La page Learn qui la décrit porte encore la mention Preview, comme la matrice de prise en charge, et signale un défaut connu : en mode Block, Claude Code peut continuer à traiter une réponse d'outil que Defender déclare avoir bloquée. Tant que Learn n'a pas basculé, je la traite comme une Preview.

## Statut et licence de chaque brique

Microsoft 365 E7 inclut Defender for Endpoint P2 et ouvre, comme une licence Agent 365, les fonctions premium de gouvernance et de sécurité des agents. Voici l'état de chaque brique en décembre 2026.

| Brique | Ce qu'elle fait | Statut | Licence |
|---|---|---|---|
| Découverte des agents locaux (Defender) | Plus de 60 agents et leurs serveurs MCP, Windows et macOS | GA (extensions VS Code sur macOS et agents sous WSL en Preview) | Defender for Endpoint P2 (inclus dans Microsoft 365 E5 et E7) |
| Niveau de risque dans l'inventaire Defender | Risque, indicateurs, recommandations | Preview (risque dynamique) | Microsoft 365 E7, ou Agent 365 avec Defender for Endpoint P2 |
| Registre et gouvernance des agents locaux (Agent 365) | Fiches, onglets, actions Access | Preview | Agent 365 ou Microsoft 365 E7 |
| Entra Agent ID automatique | Identité propre de l'agent | Preview | Agent 365 ou Microsoft 365 E7 (à confirmer) |
| Microsoft Execution Containers | Isolement de l'exécution | GA sur Windows 11 | Disponible dans Windows 11, éditions et licence à confirmer |
| Agent containment Intune | Chemins Read, Write, Deny | Preview | Non précisée par Microsoft |
| Accès conditionnel selon le risque de l'agent | Droits réduits puis coupés à l'action | Preview | Agent 365 ou Microsoft 365 E7 (prérequis Entra à confirmer) |
| DLP Purview pour agents locaux | Détection et blocage des données sensibles | Preview annoncée | Non précisée par Microsoft |
| Protection runtime Defender | Blocage des injections, Audit ou Block | GA sur Windows selon le billet Ignite, Preview selon Learn | Defender for Endpoint P2, Microsoft 365 E5, Agent 365 ou Microsoft 365 E7 |

## Mon avis : inventorier avant de bloquer

La vidéo enchaîne six briques sans couture. En production, deux seulement sont GA sans réserve, la découverte et MXC, et le statut de la protection runtime dépend de la page consultée. Le scénario Snowflake tourne entièrement en Preview. Il repose sur un risque dynamique réservé à Agent 365 et Microsoft 365 E7. Microsoft promet de ranger les agents locaux pris en charge sous les outils d'identité, de stratégie, de sécurité et de réponse « que vous utilisez déjà ». Avec un contrat E5, ces outils se limitent, d'après les licences documentées, à l'inventaire et à la protection runtime. Un agent maison, ou absent de la matrice de prise en charge, reste invisible à Defender.

Je commencerais donc par l'inventaire. Defender for Endpoint P2 suffit à l'ouvrir, et il dira si Claude Code ou GitHub Copilot CLI tournent sur vos postes, sous quels comptes. Puis la protection runtime en mode Audit sur un groupe pilote, avant tout blocage. Les règles de [qui peut téléverser des agents dans Copilot](/blog/2026-10-19-copilot-televersement-agents-avances/) traitent le versant cloud de la même question.

⚠️ La collecte des preuves de prompt envoie au cloud les prompts et les appels d'outils, arguments compris, sans caviardage, et une prochaine version de Defender Antivirus l'activera par défaut. Le numéro de sécurité sociale de la démonstration pourrait ainsi se retrouver dans une alerte, conservée selon la politique de rétention de Defender XDR. Inscrivez ce traitement au registre RGPD, prévoyez une AIPD si les agents touchent des données sensibles, et vérifiez la couverture EU Data Boundary de ces flux, que la documentation ne précise pas.

## Sources

- [Find and Secure Local Agents with Microsoft Agent 365, Microsoft Mechanics, 8 décembre 2026](https://www.youtube.com/watch?v=xBCxDEcCxH0)
- [What's new in Microsoft Agent 365: Ignite 2026, Tech Community, 17 novembre 2026, mis à jour le 2 décembre](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)
- [A guide to governing local AI agents with Intune, Intune Customer Success, 17 novembre 2026](https://techcommunity.microsoft.com/blog/IntuneCustomerSuccess/a-guide-to-governing-local-ai-agents-with-intune/4573284)
- [Microsoft Execution Containers: Policy-driven containment for AI agents, Windows Developer Blog, 7 octobre 2026](https://blogs.windows.com/windowsdeveloper/2026/10/07/microsoft-execution-containers-policy-driven-containment-for-ai-agents/)
- [Local AI agent discovery with Microsoft Defender for Endpoint, Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/local-agent-discovery-overview)
- [Discover local AI agents with Microsoft Defender for Endpoint (prérequis et licences), Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/discover-local-ai-agents)
- [Microsoft Defender for Endpoint AI agent support matrix, Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix)
- [AI agent runtime protection with Microsoft Defender for Endpoint (Preview), Microsoft Learn](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview)
