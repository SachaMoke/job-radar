# Mode passage quotidien

Le passage tourne souvent sans personne devant l'écran. Il doit finir seul et ne déranger l'utilisateur que s'il y a quelque chose qui mérite son attention.

**Principe directeur : mieux vaut rater une offre que remplir le tableau d'offres mortes.** Une offre n'entre dans la base que si tu as la preuve qu'elle est récente et encore ouverte. Dans le doute, tu l'écartes et tu le comptes dans la note du passage.

## 1. Charger l'état

- **Mode artifact** : charge `ArtifactData` (ou `read_db`/`write_db`). Lis `config/profile` (`get`), puis toute la collection `missions` (`list`, limite 1000, avec `out_dir` si la base est grosse). Retiens pour chaque offre son id, son URL, `published`, `expires`, `lastChecked`, `firstSeen`, `active` et sa `version`.
- **Mode local** : lis `job-radar-data/config.json`, `missions.json` et `runs.json`.
- S'il n'y a pas de config, arrête-toi et dis qu'il faut d'abord configurer Job Radar (`references/setup.md`).

**Âge maximal (`maxAge`)** : `maxAgeDays` de la config. Si la config n'a pas de champ `version` (créée avant la version 1.1 du skill), utilise 30 jours quelle que soit la valeur enregistrée, sans modifier la config.

**Date du jour** : prends-la dans ton contexte (fuseau `timezone` de la config). Tous les âges se calculent en jours à partir d'elle.

## 2. Nettoyer la base avant de chercher

Sans ouvrir aucune page, passe à `active: false` (opération `update` avec `if_version`, champ `active` seulement) chaque offre active qui remplit l'une de ces conditions :

- `published` plus ancienne que `maxAge` jours ;
- `published` absente et `firstSeen` plus ancienne que `maxAge` jours ;
- `expires` présente et déjà passée.

## 3. Chercher les candidates

Lis les sources dans cet ordre de fiabilité. La note de chaque source dans la config (`note`) passe avant les consignes générales.

1. **Flux datés (RSS ou API)** quand la config en contient : chaque élément porte une date de publication fiable. Écarte tout de suite les éléments plus vieux que `maxAge`.
2. **Pages de liste des job boards** (`sources`) : ouvre la page et ses `pages` suivantes si indiquées. Ne garde que les offres dont la date affichée est dans la fenêtre. Une offre sans date sur la liste reste candidate, à condition de trouver sa date sur sa page de détail.
3. **Recherches web** (`searchQueries`) : ce ne sont que des pistes. Les moteurs remontent surtout des pages anciennes, souvent d'offres déjà pourvues. Ajoute le mois et l'année en cours à chaque requête (ex. « mission freelance design system Paris décembre 2026 »). Garde seulement les résultats qui pointent vers une offre précise, jamais vers une page de liste ou un article.

Ignore tout ce qui est déjà en base (même URL) avant d'aller plus loin. Pour aller plus vite, tu peux répartir les sources entre plusieurs sous-agents. Donne à chacun la liste des URL déjà connues et le contrôle d'ouverture de l'étape 4, en entier.

### Copies en cache

L'outil de lecture web sert parfois une copie enregistrée de la page plutôt que la page du jour. Quand il indique la date de cette copie (par exemple « retrieved_at » ou « stored copy »), c'est elle la **date de lecture**. Sinon, la date de lecture est la date du jour.

- Les dates relatives (« il y a 3 jours », « Posted 2 weeks ago ») se calculent à partir de la date de lecture, pas de la date du jour.
- Une page de liste dont la copie a plus de 7 jours ne donne rien de fiable : passe-la et signale-le dans la note du passage.

## 4. Contrôle d'ouverture (obligatoire pour chaque candidate)

Ouvre la **page de détail** de l'offre. Un extrait de résultat de recherche ou une ligne de liste ne suffit jamais. L'offre n'entre en base que si **les six points** sont vérifiés :

