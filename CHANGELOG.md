# Versions

## 1.1.0 — décembre 2026

Fini les offres expirées dans le tableau de bord.

- **Contrôle d'ouverture obligatoire.** Chaque offre est vérifiée sur sa page de détail avant d'entrer en base : pas de redirection, aucun signe de clôture (« n'est plus disponible », « no longer available »…), date de publication fiable et récente, date limite non dépassée. Une offre sans date n'entre plus.
- **Recherches web traitées comme des pistes.** Les moteurs remontent surtout des pages anciennes : chaque résultat passe le contrôle, et le mois en cours est ajouté aux requêtes.
- **Copies en cache détectées.** Les dates relatives se calculent à partir de la date réelle de lecture de la page. Une liste lue en copie de plus de 7 jours est ignorée.
- **Pièges de dates documentés.** Blocs « offres similaires » datés du jour, format mois/jour, dates sans année, annonces sponsorisées.
- **Revérification des offres en base.** À chaque passage, 15 offres actives sont rouvertes et celles qui ont expiré sont retirées. Nouveaux champs `lastChecked` et `expires`.
- **Fenêtre de fraîcheur à 30 jours** par défaut (45 pour les CDI, CDD, alternances et stages), au lieu de 60. Les anciennes configs passent à 30 jours automatiquement.
- **Catalogue de sources retesté** le 7 décembre 2026. Ajout de la recherche Free-Work par mots-clés et des flux RSS We Work Remotely. Himalayas, Welcome to the Jungle, HelloWork, France Travail, APEC et Remotive sont retirés des sources de liste.
- **Tableau de bord.** Les offres trop anciennes ou expirées sont masquées, sauf celles que tu suis, qui restent visibles avec la mention « Offre expirée ». Chaque offre affiche sa date de dernière vérification.

## 1.0.0 — novembre 2026

Première version publique.
