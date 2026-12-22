# Suivi SEO des articles publiés

Une ligne par article publié depuis la mise en place du pipeline SEO. Ajoutée
par `tic-publieur` à la publication. Traitée par la routine hebdomadaire
`/tic-seo hebdo`, qui exécute les contrôles arrivés à échéance et coche la
colonne correspondante.

- **J+7** : indexation (Search Console), premières requêtes, taux de clic. Si
  le CTR est faible, proposition de title ou de description.
- **J+30** : position et clics sur le mot-clé principal, citations IA,
  décision : laisser, enrichir, mieux relier.

Sans Search Console, J+7 se limite à la présence dans le sitemap, à la
comparaison drift et à une recherche `site:` (indicative).

| Publication | Page | Mot-clé principal | J+7 (date) | J+7 fait | J+30 (date) | J+30 fait | Décision |
|---|---|---|---|---|---|---|---|
| 2026-11-16 | `/blog/2026-11-16-outlook-faille-ntlm-microsoft-365-apps/` | faille Outlook NTLM | 2026-11-23 | ☑ | 2026-12-16 | ☑ | J+7 (24/11) : sans Search Console. Sitemap OK, drift OK, `site:` non trouvée. Laisser, ajouter un 3e lien interne. J+30 (22/12) : sans Search Console, mesure impossible. HTTP 200, sitemap OK, drift OK. Relier davantage (3e lien interne, 1 seul lien entrant) |
| 2026-11-17 | `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | panne Microsoft 365 12 novembre | 2026-11-24 | ☑ | 2026-12-17 | ☑ | J+7 (24/11) : sans Search Console. Sitemap OK, drift OK, `site:` non trouvée. Publier la révision du 22/11, puis liens entrants (orphelin). J+30 (22/12) : sans Search Console, mesure impossible. HTTP 200, sitemap OK, drift OK. Relier davantage, après publication de la révision (toujours en local) |
| 2026-11-19 | `/blog/2026-11-19-intune-gestion-windows-server/` | Intune Windows Server | 2026-11-26 | ☑ | 2026-12-19 | ☑ | J+7 (01/12) : sans Search Console. Sitemap OK, drift OK, `site:` non trouvée (it-connect se positionne sur le sujet). Laisser, retirer `updatedDate` égal à `pubDate`, poser le lien préparé depuis Intune Suite. J+30 (22/12) : sans Search Console, mesure impossible. HTTP 200, sitemap OK, drift OK. Laisser, poser le lien depuis Intune Suite |
| 2026-12-09 | `/blog/2026-12-09-securiser-agents-ia-locaux/` | agents IA locaux | 2026-12-16 | ☑ | 2027-01-08 | ☐ | J+7 (22/12) : sans Search Console, mesure impossible. HTTP 200, sitemap OK, drift OK. Laisser |