1. **La page est bien celle de l'offre.** Pas d'erreur 404 ou 410. Pas de redirection vers une liste, une recherche, l'accueil ou la page entreprise. Le titre de la page correspond à l'offre.
2. **Aucun signe de clôture**, ni en haut ni en bas de la page. Par exemple : « offre expirée », « n'est plus disponible », « a été supprimée ou est expirée », « mission pourvue », « poste pourvu », « candidatures closes », « offre archivée », « This position is no longer available », « Job no longer available », « No longer accepting applications », « This job has expired », « position filled », « closed ». Bouton « Postuler » / « Apply » absent ou désactivé : signe de clôture.
3. **Date de publication absolue établie.** Prends-la sur la page de détail (« Publiée le… », « Posted on… »), dans les données structurées (`datePosted` d'un bloc JSON-LD `JobPosting`), dans le flux (`pubDate`) ou en convertissant une date relative avec la date de lecture. **Sans date fiable, l'offre n'entre pas.**
4. **Date dans la fenêtre** : publiée il y a `maxAge` jours au plus.
5. **Pas de date limite passée** : `validThrough` (JSON-LD), « Apply before », « date limite de candidature », `expiryDate` d'une API. Si elle existe et qu'elle est passée, l'offre n'entre pas. Si elle est future, enregistre-la dans `expires`.
6. **Copie récente** : si la copie de la page de détail a plus de 7 jours, l'ouverture n'est pas confirmée. N'ajoute l'offre que si elle a été publiée il y a 14 jours au plus, et dis-le dans `why`.

### Pièges de dates

- **Blocs « offres similaires ».** Une page d'offre expirée affiche souvent d'autres offres, datées du jour (« Voici des offres qui pourraient correspondre », « Ces offres pourraient aussi vous intéresser », « Similar jobs »). Ces dates ne sont pas celles de l'offre. Ne lis la date que dans le bloc de l'offre elle-même.
- **Jour et mois inversés.** Certains sites français écrivent parfois au format américain (« Publiée le 08/25/2026 »). Si l'un des deux premiers nombres dépasse 12, l'ordre est évident. Sinon, choisis la lecture compatible avec les autres dates de la page ou de la liste. Si les deux lectures restent possibles et que l'une sort de la fenêtre, écarte l'offre.
- **Date sans année** (« Publiée le 29/10 ») : prends l'année qui place la date dans le passé, au plus près de la date du jour.
- **Date de mise à jour** (« mise à jour le », « updated ») : ce n'est pas une date de publication. Ne t'en sers que s'il n'y a rien d'autre, et alors applique le point 6 comme si la copie était ancienne.
- **Annonces sponsorisées** en tête de liste, sans date : traite-les comme des offres sans date.
- **Date du résultat de recherche ≠ date de la page.** L'extrait d'un moteur peut dire « Posted 6 days ago » alors que la page dit « Posted 2 months ago ». Seule la page de détail compte.
- **Formulaires de signalement.** Des options comme « This job post is outdated » dans un menu « Signaler cette offre » ne sont pas des signes de clôture. À l'inverse, l'étiquette « Freelance » d'une carte peut contredire le texte (« en CDI ») : c'est le texte de l'offre qui fait foi.

## 5. Garder ce qui correspond au profil

Parmi les offres qui ont passé le contrôle d'ouverture, ne garde que celles qui :

- correspondent à l'un des `jobs` (ou à un intitulé clairement équivalent) et à aucun des `exclude` ;
- ont un contrat présent dans `contracts` ;
- sont accessibles depuis la ville ou le pays de l'utilisateur : remote ouvert à son pays (une offre « Remote » réservée aux États-Unis ne l'est pas), ou lieu compatible avec ses préférences ;
- n'ont pas d'URL déjà en base. Une offre identique republiée sous une autre URL (même entreprise, même titre, même contenu) compte comme un doublon : ne l'ajoute pas, mais signale-le dans la note du passage.

Convertis si besoin : un taux horaire vaut × 7 à 8 h pour obtenir un TJM ; une autre devise se convertit en euros au cours approximatif. Signale l'approximation dans `why`.

## 6. Écrire les nouvelles offres

Pour chaque offre retenue, calcule le score et rédige `why` selon `references/scoring.md`. Crée ensuite `missions/<id>` avec l'opération `set`, avec `active: true`, `firstSeen` = date du jour, `lastChecked` = date de lecture de la page de détail, et `published` (toujours renseignée, vu le contrôle d'ouverture).

- **Mode artifact** : opération groupée (`batch`), 50 écritures au plus par appel, avec une pause d'environ 2 s entre deux appels.
- **Mode local** : ajoute l'offre à `missions.json` avec un champ `id`.

## 7. Revérifier les offres déjà en base

À chaque passage, rouvre la page de détail de **15 offres actives au plus**. Commence par celles dont `lastChecked` est la plus ancienne ou absente. Pour chacune, applique les points 1, 2 et 5 du contrôle d'ouverture :

- si l'offre est fermée, introuvable ou redirigée : `update` avec `if_version` et `{ "active": false, "lastChecked": "<date de lecture>" }` ;
- si elle est toujours ouverte : `update` avec `if_version` et `{ "lastChecked": "<date de lecture>" }`. Ajoute `expires` si la page donne une date limite.

Si la copie lue a plus de 7 jours et que l'offre y paraît ouverte, ne change rien : son état actuel n'est pas connu. Si cette copie montre déjà l'offre fermée, désactive-la.

Ne modifie aucun autre champ et ne touche jamais à `statuses`. Une offre que l'utilisateur suit (« postulé », « entretien »…) se désactive comme les autres : le tableau de bord continue de l'afficher dans son suivi, marquée comme expirée.

## 8. Enregistrer le passage

Crée `runs/<AAAA-MM-JJ>` (`set`) avec :

```json
{ "at": "<horodatage ISO avec le fuseau de la config>", "added": 0, "checked": 0, "rejected": 0, "deactivated": 0, "note": "<une ou deux phrases>" }
```

- `checked` : nombre de sources effectivement lues.
- `rejected` : nombre de candidates écartées au contrôle d'ouverture (expirées, trop anciennes, sans date ou introuvables).
- `deactivated` : nombre d'offres passées à `active: false` pendant ce passage (étapes 2 et 7).
- `note` : ce qui mérite d'être su. Par exemple une source en panne, qui refuse la lecture ou qui ne sert que des copies anciennes, les doublons ignorés, ou la part de pistes web écartées car fermées.

En mode local, ajoute ce même objet à `runs.json`, puis régénère la page avec `python3 <dossier du skill>/scripts/build_local.py job-radar-data`.

## 9. Prévenir (ou pas)

- Si au moins une offre **ajoutée** a un score ≥ `notifyThreshold` : envoie une notification (PushNotification s'il existe, sinon un message à l'utilisateur, sinon la réponse finale). Liste ces offres avec titre, contrat, rémunération, télétravail, date de publication et lien. La première phrase doit se suffire à elle-même : c'est elle qui s'affiche sur le téléphone.
- Si une source essentielle est tombée (plusieurs refus, ou la config est cassée), ou si plus de la moitié des sources ne servent que des copies anciennes, notifie-le aussi.
- Sinon, pas de notification. Termine par une ligne : « Job Radar à jour : N nouvelles offres, M expirées retirées, aucune au-dessus de <seuil>. »
