## Phase 1.

- Nouveau prototype à développer dans IGO2Lib (https://github.com/infra-geo-ouverte/igo2-lib) : nouvel outil / menu IGO2Lib - Requête spatiale
- Appliquer l'analyse à une couche dans l'arborescence exposée en WFS et WMS 
- On va combiner les méthodes RuneTime Substitution des WMS dans MapServer avec une variable par champs à flitrer avec RegEx et utiliser les appels WFS seulement quand le WMS ne peut y répondre 
- À tester : filtre géographique en WKT par RUN TIME Substitution au WMS (http://mapserver.org/development/rfc/ms-rfc-118.html) pour performance et conserver la symbologie (limitation seulement en BD), si cette option n'est pas retenue, ce sera avec un WFS-GetFeature.
-     ** Penser à Proj4 pour reprojection (EPSG:3857) **
_(STEVE) pour simplicité j'utiliserais la projection de la carte pour les requetes WFS, donc exiger que le WFS supporte la projection de la carte_

Chronologie d'utilisation dans igo2 pour ce besoin :
- Sélectionner la couche à analyser dans le menu / outil Analyse spatiale d'Igo2Lib
- Sélectionner le champs à filtrer par WFS-DescribeFeatureType
- _(STEVE) Faire un getFeature max 50 features, pour obtenir des valeurs pour ce champ_
- Écrire _ou sélectionner_ la valeur du filtre descriptif et/OU la zone géographique (ST_WITHIN seulement)
_(STEVE)?? st-within ou st_intersect (pour geometry line ou polygon), ou les 2_
- Afficher les résultats sur la carte (ou liste)
- Exporter en GeoJSON ou CSV