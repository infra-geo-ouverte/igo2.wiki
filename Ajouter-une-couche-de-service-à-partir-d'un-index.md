
L'exemple suivant permet de démontrer les capacités:
* https://infra-geo-ouverte.github.io/igo2/?context=addLayerFromIndex

### Requis
1. Une couche d'index source au format disponible
     * fichier (geojson...)
     * service wms ou wfs 
2. Dans cette couche d'index, deux champs d'informations
     * url (le nom n'importe pas) répondant à une logique constante.
     * un nom de champ possédant le nom de la couche à ajouter
3. Configurer la balise regex.geoservice afin de définir les règles de détection d'un geoservice (wms)
     * [config.json](https://github.com/infra-geo-ouverte/igo2/blob/master/src/config/config.json) 
     * OU   
     * [environment.ts](https://github.com/infra-geo-ouverte/igo2/blob/master/src/environments/environment.ts)
4. Ajouter des couches à partir de:
     * dans le résultat d'interrogation:

        ![image](https://github.com/infra-geo-ouverte/igo2/assets/7397743/72256273-464a-4633-b193-7fbcd94aa0a7)

     * OU

     * Dans la vue tabulaire (disponible pour les sources wfs ou fichiers)
        
        ![image](https://github.com/infra-geo-ouverte/igo2/assets/7397743/185757a7-6dd6-4af6-8df1-b448a7dd7858)



**IMPORTANT: Disponible dans la version 1.15.4 et +**
