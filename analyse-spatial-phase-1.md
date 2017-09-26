## Phase 1.

- Nouveau prototype à développer dans IGO2Lib (https://github.com/infra-geo-ouverte/igo2-lib) : nouvel outil / menu IGO2Lib - Requête spatiale
- Appliquer l'analyse à une couche dans l'arborescence exposée en WFS et WMS 
- On va combiner la méthode "Support Vendor-Specific OGC FILTER" (http://mapserver.org/development/rfc/ms-rfc-118.html et https://github.com/dmorissette/mapserver/commit/5d56f681ee57fd640a5338972f2d601fb0ee1517) des WMS dans MapServer avec une variable par champs à filtrer et utiliser les appels WFS seulement quand le WMS ne peut pas répondre au besoin (donnée brute) 
- **_ pour simplicité on devrait utiliser la projection de la carte pour les requetes WFS, donc exiger que le WFS supporte la projection de la carte (Penser à Proj4 pour reprojection (EPSG:3857)_

Chronologie d'utilisation dans igo2 pour ce besoin :
- Sélectionner la couche à analyser dans le menu / outil Analyse spatiale d'Igo2Lib
- Sélectionner le champs à filtrer par WFS-DescribeFeatureType
- Faire un getFeature max 50 features, pour obtenir des valeurs pour ce champ
- Écrire _ou sélectionner_ la valeur du filtre descriptif et/OU la zone géographique par OGC Filter
- Afficher les résultats sur la carte (ou liste :WFS)
- Exporter en GeoJSON ou CSV (WFS)

Première proposition de fitrage attributaire (2017-09-26) [URL](https://github.com/pelord/AttributeFilter/blob/master/OutilFiltrage_170831_v1.png):
![Schema filtre](https://github.com/pelord/AttributeFilter/blob/master/OutilFiltrage_170831_v1.png)
