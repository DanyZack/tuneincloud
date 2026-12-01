# Audit Schema.org / données structurées : tuneincloud.fr

Date : 2026-12-01. Lecture seule. Pages testées (HTTP 200, HTML brut, site statique) : `/`, `/about/`, `/blog/`,
`/blog/2026-11-19-intune-gestion-windows-server/`, `/blog/2026-07-08-dossier-dspm/`, `/blog/2026-11-17-panne-microsoft-365-12-novembre/`.
Sources : `src/lib/schema.ts`, `src/layouts/BlogPost.astro`, `src/pages/index.astro`.

## Score Schema : 80 / 100 (précédent : 4, delta +76)

| Critère | Poids | Note | Commentaire |
|---|---|---|---|
| Présence de JSON-LD | 30 | 28 | Présent sur accueil, /about/, articles. Absent de /blog/ et des pages catégorie |
| Entités éditeur (WebSite, Organization, Person) | 20 | 16 | @id cohérents, graphe relié. Organization sans sameAs, Person sans image, WebSite sans SearchAction (non requis) |
| BlogPosting complet | 25 | 19 | Champs requis OK. Image externe sur 12 articles, dateModified = datePublished presque partout, author par simple @id |
| BreadcrumbList / ProfilePage | 10 | 9 | Valides, URLs absolues et en 200 |
| Méta cohérentes (canonical, og) | 15 | 8 | og:type/og:image corrects sur articles. /blog/ et accueil gardent og:image placeholder |

## Tableau corrigé / reste / nouveau

| Constat du 15/11 | État | Détail |
|---|---|---|
| C1 Aucun JSON-LD | Corrigé | `@graph` WebSite + Organization + Person (accueil), ProfilePage (/about/), BlogPosting + BreadcrumbList (articles) |
| og:type `website` partout | Corrigé sur articles | `article` + `article:published_time`, `modified_time`, `author` |
| og:image placeholder sur articles | Corrigé | heroImage transmis (sauf 7 articles sans heroImage, voir N3) |
| og:image placeholder sur accueil et /blog/ | Reste | `_astro/blog-placeholder-1.Bx0Zcyzv.jpg` |
| Liens catégorie sans slash final | Reste (mineur) | `/blog/category/actualites` répond 301 vers la version avec slash. Les @id et items du JSON-LD utilisent bien le slash |
| JSON-LD sur /blog/ | Nouveau | Aucun bloc |
| Images hero externes dans le JSON-LD | Nouveau | 12 articles en `heroImage` http(s), dont DSPM (ytimg avec query string) |

## Détection et validation par page

| Page | Blocs | Types | Verdict |
|---|---|---|---|
| `/` | 1 `@graph` | WebSite, Organization, Person | Pass |
| `/about/` | 1 `@graph` | ProfilePage, Person, WebSite, Organization | Pass |
| `/blog/` | 0 | aucun | Manque (CollectionPage/Blog) |
| `/blog/2026-11-19-intune-gestion-windows-server/` | 1 `@graph` | BlogPosting, BreadcrumbList, Person, Organization, WebSite | Pass, image locale 200 |
| `/blog/2026-07-08-dossier-dspm/` | idem | idem | Pass avec avertissement : image ytimg externe |
| `/blog/2026-11-17-panne-microsoft-365-12-novembre/` | idem | idem | Pass |

Vérifications : `@context` en https, @id uniques et résolus dans le graphe (`/#website`, `/#publisher`, `/about/#daniel-polonio`, `<url>#article`, `#breadcrumb`),
URLs absolues, dates ISO 8601, `inLanguage fr-FR`, logo `/tuneincloud.png` en 200 (428x303, PNG), URLs de fil d'Ariane toutes en 200, aucun FAQPage/HowTo (conforme).
Aucun placeholder. Pas de microdata ni RDFa parasite. Aucune erreur bloquante pour les résultats enrichis (BlogPosting et Breadcrumb sont éligibles).

## Constats

### Moyen

