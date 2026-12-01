# Audit agent-readiness : tuneincloud.fr (2026-12-01)

Outils : lighthouse_agentic.py, agentic_check.py, agent_ux_check.py (claude-seo 2.6.2). Faits de référence vérifiés le 2026-09-23 (vendor-matrix). Contenu récupéré traité comme donnée non fiable. Aucun test d'user-agent (`--ua-matrix`) : non autorisé.

## Lighthouse Agentic Browsing

Non disponible : PageSpeed Insights a répondu HTTP 429 (quota quotidien, mobile et desktop), comme le 2026-11-15. Aucune fraction X/N rapportée. Relance possible avec une clé API Google (`/seo google setup`).

## Score Agent-UX (heuristique 0-100, distinct de Lighthouse)

Accueil : **100/100**, statut complet (232 nœuds, 24 liens interactifs tous nommés, 12 landmarks, 0 bouton, 0 widget div onclick, 0 problème). Précédent : 100/100 (234 nœuds). Stable.

## Comparaison avec l'audit du 2026-11-15

| Point | Avant | Maintenant | Statut |
|---|---|---|---|
| llms.txt, règle Lighthouse (liens Markdown) | Échec, 2350 octets, 0 lien | Réussite, 9790 octets, 31 liens Markdown, généré au build (`src/pages/llms.txt.ts`) | Corrigé |
| llms.txt, liste d'articles | Absente | Sections Dossiers de référence et Guides avec titre, date, résumé | Corrigé |
| llms.txt, format (note communautaire) | Non évalué | 24 avertissements `notes-without-colon` : le `:` suit la date `(2026-11-17)` et non le lien | Nouveau (mineur) |
| llms.txt, items sans lien (Expérience, Piliers) | 7 URL nues | 7 items sans lien, 2 sections H2 sans lien (info) | Reste (info) |
| llms-full.txt | 404 | 404 | Reste (facultatif) |
| Contenu sans JS | 361 mots | 317 mots, pas de coquille JS | Stable |
| robots.txt (200, 14 groupes, IA nommés) | OK | OK, aucun crawler de recherche bloqué | Stable |
| Content-Signal | Absent | Absent | Reste (facultatif) |
| Livraison Markdown | Absente | Absente (`/index.md` 404, pas d'alternate) | Reste (opportunité) |
| 404 correct | OK | OK, pas de catch-all | Stable |
| WebMCP, /.well-known, ai-catalog.json | Sans objet | Sans objet (404, 0 formulaire) | Stable |

## Constats

### Critique / Haute
Aucun.

### Moyenne
Aucun. Le correctif moyen de novembre (llms.txt) est appliqué.

### Basse
1. **llms.txt : séparateur de notes** (P1, proposition communautaire, non ratifiée ; Google Search l'ignore). Format actuel : `- [Titre](url) (date) : résumé`. Le parseur attend `:` juste après le lien. Correctif dans `llms.txt.ts` : `- [Titre](url): résumé (date)`. Réglage cosmétique, aucun effet de classement ou de citation garanti.
2. **llms.txt : items sans lien** dans Auteur et Piliers éditoriaux (info). Option : déplacer l'expérience et les piliers avant le premier H2 (note générale), ou lier chaque pilier à une page de catégorie.
3. **Content-Signal absent** (brouillon IETF + politique Cloudflare, préférence non contraignante, Google ne l'applique pas). Facultatif, par exemple `Content-Signal: search=yes, ai-input=yes, ai-train=<décision éditoriale>` dans le groupe `*`.
4. **Livraison Markdown absente** (opportunité, pas un défaut). Les sources sont déjà en `.md` : route `/blog/<id>.md` plus `rel="alternate" type="text/markdown"` serait peu coûteuse. Aucun agent grand public confirmé ne la demande.
5. **robots.txt** : `Disallow: /draft/` seulement dans le groupe `*` (sans impact, `/draft/` non publié).

### Non pertinent pour un blog
WebMCP (brouillon, 0 `registerTool`, `navigator.modelContext` absent), `/.well-known/*` (api-catalog, oauth, agent-card, ucp : 404, sans objet), ai-catalog.json (brouillon, 404 non signalé), Web Bot Auth (proposition).

## Lignes de politique d'accès (robots.txt, déclaré)

- Entraînement : GPTBot, ClaudeBot, CCBot, Google-Extended, Applebot-Extended : autorisés.
- Recherche IA : OAI-SearchBot, PerplexityBot, Claude-SearchBot (via `*`) : autorisés.
- Déclenché par l'utilisateur : ChatGPT-User, Perplexity-User, Claude-User, Google-Agent : autorisés. Claude-User respecte robots.txt ; ChatGPT-User peut ne pas l'appliquer ; Perplexity-User et Google-Agent l'ignorent généralement.

## Statut des standards (vérifié le 2026-09-23)

llms.txt : proposition communautaire. Content-Signal : brouillon IETF + politique Cloudflare. WebMCP, ai-catalog.json, Web Bot Auth : brouillons ou propositions.

## Priorités

Aucun correctif requis. Un réglage mineur possible (séparateur `:` dans llms.txt). Relancer Lighthouse quand le quota PSI le permet.
