Raccourcis:
* [Objectifs](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#objectif)
* [Méthode](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#m%C3%A9thode)
   * [1. Ajouter à la section 'map' du mapfile](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#1-ajouter-%C3%A0-la-section-map-du-mapfile)
   * [2-Ajouter à la WEB/metadata 'map' du mapfile](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#2-ajouter-%C3%A0-la-webmetadata-map-du-mapfile)
   * [3. Ajouter pour chaque couche](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#3-ajouter-pour-chaque-couche)
   * [4. Création/édition du fichier gabarit parent](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#4-cr%C3%A9ation%C3%A9dition-du-fichier-gabarit-parent-gabaritshtmlhtml-ou-jsonjson-ou-)

* [Exemple complet](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#2-exemple-complet)
   * [1. MAPFILE](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#mapfile)
   * [2. TEMPLATE HTML](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#template-html)
   * [3. TEMPLATE HTML (include)](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#template-html-include)
   * [4. TEMPLATE JSON](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#template-json)
* [Exemples d'appels](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#exemples-dappels)
* [Références](https://github.com/infra-geo-ouverte/igo2/wiki/Approche-multi-template-par-layer-[UMN-Mapserver]#références)




# Objectif:
Permettre au diffuseur de données WMS utilisant Mapserver de pouvoir ajouter un type de gabarit à son "offre de service" tout en étant en mesure de conserver les gabarits existants (exemple de gabarit html pour : desktop et ArcGIS). 


Exemple sans approche multi-gabarits:
Service_source_origine.map
* couche1.map  ==> template_couche1.html
* ...
* coucheN.map  ==> template_coucheN.html

Exemple AVEC approche multi-gabarits:
Service_source_modifie.map
* couche1.map  ==> gabarit_parent.html ou/et gabarit_json.json ou/et gabarit_gml.gml ou/et gabarit_custom.custom
* ... 
* coucheN.map  ==> gabarit_parent.html ou/et gabarit_json.json ou/et gabarit_gml.gml ou/et gabarit_custom.custom


### Avantages:

1. Possibilité de contrôler plusieurs formats de gabarits par couche wms
2. Possibilité de créer des formats maison
3. Possibilité de créer des tableaux de données en adoptant un comportement par enregistrement


### Désavantages:

1. Lisibilité réduite (en édition), par contre, la simplification est possible par la présence d'include dans les gabarits (optionnels)
2. Mapserver redirige tout les getfeatureinfo vers un gabarit parent.
3. (À valider) Les includes JSON ne semble pas fonctionner.

# Méthode 
## 1. Ajouter à la section 'map' du mapfile:
    OUTPUTFORMAT
        NAME 'html'
        DRIVER 'TEMPLATE’
        MIMETYPE 'text/html' # nom d'appel du format dans l'url wms : ...&INFO_FORMAT=text/html&...
        FORMATOPTION "FILE=../gabarits/html.html"
    END
    OUTPUTFORMAT
        NAME 'json'
        DRIVER 'TEMPLATE'
        MIMETYPE 'application/json'  # nom d'appel du format dans l'url wms : ...&INFO_FORMAT=application/json&...
        FORMATOPTION "FILE=../gabarits/json.tmpl"
    END
    OUTPUTFORMAT
        NAME 'custom'
        DRIVER 'TEMPLATE'
        MIMETYPE 'custom'  # nom d'appel du format dans l'url wms : ...&INFO_FORMAT=custom&...
        FORMATOPTION "FILE=../gabarits/custom.tmpl" # Extension permises: http://mapserver.gis.umn.edu/mapfile/template.html#notes
    END
## 2. Ajouter à la WEB/metadata 'map' du mapfile:
Cette section permet à Mapserver de tolérer/laisser passer ces formats.
    
    "wms_getfeatureinfo_formatlist" "application/json,text/html" # ou n'importe quel nom créé

## 3. Ajouter pour chaque couche:
Activer la balise pour qu’elle soit interrogeable. La valeur n'est pas obligatoirement fixé à 'void'. Peut être n'importe quelle valeur. Pourvu que la balise TEMPLATE soit non vide.

    TEMPLATE "void"  # Mapserver redirigera vers le bon gabarit selon le INFO_FORMAT spécifié dans l’url

## 4. Création/édition du fichier gabarit parent ../gabarits/html.html ou json.json ou …
Syntaxe légèrement différente. Voir : 
[http://mapserver.gis.umn.edu/output/template_output.html](http://mapserver.gis.umn.edu/output/template_output.html)

La logique est que Mapserver appelle le bon template selon le INFO_FORMAT spécifié dans l’url. Il filtre le gabarit et dès qu’il retrouve le nom du layer dans la section [resultset layer="nom_layer_mapserver"], il exécute cette section jusqu’au moment où il rencontre la balise de fermeture [/resultset]
Par la suite, pour chaque enregistrement rencontré (tributaire de l’attribut FEATURE_COUNT), il répète le contenu situé entre les deux balises suivantes :  [feature]    [/feature]
La syntaxe est donc la suivante:

    [resultset layer="nom_layer_mapserver "]  # Filtrage selon le bon layer.
        # contenu à répéter une seule fois (exemple, en-tête de tableau)
        [feature]
            # contenu à répéter pour chaque enregistrement (selon le FEATURE_COUNT)
        [/feature]
            # contenu à répéter une seule fois (exemple, pied de tableau).
    [/resultset]

# 2. Exemple complet:

### MAPFILE

    MAP
        NAME                        "multi_template"
        STATUS                      ON
        RESOLUTION                  96
        DEFRESOLUTION               96
        SIZE                        800 600
        MAXSIZE                     9999
        
        IMAGECOLOR                  254 254 254
        IMAGETYPE                   "PNG24"
        
        OUTPUTFORMAT
          NAME 'html'
          DRIVER 'TEMPLATE'
          MIMETYPE 'text/html'
          FORMATOPTION "FILE=gabarits/html.html"
        END
        OUTPUTFORMAT
          NAME 'json'
          DRIVER 'TEMPLATE'
          MIMETYPE 'application/json'
          FORMATOPTION "FILE=gabarits/json.tmpl" # Extension permises: http://mapserver.gis.umn.edu/mapfile/template.html#notes
        END
                
        OUTPUTFORMAT
          NAME                  "png"
          DRIVER                "AGG/PNG"
          EXTENSION             "png"
          FORMATOPTION          "INTERLACE=OFF"
          IMAGEMODE             "RGBA"
          MIMETYPE              "image/png"
        END
        OUTPUTFORMAT
          NAME 					"png8"
          DRIVER 				"AGG/PNG"
          EXTENSION 			"png"
          FORMATOPTION 			"QUANTIZE_FORCE=ON"
          FORMATOPTION 			"QUANTIZE_COLORS=256"
          FORMATOPTION 			"INTERLACE=OFF"
          IMAGEMODE 			"RGBA"
          MIMETYPE 				"image/gif"
        END
        
        CONFIG PROJ_LIB                    "proj"
        
        PROJECTION
          "init=epsg:3857"
        END
        
        EXTENT -12286926 5349502 -3253528 9473700
        UNITS METERS
        
        FONTSET                 "polices/polices.list"
        SYMBOLSET               "symboles/symboles_globales.sym"

        
        WEB
         IMAGEPATH 							"/tmp/"
         IMAGEURL 							"/ms_tmp/"
         TEMPLATE "www.perdu.com"
          METADATA
              "wms_name"                      "multi_template"
              "wms_title"                     "multi_template"
              "wms_abstract"                  "multi_template"
              "wms_enable_request"            "*"
              "ows_enable_request"            "*"
              "wms_server_version"            "1.1.1"
              "wms_srs"                       "EPSG:3798 EPSG:3799 EPSG:42105 EPSG:4326 EPSG:4269 EPSG:32198 EPSG:3857"
              "ows_srs"                       "EPSG:3798 EPSG:3799 EPSG:42105 EPSG:4326 EPSG:4269 EPSG:32198 EPSG:3857"
              "ows_extent"					  "24097 99692 1267892 753284" 
              "wms_format"                    "image/png"
              "wms_feature_info_mime_type"    "text/html"
              "wms_encoding"                  "UTF-8"
              "wms_onlineresource"			  "http://localhost:8080/cgi-bin/mapserv?map=/sqlite/sqlite_1_m.map"
              "wms_getfeatureinfo_formatlist" "application/json,text/html"
        
          END
        END
        
        LEGEND
            IMAGECOLOR          255 255 255
            KEYSIZE             30 15
            STATUS              ON
            POSITION 			LR
            LABEL
                TYPE 			BITMAP
        		SIZE 			8
        		COLOR 			0 0 0
        		FONT			arial
            END
        END
  
        
        LAYER
        	NAME 				"exemple_gabarit_parent_AVEC_comportement_par_geometrie"
        	TYPE 				LINE
        	STATUS				OFF
        	CONNECTIONTYPE OGR
        	CONNECTION "spatialite.sqlite"
        	DATA "data"
        	PROJECTION
        	  "init=epsg:3857"
        	END
        	TEMPLATE 'void'
        	METADATA
        		"wms_name"          			"exemple_gabarit_parent_AVEC_comportement_par_geometrie"
        		"wms_title"         			"exemple_gabarit_parent_AVEC_comportement_par_geometrie"
        		"wms_srs"           			"EPSG:3857"
        		"gml_featureid"                     "ogc_fid"
        		"gml_include_items" 			"field1,field2,field3"
        		"wms_include_items" ""
            END
        	TOLERANCE 3
            CLASS NAME "exemple_gabarit_parent_AVEC_comportement_par_geometrie" STYLE WIDTH 2 COLOR 255 0 0 END END
		END
        
        LAYER
        	NAME 				"exemple_gabarit_parent_sans_comportement_par_geometrie"
        	TYPE 				LINE
        	STATUS				OFF
        	CONNECTIONTYPE OGR
        	CONNECTION "spatialite.sqlite"
        	DATA "data"
        	PROJECTION
        	  "init=epsg:3857"
        	END
        	TEMPLATE 'void'
        	METADATA
        		"wms_name"          			"exemple_gabarit_parent_sans_comportement_par_geometrie"
        		"wms_title"         			"exemple_gabarit_parent_sans_comportement_par_geometrie"
        		"wms_srs"           			"EPSG:3857"
        		"gml_featureid"                          "ogc_fid"
        		"gml_include_items" 			"field1,field2,field3"
        		"wms_include_items" ""
            END
        	TOLERANCE 3
            CLASS NAME "exemple_gabarit_parent_sans_comportement_par_geometrie" STYLE WIDTH 2 COLOR 255 0 0 END END
		END   
        
        LAYER
        	NAME 				"exemple_include_dans_parent"
        	TYPE 				LINE
        	STATUS				ON
        	CONNECTIONTYPE OGR
        	CONNECTION "geopackage.gpkg"
        	DATA "data"
        	PROJECTION
        	"init=epsg:3857"
        	END
        	TEMPLATE 'void'
        	METADATA
        
        		"wms_name"          			"exemple_include_dans_parent"
        		"wms_title"         			"exemple_include_dans_parent"
        		"wms_srs"           			"EPSG:3857"
        		"gml_featureid"                          "ogc_fid"
        		"gml_include_items" 			"field1,field2,field3"
        		"wms_include_items" ""
            END
        	TOLERANCE 3
			CLASS NAME "exemple_include_dans_parent" STYLE WIDTH 2 COLOR 255 0 0 END END
        END
		
        LAYER
        	NAME 				"sans_getfeatureinfo"
        	TYPE 				LINE
        	STATUS				ON
        	CONNECTIONTYPE OGR
        	CONNECTION "geopackage.gpkg"
        	DATA "data"
        	PROJECTION
        	"init=epsg:3857"
        	END
        	# TEMPLATE 'void'
        	METADATA
        
        		"wms_name"          			"sans_getfeatureinfo"
        		"wms_title"         			"sans_getfeatureinfo"
        		"wms_srs"           			"EPSG:3857"
        		"gml_featureid"                          "ogc_fid"
        		"gml_include_items" 			"field1,field2,field3"
        		"wms_include_items" ""
            END
        	TOLERANCE 3
			CLASS NAME "sans_getfeatureinfo" STYLE WIDTH 2 COLOR 255 0 0 END END
        END
		
        LAYER
        	NAME 				"avec_getfeatureinfo_sans_etre_gere_dans_le_gabarit_parent"
        	TYPE 				LINE
        	STATUS				ON
        	CONNECTIONTYPE OGR
        	CONNECTION "geopackage.gpkg"
        	DATA "data"
        	PROJECTION
        	"init=epsg:3857"
        	END
        	# TEMPLATE 'void'
        	METADATA
        
        		"wms_name"          			"avec_getfeatureinfo_sans_etre_gere_dans_le_gabarit_parent"
        		"wms_title"         			"avec_getfeatureinfo_sans_etre_gere_dans_le_gabarit_parent"
        		"wms_srs"           			"EPSG:3857"
        		"gml_featureid"                          "ogc_fid"
        		"gml_include_items" 			"field1,field2,field3"
        		"wms_include_items" ""
            END
        	TOLERANCE 3
			CLASS NAME "avec_getfeatureinfo_sans_etre_gere_dans_le_gabarit_parent" STYLE WIDTH 2 COLOR 255 0 0 END END
        END		
		
    END


### TEMPLATE HTML
Nom du fichier présenté: html.html

    // MapServer Template
      <html>
      <head>
      <link rel="stylesheet" href="style.css" type="text/css" />
    <meta http-equiv="content-type" content="text/html; charset=UTF8"></meta>
    
    <style></style>
      <head><title>[Services web]</title>
        <!-- PARAM IMPORTANT POUR POUVOIR LOADER CORRECTEMENT SOUS ARC-->
    	<meta http-equiv="x-ua-compatible" content="IE=9"></meta>
    	<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
    	<style>
      body {
        padding-top: 10px;
    	padding-left: 10px;
    	padding-right: 10px;
    	padding-bottom: 10px;
      }
      @media (max-width: 980px) {
        body {
          padding-top: 0;
        }
      }
      .page-break {
        page-break-before: always;
    }
    
      hr {
        display: block;
        margin-top: 0.5em;
        margin-bottom: 0.5em;
        margin-left: auto;
        margin-right: auto;
        border-style: inset;
        border-width: 3px;
    }
    </style>
    
    
      </head>
      <body>
    
    [resultset layer="exemple_gabarit_parent_sans_comportement_par_geometrie"]
    [feature]
    <table id = 'TBL_initial' class="table table-striped" >
          <thead>
              <tr>
                <th width='20%'>field1:</th>
                <th width='10%'>field2: </th>
                <th width='10%'>field3: </th>
                <th width='20%'>field4: </th>
                <th width='20%'>field5: </th>
              </tr>
          </thead>
          <tbody>
    		
    <tr><td>[field1]</td><td>[field2]</td><td>[field3]</td><td>[field4]</td><td>[field5]</td></tr>
        </tbody>
        </table>
    [/feature]
    [/resultset]
    
    [resultset layer="exemple_gabarit_parent_AVEC_comportement_par_geometrie"]
    <table id = 'TBL_initial' class="table table-striped" >
          <thead>
              <tr>
                <th width='20%'>field1:</th>
                <th width='10%'>field2: </th>
                <th width='10%'>field3: </th>
                <th width='20%'>field4: </th>
                <th width='20%'>field5: </th>
              </tr>
          </thead>
          <tbody>
    		[feature]
    		    <tr><td>[field1]</td><td>[field2]</td><td>[field3]</td><td>[field4]</td><td>[field5]</td></tr>
    		[/feature]
        </tbody>
        </table>
    [/resultset]
    [resultset layer="exemple_include_dans_parent"][feature][include src="gabarits/exemple_include_dans_parent.html"][/feature][/resultset]
     </body>
    <html>

### TEMPLATE HTML (include) 
Nom du fichier présenté: exemple_include_dans_parent.html

    \\MAPSERVER TEMPLATE
    <table id = 'TBL_initial' class="table table-striped" >
          <thead>
              <tr>
                <th width='20%'>field1:</th>
                <th width='10%'>field2: </th>
                <th width='10%'>field3: </th>
                <th width='20%'>field4: </th>
                <th width='20%'>field5: </th>
    
    
              </tr>
          </thead>
          <tbody>
             <tr><td>[field1]</td><td>[field2]</td><td>[field3]</td><td>[field4]</td><td>[field5]</td></tr>
        </tbody>
    </table>


### TEMPLATE JSON
Nom du fichier présenté: json.tmpl

    \\ MapServer Template
    
    {
    
    
    [resultset layer=exemple_gabarit_parent_sans_comportement_par_geometrie]
    "type": "FeatureCollection",
    "name": "donnees",
    "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:EPSG::3857" } },
    "features": [
    [feature trimlast=","]
    
    
    { "type": "Feature",
     "properties": { 
     "field1": "[field1]", 
     "field2": "[field2]", 
     "field3": "[field3]", 
     "field4": "[field4]", 
     "field5": "[field5]" ,
     "url_ref":  "http://www.perdu.com/"},
      "geometry": { 
     "type": "LineString", 
     "coordinates": [[shpxy xh="[" yf="]" cs="," precision=15] ] } },
    
    
    [/feature]
    
    ]
    
    
      [/resultset]
      
      
      
      
    [resultset layer=exemple_gabarit_parent_AVEC_comportement_par_geometrie]
    "type": "FeatureCollection",
    "name": "donnees",
    "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:EPSG::3857" } },
    "features": [
    [feature trimlast=","]
    
    
    { "type": "Feature",
     "properties": { 
     "field1": "[field1]", 
     "field2": "[field2]", 
     "field3": "[field3]", 
     "field4": "[field4]", 
     "field5": "[field5]" ,
     "url_ref":  "http://www.perdu.com/"},
     "geometry": { 
     "type": "Point", 
     "coordinates": [[shpxy centroid=true]]  } },
    
    
    [/feature]

    ]


    [/resultset]
  
  
    }




# Exemples d'appels:

https://ws.mapserver.transports.gouv.qc.ca/swtq?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetFeatureInfo&BBOX=-7993532.31452932488173246,5748564.07200030609965324,-7764019.79204700607806444,6069813.39767392352223396&CRS=EPSG:3857&WIDTH=673&HEIGHT=942&LAYERS=histo_stations_meteoroutieres&STYLES=&FORMAT=image/png&QUERY_LAYERS=histo_stations_meteoroutieres&INFO_FORMAT=text/html&I=331&J=435&FEATURE_COUNT=10

https://ws.mapserver.transports.gouv.qc.ca/swtq?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetFeatureInfo&BBOX=-7993532.31452932488173246,5748564.07200030609965324,-7764019.79204700607806444,6069813.39767392352223396&CRS=EPSG:3857&WIDTH=673&HEIGHT=942&LAYERS=histo_stations_meteoroutieres&STYLES=&FORMAT=image/png&QUERY_LAYERS=histo_stations_meteoroutieres&INFO_FORMAT=application/json&I=331&J=435&FEATURE_COUNT=10


## Références:
* http://mapserver.gis.umn.edu/output/template_output.html
* http://mapserver.gis.umn.edu/mapfile/template.html
* http://osgeo-org.1560.x6.nabble.com/Multi-template-td5317599.html
* Service d'essai: https://ws.mapserver.transports.gouv.qc.ca/swtq?service=wms&request=getcapabilities
* Layer d'essai: histo_stations_meteoroutieres
