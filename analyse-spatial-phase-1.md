## Phase 1.

- Nouveau prototype à développer dans IGO2Lib (https://github.com/infra-geo-ouverte/igo2-lib) : nouvel outil / menu IGO2Lib - Requête spatiale
- Appliquer l'analyse à une couche dans l'arborescence exposée en WFS et WMS 
- On va combiner les méthodes RuneTime Substitution des WMS dans MapServer avec une variable par champs à flitrer avec RegEx et utiliser les appels WFS seulement quand le WMS ne peut y répondre 
- À tester : filtre géographique en WKT par RUN TIME Substitution au WMS pour performance et conserver la symbologie (limitation seulement en BD), si cette option n'est pas retenue, ce sera avec un WFS-GetFeature.
-     ** Penser à Proj4 pour reprojection (EPSG:3857) **

Chronologie d'utilisation dans igo2 pour ce besoin :
1- Sélectionner la couche à analyser dans le mun / outil Analyse spatiale d'Igo2Lib
2- Sélectionner le champs à filtrer par WFS-DescribeFeatureType
3- Écrire la valeur du filtre descriptif et/OU la zone géographique (ST_WITHIN seulement)
4- Afficher les résultats sur la carte (ou liste)
5- Exporter en GeoJSON ou CSV