- **M1. Image externe ou fallback dans `image` (BlogPosting) et og:image.** 12 des 24 articles ont un `heroImage` en URL externe (wp.com, ytimg), 7 n'en ont pas et reçoivent le placeholder `blog-placeholder-1.jpg`. Impact : image non maîtrisée, hotlink instable, vignette Discover/Actualités dégradée. Fichiers : `src/content/blog/*.md` (frontmatter `heroImage`), `src/lib/schema.ts:115`. Correctif : générer des hero locales 1200x630 pour ces 19 articles (par lots, via tic-illustrateur) et, en attendant, ne pas émettre `image` plutôt qu'un placeholder (omettre la clé si `heroImage` absent).
- **M2. `dateModified` identique à `datePublished`.** Seuls 2 articles ont `updatedDate`. Les mises à jour de fraîcheur du `/tic-seo` n'apparaissent que si `updatedDate` est renseigné. Note : le brouillon local de `2026-11-17-panne...` a `updatedDate: 2026-11-22` non encore déployé (modification non commitée). Correctif : renseigner `updatedDate` à chaque révision de fond, jamais de bump cosmétique.
- **M3. Pas de JSON-LD sur `/blog/` ni sur les pages catégorie.** `src/pages/blog/index.astro` et la page catégorie. Correctif : ajouter une fonction `collectionGraph()` dans `src/lib/schema.ts` (CollectionPage + BreadcrumbList, `isPartOf` `/#website`, `about`/`mainEntity` ItemList des 10 derniers billets) et passer `jsonLd` à `BaseHead`.

### Faible

- **F1. `author` par simple `{ "@id" }`.** Valide dans le graphe, mais certains consommateurs (outils tiers, crawlers IA basiques) ne résolvent pas les @id. Correctif : dans `articleGraph`, `author: { '@id': IDS.person, '@type': 'Person', name: 'Daniel POLÒNIO', url: abs('/about/') }`.
- **F2. Organization sans `sameAs` ni `description`.** `publisher()` dans `src/lib/schema.ts:53`. Correctif : ajouter `sameAs` (profil LinkedIn ou GitHub de la marque s'il existe) et une `description` courte.
- **F3. Person sans `image`, `worksFor` sans `@id`/`sameAs`.** Aide à la désambiguïsation d'entité (E-E-A-T). Correctif : `image` (portrait absolu), `worksFor.sameAs` (page LinkedIn Cladéys).
- **F4. Dates à minuit UTC (`T00:00:00.000Z`).** Valide, mais l'heure n'est pas celle de publication (Paris). Correctif optionnel : `pubDate` avec heure et fuseau dans le frontmatter (Zod accepte un datetime YAML), ou formater avec offset `+01:00`. Sans changement de schéma Zod.
- **F5. `image` en un seul format.** Google recommande plusieurs ratios (16:9, 4:3, 1:1) pour les articles. Optionnel.
- **F6. Absence de `wordCount`, `keywords`.** Optionnel, gain GEO marginal. `keywords` pourrait venir de `subcategory` (intune, entra, defender, purview).
- **F7. Duplication du graphe Person/Organization/WebSite dans chaque article.** Correct (chaque page est autonome) mais alourdit chaque page d'environ 1 Ko. Aucune action requise.
- **F8. og:image placeholder sur accueil et /blog/.** `BaseHead` reçoit l'image par défaut. Correctif : une image de marque 1200x630 dédiée dans `public/images/`.
- **F9. Liens Header/Footer de catégorie sans slash final** (301). `src/components/Header.astro`, `Footer.astro`. Correctif : ajouter le slash.

### Info

- Aucun FAQPage, HowTo, SpecialAnnouncement : conforme aux règles. Pas d'opportunité VideoObject sans vidéo hébergée propre. `Article.speakable` inutile ici.
- Validation du rendu côté Google (Rich Results Test) non exécutée (service externe interactif). À faire à la main sur 1 article et l'accueil après correctifs.

## Correctif type pour M3 (à intégrer dans `src/lib/schema.ts`)

```ts
export function collectionGraph(pathname: string, name: string, description: string): Graph {
	const url = abs(pathname);
	return {
		'@context': 'https://schema.org',
		'@graph': [
			{
				'@type': 'CollectionPage',
				'@id': `${url}#collection`,
				url,
				name,
				description,
				inLanguage: 'fr-FR',
				isPartOf: { '@id': IDS.website },
				publisher: { '@id': IDS.publisher },
			},
			website(),
			publisher(),
		],
	};
}
```
