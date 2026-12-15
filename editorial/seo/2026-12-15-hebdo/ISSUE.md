Passage `hebdo` du 15 décembre (tâche planifiée `tic-seo-hebdo`). Rapport : `editorial/seo/2026-12-15-hebdo/RAPPORT.md`. Aucune correction appliquée.

## Synthèse

- `seo-check --published` : 25 articles, 162 alertes (165 le 8 décembre), **0 bloquante**. 10 orphelins au lieu de 12, grâce aux liens posés à la publication du 9 décembre.
- Drift : 36 URL, 3 pages de liste avec des écarts de niveau info, tous attendus (carte du nouvel article). Baselines recréées. Aucun écart critique.
- Fraîcheur : 11 articles à revoir, liste inchangée. Deux défauts toujours visibles en ligne : le dossier « Panne » annonce encore le rapport définitif « pour le 20 novembre » (révision locale non publiée depuis 23 jours), le dossier DSPM affiche sa note interne « Points à re-vérifier ».
- Suivis : aucune échéance ce jour. Un J+7 et trois J+30 tombent du 16 au 19 décembre, sans Search Console pour les mesurer.
- Aucune issue SEO n'a été ouverte depuis le 1er décembre (`gh` absent du poste). Les corrections du 8 décembre encore valables sont reprises ci-dessous.

## Corrections proposées

1. **freshness** : publier la révision du dossier « Panne Microsoft 365 » (rapport définitif, alt descriptifs), en local depuis le 22 novembre. `src/content/blog/2026-11-17-panne-microsoft-365-12-novembre.md` + 3 SVG + 3 PNG. Via `/tic-publier`. *Fond, à valider.*
2. **freshness** : supprimer la note interne « Points à re-vérifier avant publication » de `src/content/blog/2026-07-08-dossier-dspm.md`. Diff : retrait du bloc, rien d'autre. *Fond, à valider.*
3. **linking** : poser les liens prioritaires vers les 10 orphelins restants, ancrés sur des phrases existantes (`editorial/seo/2026-12-01-audit/findings/cluster.md` §6.1), dont `dspm-unifie` → `dossier-dspm` et des liens entrants vers le dossier « Panne ». *Technique.*
4. **linking** : troisième lien interne pour `src/content/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps.md`, et lien préparé Intune Suite → Intune Windows Server (`cluster.md` §6.2). *Technique.*
5. **freshness** : `src/content/blog/2026-10-12-entra-memberof-groupes-dynamiques.md` : title sans « avant le 3 novembre », `updatedDate`, corps mis au passé. Via `/tic-relire`. *Fond, à valider.*
6. **freshness** : `src/content/blog/2026-05-05-dspm-unifie.md` : description sans « dossier à venir », lien vers `/blog/2026-07-08-dossier-dspm/`. *Fond, à valider.*
7. **freshness** : rafraîchir avec `/tic-relire` : Copilot téléversement (échéances du 25 octobre et de fin novembre), Purview Entra Internet Access (GA), Entra Agent ID, Entra Backup and Recovery, passkeys Windows, baseline 26H2 (v2 du package). *Fond, à valider.*
8. **frontmatter** : remplacer les 7 alt « SCHEMA n » (dossier DSPM 3, Entra Agent ID 3, memberOf 1) par des alt de 80 à 125 caractères. *Technique.*
9. **config** : `public/_redirects` : `/author/poloniodany/` → `/about/` et `/feed/` → `/rss.xml` en 301 (les deux renvoient 404 ce jour). *Technique.*
10. **frontmatter** : retirer `updatedDate` (égal à `pubDate`) de `src/content/blog/2026-11-19-intune-gestion-windows-server.md`. *Technique.*
11. **config** : ajouter les lignes 2026-12-01 (mensuel, 72/100), 2026-12-08 et 2026-12-15 (hebdo) à l'historique de `.claude/seo-profile.md`. *Technique.*

## À faire hors dépôt

- Installer GitHub CLI (`winget install GitHub.cli`, puis `gh auth login`) : sans lui, la routine ne peut pas ouvrir d'issue.
- Brancher Search Console (`/seo google setup`) avant le 22 décembre, date du passage qui traitera le J+7 et les trois J+30.

Pour appliquer : `/tic-seo appliquer <n° d'issue> 1,3,4`
