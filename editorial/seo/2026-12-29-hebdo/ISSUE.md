Passage `hebdo` de la semaine du 29 décembre (tâche planifiée `tic-seo-hebdo`, exécutée le 30 décembre à 0 h 07). Rapport : `editorial/seo/2026-12-29-hebdo/RAPPORT.md`. Aucune correction appliquée.

## Synthèse

- `seo-check --published` : 25 articles, 162 alertes (inchangé), **0 bloquante**, 10 orphelins.
- Drift : 36 URL, aucun écart.
- Fraîcheur : 12 entrées à revoir, dont une nouvelle, `old-windowsenroll`, à traiter avant le 15 janvier. Les dossiers « Panne » et DSPM affichent toujours un texte périmé ou une note interne.
- Suivis : aucun à échéance. Prochain J+30 le 8 janvier 2027, toujours sans Search Console.
- Nouveau : l'article Phishing Triage Agent sert ses notes de livraison dans un commentaire HTML.

## Corrections proposées

Les numéros 1 à 11 reprennent ceux du 22 décembre, 12 et 13 sont nouveaux.

1. **freshness** : publier la révision du dossier « Panne Microsoft 365 » (rapport définitif, alt descriptifs), en local depuis le 22 novembre. `src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md` + 3 SVG + 3 PNG. Via `/tic-publier`. *Fond, à valider.*
2. **freshness** : supprimer la note interne « Points à re-vérifier avant publication » de `src/content/blog/2026-07-08-dossier-dspm.md` (à partir de la ligne 598). Diff : retrait du bloc, rien d'autre. *Fond, à valider.*
3. **linking** : poser les liens prioritaires vers les 10 orphelins, ancrés sur des phrases existantes (`editorial/seo/2026-12-01-audit/findings/cluster.md` §6.1), dont `dspm-unifie` → `dossier-dspm` et des liens entrants vers le dossier « Panne ». *Technique.*
4. **linking** : troisième lien interne pour `src/content/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps.md`, et lien préparé Intune Suite → Intune Windows Server (`cluster.md` §6.2). *Technique.*
5. **freshness** : `src/content/blog/2026-10-12-entra-memberof-groupes-dynamiques.md` : title sans « avant le 3 novembre », `updatedDate`, corps mis au passé. Via `/tic-relire`. *Fond, à valider.*
6. **freshness** : `src/content/blog/2026-05-05-dspm-unifie.md` : description sans « Un dossier complet arrive bientôt », lien vers `/blog/2026-07-08-dossier-dspm/`. *Fond, à valider.*
7. **freshness** : rafraîchir avec `/tic-relire` : Copilot téléversement (échéance du 25 octobre), Purview Entra Internet Access (GA), Entra Agent ID, Entra Backup and Recovery, passkeys Windows, baseline 26H2 (v2 du package). *Fond, à valider.*
8. **frontmatter** : remplacer les 7 alt « SCHEMA n » (dossier DSPM 3, Entra Agent ID 3, memberOf 1) par des alt de 80 à 125 caractères. *Technique.*
9. **config** : `public/_redirects` : `/author/poloniodany/` → `/about/` et `/feed/` → `/rss.xml` en 301 (les deux renvoient 404 ce jour). *Technique.*
10. **frontmatter** : retirer `updatedDate` (égal à `pubDate`) de `src/content/blog/2026-11-19-intune-gestion-windows-server.md`. *Technique.*
11. **config** : ajouter les lignes 2026-12-01 (mensuel, 72/100), 2026-12-08, 2026-12-15, 2026-12-22 et 2026-12-29 (hebdo) à l'historique de `.claude/seo-profile.md`. *Technique.*
12. **freshness** (nouveau, avant le 15 janvier) : `src/content/blog/old-windowsenroll.md` : ajouter un avertissement sur la fin de la découverte par CNAME EnterpriseEnrollment, après vérification sur Microsoft Learn. Le guide n'en parle pas aujourd'hui. Via `/tic-relire`. *Fond, à valider.*
13. **freshness** (nouveau) : `src/content/blog/2026-04-29-article-phishing-triage-agent.md` : supprimer le commentaire HTML « Notes de livraison » (lignes 71 à 88), présent dans le code source en ligne. *Technique.*

## À faire hors dépôt

- Installer GitHub CLI (`winget install GitHub.cli`, puis `gh auth login`) : sans lui, la routine ne peut pas ouvrir d'issue.
- Brancher Search Console (`/seo google setup`) avant le 8 janvier 2027, date du prochain J+30.

Pour appliquer : `/tic-seo appliquer <n° d'issue> 1,3,4`
