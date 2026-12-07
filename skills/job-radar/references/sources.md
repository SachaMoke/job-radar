# Catalogue de sources

Point de départ pour composer la liste `sources` et `searchQueries` d'un profil. Chaque source a été testée le **7 décembre 2026** avec l'outil de lecture web de Claude :

- ✅ lisible, avec des offres récentes et datées ;
- ⚠️ lisible, mais avec un piège à connaître (à recopier dans le champ `note` de la source) ;
- ❌ à ne pas mettre dans `sources` : lecture refusée, page vide ou copies trop anciennes.

Les sites changent. Pendant la configuration, chaque source est testée de nouveau (voir `references/setup.md`). Pendant un passage, une source qui ne répond plus ou ne sert que des copies anciennes est signalée dans la note du passage (`runs`).

**Règle commune** : on lit seulement ce qui est public, sans connexion. Si un site refuse la lecture automatique, on passe au suivant, sans contournement.

## Sources recommandées

| Source | Contrats | Préfixe | État | Adresses et notes |
|---|---|---|---|---|
| Free-Work | freelance, CDI, CDD | `fw` | ✅ | Recherche par mots-clés, valable pour tous les métiers tech, produit, design et data : `https://www.free-work.com/fr/tech-it/jobs?query=<mots-clés>` (ex. `?query=design%20system`). Catégories : `https://www.free-work.com/fr/tech-it/jobs/design`, `https://www.free-work.com/fr/tech-it/jobs/product-design` (`?page=N` pour paginer). Date de publication sur chaque carte. Relaie aussi LeHibou et d'autres plateformes. **Pièges** : une offre expirée affiche « L'offre recherchée a été supprimée ou est expirée », suivi d'offres similaires datées du jour, dont il ne faut pas prendre la date. Les pages de détail écrivent parfois la date au format mois/jour. |
| FreelanceRadar | freelance | `fr` | ✅ | `https://www.freelanceradar.co/missions/<métier>` et `https://www.freelanceradar.co/missions/<métier>/remote` (ex. `ux-ui-designer`, `graphiste`, `developpeur-backend`), ou par ville : `/missions/paris`. Trié du plus récent au plus ancien, avec des dates relatives (« il y a 2 jours »). **Piège** : beaucoup de petites missions hors de France (budgets en TND ou en $/h), à écarter selon le lieu. |
| We Work Remotely | CDI, contrat | `wwr` | ✅ | Flux RSS daté par catégorie : `https://weworkremotely.com/categories/remote-design-jobs.rss`, `remote-product-jobs.rss`, `remote-programming-jobs.rss`, `remote-full-stack-programming-jobs.rss`, `remote-front-end-programming-jobs.rss`, `remote-back-end-programming-jobs.rss`, `remote-customer-support-jobs.rss`. Liste complète : `https://weworkremotely.com/remote-job-rss-feed`. Le site demande de garder le lien vers l'offre WWR. **Piège** : la région indiquée (« Anywhere in the World », « USA Only ») ne suffit pas. Ouvre l'offre pour vérifier qu'elle est ouverte à la France ou à l'Europe. |
| Dribbble Jobs | freelance, CDI | `dr` | ⚠️ | Design uniquement : `https://dribbble.com/jobs?anywhere=true&job_type=freelance`. Trié du plus récent au plus ancien (« Posted 3 days ago »). **Pièges** : l'annonce mise en avant en tête n'a pas de date. Beaucoup d'offres sont réservées aux États-Unis ou relèvent du graphisme pur. |
| Freelance-Informatique | freelance | `fi` | ⚠️ | `https://www.freelance-informatique.fr/mission-ux-design-2469` (adapter le métier). **Pièges** : ne lis que la section « Les dernières missions … à pourvoir ». La section « … ont aussi candidaté à » contient des missions anciennes. La liste n'a pas de dates. La page de détail indique « Publiée le JJ/MM » sans année, et la référence de la mission commence par la date (AAMMJJ : `261029I002` = 29 octobre 2026). Peu de liens directs dans la liste, et le TJM est rarement affiché. |

## Sources à ne pas mettre dans `sources`

Ces sites peuvent apparaître dans les résultats de recherche web. Une page d'offre précise trouvée ainsi peut passer le contrôle d'ouverture, mais leurs pages de liste ne servent à rien pour Job Radar.

| Source | Pourquoi |
|---|---|
| Himalayas | La lecture de l'API et des recherches est refusée (robots). Les copies disponibles datent de plusieurs semaines, et les offres y sont déjà expirées. |
| Welcome to the Jungle | Listes générées en JavaScript, illisibles. Les pages d'offres remontées par la recherche web sont souvent fermées : « This position is no longer available », « Cette offre n'est plus disponible ». |
| HelloWork | Recherche refusée (robots). Pages d'offres lisibles. **Piège** : le bloc « Ces offres pourraient aussi vous intéresser » affiche des dates qui ne sont pas celles de l'offre. |
| France Travail | Recherche refusée (robots). |
| APEC | Recherche interactive, illisible. |
| Remotive | Flux public de quelques dizaines d'offres seulement, publié avec 24 h de retard, filtres ignorés. |
| IxDF Jobs, Collective.work, Crème de la Crème, Wizbii, LeHibou | Pas de liste lisible et datée. Leurs offres remontent par la recherche web (souvent anciennes : « Posted 2 months ago ») ou sont relayées par Free-Work. |

## Pistes par famille de métiers

- **Design (product, UX/UI, design system, UX research, UX writing)** : Free-Work (recherche par mots-clés + catégories design et product-design), FreelanceRadar (`ux-ui-designer`), WWR (design), Dribbble pour le freelance, Freelance-Informatique.
- **Développement, data, DevOps** : Free-Work (recherche par langage ou par métier), FreelanceRadar (`developpeur-…`), WWR (programming et ses sous-catégories), Freelance-Informatique.
- **Product management** : Free-Work (`?query=product%20manager`, `?query=product%20owner`), WWR (product), FreelanceRadar.
- **Marketing, growth, contenu** : FreelanceRadar, Free-Work si le poste est numérique, WWR (catégories ventes et marketing, voir la liste des flux).
- **Métiers hors tech** : peu de sources lisibles automatiquement, car HelloWork, France Travail et l'APEC refusent la lecture de leurs recherches. Job Radar s'appuie alors sur les recherches web, vérifiées offre par offre. Dis-le à l'utilisateur pendant la configuration et mets en avant les canaux manuels.

## Recherches web (`searchQueries`)

3 à 5 requêtes courtes, avec le métier, le contrat et le lieu (« mission freelance design system Paris », « lead product designer CDI remote France »). Pendant le passage, le mois et l'année en cours sont ajoutés à chaque requête. Chaque résultat passe le contrôle d'ouverture : la plupart des pages remontées sont anciennes.

## Canaux à suggérer sans les lire (section « Où chercher aussi »)

Malt (profil et disponibilité à jour), LinkedIn (réseau et alertes), Welcome to the Jungle (alertes e-mail), Collective.work, communautés Slack ou Discord du métier, anciens collègues et managers. Job Radar ne s'y connecte pas : ce sont des rappels affichés dans le tableau de bord (`channels` de la config).
