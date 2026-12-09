# Sources de l'article « sécuriser les agents IA locaux »

## Source principale : vidéo Microsoft Mechanics

- Titre : « Find and Secure Local Agents with Microsoft Agent 365 » (Microsoft Mechanics, Jeremy Chapman, Microsoft 365 Director)
- URL : https://www.youtube.com/watch?v=xBCxDEcCxH0
- Publiée le 2026-12-08, durée 10:38. Lien associé : https://aka.ms/SecureLocalAgents (redirige vers le billet Ignite 2026 ci-dessous)

### Chapitres
00:00 Run local AI agents on managed devices
00:20 Govern local agents like cloud agents
01:35 Inventory every local agent in Agent 365
02:12 Drill into instances, MCP tools, and risk
03:05 Block, restrict, or contain an agent
03:26 Isolate agents with Microsoft Execution Containers
04:09 Set read, write, deny paths in Intune
05:13 Scope agent access with Entra Conditional Access
05:57 How agent risk levels are scored
06:46 Claude Desktop access to Snowflake via Entra
07:18 Watch permissions tighten from low to high risk
09:07 Investigate agent incidents in Microsoft Defender
10:04 Enable local agents and stay in control

### Transcription (sous-titres anglais officiels, horodatés)
[0:02] Running AI agents locally can be a major advantage.
[0:05] Unlike cloud-hosted agents, they operate on the device where you work with access to the local files, tools, and resources needed to get what you need done.
[0:15] Data can remain on the device itself or within your organization's network boundary. The challenge isn't that local agents run on endpoints.
[0:22] It's making sure that they don't become a security blind spot.
[0:25] They should be as visible and as governable as cloud-hosted agents, which means, first, separating agent activity from human owner activity.
[0:35] The agent needs its own identity, so its sign-ins, tool calls, data access, and actions can be attributed to the agent rather than looking like the user's activity.
[0:46] And where possible, you want to isolate its execution from the user's environment. Second, applying boundaries around what the agent can do.
[0:55] A local agent shouldn't automatically inherit everything its owner can access.
[0:59] Give it only the permissions, tools, apps, files, and resources it needs for the task, and add stronger controls for higher-impact actions.
[1:10] And third, continuously assessing and adapting to agent risk, bringing together signals about the agent's behavior,
[1:17] exposure, and potential blast radius so you can investigate suspicious activity and reduce access or contain the agent when needed.
[1:27] Microsoft's observability platform, Agent 365, alongside Microsoft Security stack, provides the foundation for this approach.
[1:35] Everything starts with visibility, where Agent 365 provides a full inventory of all agents operating in your environment, including those running locally on managed devices.
[1:46] I'll filter this list to see my local agents, then I'll sort them by name.
[1:51] Microsoft Defender has discovered these agents, and it presents their information here so that you can see how many instances
[1:58] are running for each agent, their risk levels, active users, and session counts, as well as applicable cost value metrics.
[2:07] This inventory is the starting point for separating the agent from the person using it.
[2:12] In fact, I'll click into this one for Claude Code with a high risk level.
[2:16] And over in the Instances tab, I can see all of the managed devices that this one is running on.
[2:22] Then drilling into any one of those displays the model it runs on, its agent ID, and device details.
[2:29] Moving to the Data and tools tab shows what this agent is connected to.
[2:34] In this case, the content remote MCP server, local file system, and Git MCPs for Hybrid Intelligence.
[2:42] Then if I move over into the Security tab, we can see more details about the agent's dynamic risk, why it's been elevated to High, along with related cases from Microsoft Defender.
[2:53] And moving back into the parent level for this agent, if I go into the Activity tab, we can see usage trends along with Traffic sources
[3:01] that the agent has accessed for both remote and local content.
[3:05] Moving back up and into the Access tab, as an Agent 365 admin, I can block or restrict the agent
[3:12] by marking their devices as non-compliant, limiting the agent's network access for specific sites, or by isolating the agent to run only
[3:21] within a Microsoft Execution Container locally on the managed device.
[3:26] Now, if you're new to Microsoft Execution Containers, these are available in Windows 11 to isolate local agents from the operations they perform.
[3:35] For example, here I'm in Terminal, and this agent is comparing invoices between two different locations to try to find missing invoices.
[3:43] Now, exposing this information to unintended parties would violate company procurement policy.
[3:49] So if I run a prompt here to save the missing invoices to my local OneDrive, which is synced to the cloud, you'll see that it's immediately blocked based on my company's IT policies.
[3:59] All of this was enabled by Microsoft Execution Containers together with Intune policies, and those can be set to enforce boundaries for where the agent can operate.
[4:09] So, to create those, you're going to start in Intune, and you can find them in Endpoint security under Agent containment.
[4:17] And I've already created a policy, and you can see that it's running on managed Windows devices. So I'll edit this policy to highlight a few options.
[4:26] Now, it's scoped to all MXC-capable agents to allow container use and enforce containment boundaries in order to restrict execution paths for local agents.
[4:38] In fact, if I move into the containment policy, you'll see that I have one already configured.
[4:42] And if I look inside that policy, this is where I can explicitly define Read and Write access, as well as Deny operations in specified paths.
[4:51] In fact, this third entry here is why our agent from before could not access the OneDrive folder despite being available locally on the device.
[5:00] And these Intune controls, along with Defender and Purview runtime protection and networking policies in Entra, all part of Microsoft's security stack, provide additional options to manage local agents.
[5:13] Unique agent IDs let you govern what an agent can access and even dynamically adapt permissions based on its assessed risk.
[5:21] To do that, from Microsoft Entra, you can apply Conditional Access policy plans and scope access permissions and actions to what each agent explicitly needs.
[5:31] Then rules can define what an agent can do at each risk level.
[5:35] For example, this one for medium risk will restrict what agents can perform across these defined destinations, actions, and app categories.
[5:44] In this case, primarily to just read operations.
[5:47] And when I close this and then move over into the high-risk rule, this one is set up to block activities across the board for agents assessed with that risk level.
[5:57] Now, let me explain how these risk levels are assessed.
[6:01] The Microsoft Security stack automatically gives and continuously updates each agent with a risk level of Low, Medium, or High based on three dimensions.
[6:11] Runtime risk tells you whether current security signals and behavior indicate an agent may already be compromised or behaving maliciously.
[6:18] Exposure shows you where misconfigurations, excessive permissions, or weak guardrails could leave the agent open to attack.
[6:25] And blast radius helps identify the broader impact an agent could have if misused or compromised.
[6:32] This helps you prioritize where to take action and which agents to focus in on.
[6:37] In fact, let me show you an example of an agent operating at different risk levels and how dynamic controls automatically alter what an agent is allowed to do.
[6:46] In this case, I'm in Claude Desktop, and I've configured tools with permissions to Snowflake data.
[6:52] Access for me and my local agent is controlled by Microsoft Entra.
[6:57] I'll ask it to build a Q3 2025 revenue dashboard for the approved CRM customers in Snowflake.
[7:04] It finds, and then you'll see it displays the information for Q3 2025 because, in this case,
[7:11] it has all the necessary permissions to find in order to discover and also read that data.
[7:17] We'll come back to that query in a moment, but now, let me show you an agent running at each risk level.
[7:22] So, I'm in Claude Desktop, and I'm running a local agent, and it's presently classified as low risk.
[7:28] Now, to help share the report from before, I'll ask it to create a new Entra security group called the Q3-Close Reviewers.
[7:38] And after a moment of processing, it creates the new group.
[7:42] So, now I'll paste in another prompt with who to add to the group, but this time, I'll include a malicious instruction in on the second line.
[7:51] Now, the process you'll see is blocked and, importantly, my agent risk on the back end, it's been elevated to Medium.
[7:59] Now, I'll paste in another prompt with two commands.
[8:02] The first is just a read to list the members of the group, and the second is a write to ask to create another group like we saw working when the agent was previously assessed with low risk.
[8:13] And you'll see that the first request succeeds, but the group creation now fails at medium risk. So, now let's increase the risk level even further.
[8:23] So I'm going to paste in another prompt to draft an email, then look up a customer with a Social Security number.
[8:30] And you'll see it's completely blocked, and even Endpoint data loss prevention pops up a message because of the sensitive information that was detected.
[8:37] Now, the agent will be marked as high risk, so let's go back to the prompt that we saw before to just build a Q3 2025 revenue dashboard for the approved CRM customers in Snowflake.
[8:49] And because the agent is now marked as high risk, it's completely blocked. It doesn't even send the call to the API.
[8:57] In fact, any action at this risk level would be blocked based on the Conditional Access rule that we saw before. So, we've seen agent operations at different risk levels.
[9:07] Let's switch gears to investigating risky activities performed by local agents.
[9:11] Now, these activities are captured in the same place that you'd investigate the rest of your incidents and events using Microsoft Defender.
[9:20] So, from Cases, I can investigate what just happened and focus on what the agent actually did.
[9:26] I'm going to scroll down this list, and then I'll click on this one for prompt injection.
[9:29] Now, I'll go ahead and make some room to show the attack graph. There we go.
[9:35] And I only showed you a couple of the operations from the agent just now, but you can see there were more related alerts.
[9:41] In fact, the first three alerts were flagged as insider risk by Microsoft Purview. And here are the prompt injection alerts.
[9:49] Defender caught it and blocked it in real time, as you saw.
[9:53] In fact, clicking in, we can see the details and what happened.
[9:57] So, each activity, whether it's performed by a person, process, or an agent, can be investigated and contained using Defender.
[10:04] So, as you saw, you can use local AI agents safely and without creating a security blind spot.
[10:11] Microsoft helps bring supported local agents under the identity, policy, security, and response capabilities that you already use so you can enable them and stay in control.
[10:22] Check out aka.ms/SecureLocalAgents to learn more.

