# Liens entrants vers « Agents IA locaux » (securiser-agents-ia-locaux)

Cible : `/blog/{{ID}}/` (le publieur remplace `{{ID}}` par l'id réel).
À poser par le commit `seo: linking — liens entrants vers <id>` après publication.
Chaque insertion est une phrase de moins de 20 mots ajoutée en fin de paragraphe ou de puce existants. Aucun nouveau paragraphe.

## 1. Obligatoire (hub vers rayon) : dossier Entra Agent ID

- Fichier : `src/content/blog/dossier-2026-04-15-entra-agent-id.md`
- Ligne : 293 (fin du paragraphe de la section « Agents autonomes avec identité propre - horizon Ignite 2026 », titre l. 287)
- Ancre : « agents IA locaux comme Claude Code »

Texte avant :

```
encore défini (combinaison de per-user, per-agent, et capacity-based semble probable).
```

Texte après :

```
encore défini (combinaison de per-user, per-agent, et capacity-based semble probable). Entra attribue désormais aussi une identité aux [agents IA locaux comme Claude Code](/blog/{{ID}}/), en Preview.
```

## 2. Recommandé : téléversement d'agents avancés dans Copilot

- Fichier : `src/content/blog/2026-10-19-copilot-televersement-agents-avances.md`
- Ligne : 23 (puce « Zero Trust » de la section « Avis d'expert »)
- Ancre : « sécuriser les agents IA locaux »

Texte avant :

```
ce que je défendais déjà dans mon dossier sur [Microsoft Entra Agent ID](/blog/dossier-2026-04-15-entra-agent-id/).
```

Texte après :

```
ce que je défendais déjà dans mon dossier sur [Microsoft Entra Agent ID](/blog/dossier-2026-04-15-entra-agent-id/). Pour les agents qui tournent sur les postes, voyez comment [sécuriser les agents IA locaux](/blog/{{ID}}/).
```

## 3. Recommandé : Purview et Entra Internet Access

- Fichier : `src/content/blog/2026-07-20-purview-entrainternetaccess.md`
- Ligne : 49 (dernière puce de la section « Points d'attention »)
- Ancre : « agents IA locaux »

Texte avant :

```
Le trio DSPM, DLP Copilot et DLP réseau commence à former une couverture cohérente du shadow AI.
```

Texte après :

```
Le trio DSPM, DLP Copilot et DLP réseau commence à former une couverture cohérente du shadow AI. La DLP Purview s'étend désormais, en Preview annoncée, aux [agents IA locaux](/blog/{{ID}}/) comme Claude Code.
```

## Non retenus

- Brouillon Microsoft Perception : non publié, hors périmètre.
- `2026-04-29-article-claude-copilot-m365.md` (optionnel) : réserve si un quatrième lien est souhaité.
