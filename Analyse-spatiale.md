# Planification été 2017 : 
Phase 1.
- Nouveau prototype : outil / menu IGO2Lib - Requête spatiale
- Utiliser une couche de l'arobrescence exposée en WFS et WMS (RuneTime Substitution avec une variable par champ avec RegEx)
- Filtre géographique en WKT par RUN TIME Substitution : Steve (BD seulement), sinon ce sera avec un WFS-GetFeature pour shapefile.
- Sélectionner le champs retourné par WFS-DescribeFeatureType
- Écrire la valeur du filtre descriptif
- Afficher les résultats sur la carte (ou liste)
- Exporter en GeoJSON ou CSV
- ** Penser à Proj4 pour reprojection (EPSG:3857) **

# Besoins - phase 1
Voici le besoin phase 1 :
* Faire une analyse spatiale simple (intersection) à partir d'une seule géométrie sur une seule couche. 

Chronologie d'utilisation dans igo2 pour ce besoin : 
1. Faire une recherche texte libre sur toutes les couches dans le contexte qui sont disponible pour l'analyse spatiale
2. Sélectionner la couche pour l'analyse spatiale à venir (JSON, WFS, ou service web maison qui renvoit les géométries et attributs)
3. Identifer une seule géométrie (point + diamètre, une ligne avec diamètre, un polygone, questionner un WFS ou GeoJSON pour identifier un polygone de départ) pour l'analyse 
4. Filtrer sur un champs attributaire (? pas sûr que ça doit être dans la phase 1)
5. Lancer la requête d'analyse spatiale sur la couche à partir d'une seule géométrie (et filtre attributaire : à voir) et d'une seule opération possible : est-ce qu'ils s'intersectent (ST_Intersects)
6. Affichage de la liste des géométries et attributs dans la carte

> Commentaire
*ST Ce ne sont pas des besoins mais des fonctions. Je vais mettre bientôt ce que j'avais pour la requête spatiale, Besoins et objectifs. Faudra au moins s'entendre sur ces points*

Développement inital : programmer le nouvel outil/menu Analyse spatiale (comme Angular2 tool) dans IGO2

Estimation générale des travaux : X j/p

Composante : corps d'IGO2, pas besoin de composante complexe côté serveur à installer.

Nouvel outil web d'analyse spatiale (mais qui requiert la projection EPSG:4326) : https://www.mapbox.com/blog/how-fast-is-turf/
Browser-based geoprocessing is an alternative to using Web Processing Services (WPS), which require a complex server-side infrastructure and which take longer to return results even for trivial tasks and whose setup requires a considerable set of skills and necessary user permissions. Turf.js is a pure JavaScript library, meaning that anyone with a basic knowledge of JavaScript can get started quickly. Turf.js is very well documented, flexible, and user friendly. It offers a multitude of geoprocessing tools, covering all the classics that are used in every desktop GIS software (e.g. buffer, erase, intersect, merge) and many advanced features.



# Besoins - phase 2
* Pouvoir faire des requêtes sur plus d'une géométrie (ex. requête sur deux couches au complet)
* Pouvoir faire des reprojections si la couche analysée n'est pas disponible dans la projection de la carte
* Permettre d'autre requête que "ils s'intersectent", touche à, n'est pas inclus dans, Equals, à l'intérieur de, BBOX, etc. 
* Sécuriser les services de couche à analyser par une méthode d'authenfication par clé (token)
* Pouvoir exporter les résultats en GeoJSON, SHP, CSV

Estimation générale des travaux : X j/p

Composantes : corps d'IGO2 et développement d'un serveur API qui va gérer les différentes géométries, projections, combiner les géométries, etc.




# Historique

## Analyse spatiale / atelier du 4 novembre 2016

À ce moment, un API qui permettrait de construire des requêtes WFS est privilégié. Toutefois les problèmes de performances détectés par la FADQ vont devoir être analysés afin de s'assurer que l'utilisation de WFS est la bonne solution. L'API pourrait aussi permettre une configuration hybride, donc permettre des requetes WFS ou des requetes SQL par un service web maison.