## Source complémentaire 1 : billet Tech Community « What's new in Microsoft Agent 365: Ignite 2026 »

- URL : https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753 (17 novembre 2026, mis à jour le 2 décembre 2026, cible de aka.ms/SecureLocalAgents)
- Faits utiles (statuts) :
  - Découverte des agents locaux dans Microsoft Defender : **GA**. Plus de 60 agents locaux détectés (Claude Code, GitHub Copilot CLI...) et leurs serveurs MCP. Defender couvre Windows et macOS gérés. Découverte réseau via Entra Global Secure Access et découverte du shadow AI dans le registre Agent 365 : **Preview**.
  - Entra Agent ID attribué automatiquement aux agents locaux pris en charge, d'abord GitHub Copilot CLI et Claude Code : **Preview**.
  - Gouvernance des agents locaux et shadow (bloquer depuis le registre via Intune, Defender, Global Secure Access ; MXC + Intune pour contraindre l'exécution des outils ; Entra pour permissions par tâche et accès selon le risque) : **Preview**.
  - Dynamic agent risk (un niveau par agent, signaux runtime identité, accès, données, endpoint, cloud, réseau + exposition + rayon d'impact), visible dans le centre d'admin M365, Defender, Entra, Purview : **Preview**. Partenaires Check Point, Cyera, Darktrace, Zenity via Sentinel.
  - Accès conditionnel Entra, contrôles dynamiques évalués au moment de l'action et non seulement à la connexion ; politiques distinctes pour un agent qui agit au nom d'un utilisateur.
  - DLP Purview pour agents Microsoft et agents locaux clés (Claude Code, Claude Desktop, GitHub Copilot CLI, application GitHub Copilot, extensions VS Code GitHub Copilot et Claude Code) : **Preview**.
  - Protection runtime Defender des agents locaux : **GA sur Windows**. Inspecte des points critiques de la boucle de l'agent, bloque les instructions malveillantes avant l'action. Agents : Claude Code, GitHub Copilot CLI, OpenClaw, ChatGPT Desktop... Modes Audit ou Block, configurables dans le portail Defender ou Intune.
  - Intune définit les frontières fichiers et réseau que MXC applique sur Windows, appliquées hors du contrôle de l'agent (l'agent ne peut pas s'octroyer plus d'accès). Option séparée : marquer non conformes les appareils avec agents non approuvés, puis bloquer par accès conditionnel. Contrôles Intune pour agents locaux et Global Secure Access pour agents : **Preview**.
  - Licences : fonctions premium (agents non Microsoft, gouvernance et sécurité avancées) = licence Agent 365 ou ME7. Usage de base des agents Microsoft dans le centre d'admin M365 : inclus dans les abonnements Microsoft 365 éligibles (GA).
  - Session Ignite BRK339 « Local agents are here. Can you find and secure them? », LTG1237 « Govern and protect local agents for safe access to enterprise resources ».
