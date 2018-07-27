There is 4 components implied into this cookbook:
1. Web mapping interface, hereafter refered as [IGO2 ](https://github.com/infra-geo-ouverte/igo2)
2. Mapping api (igo2-api), hereafter refered as [API ](https://github.com/infra-geo-ouverte/igo2-api)
3. Security gateway (Kong Gateway), hereafter refered as [Kong ](https://konghq.com/kong-community-edition/)
4. Google Developper Console, hereafter refered as [Dev Console](https://console.developers.google.com/)

Here my target setup for my developpements:
* IGO2 runnuing on localhost:4200
* API running on localhost:5000 with a sqlite as backend. 
* Kong running on a VirtualBox (from vagrant) on localhost:8000 & localhost:8001
* Dev Console with [People API ](https://developers.google.com/people/) activated  
* Dev Console with enabled [Credentials ](https://console.developers.google.com/apis/credentials)  : API key & OAuth 2.0 client IDs

## Installation:
* Follow this procedure for [IGO2](https://github.com/infra-geo-ouverte/igo2#installation-en)
* Follow this procedure for [API](https://github.com/infra-geo-ouverte/igo2-api#installation-en)
* Follow this procedure for [Kong by Vagrant](https://docs.konghq.com/install/vagrant/) or [Kong](https://docs.konghq.com/install/)
* (Optional!) Dashboard to have a UI for Kong admin's tasks. [Kong-dashboard ](https://github.com/PGBI/kong-dashboard)  or [Konga](https://pantsel.github.io/konga/)  or whatever dashboard managing kong.

## Setup for Dev Console:
1. Create you own project on [Dev Console](https://console.developers.google.com/apis/dashboard) if not already done.
2. Activate and enable Google People API 
3. On the dashboard, create into the Credentials section, an API key. **Keep it for IGO2 and API config.**
4. On the dashboard, create into the Credentials section, an OAuth Client ID. 
    * You will need to configure the Oauth Form (message to inform user that he will use google to get an autorization).
    * The type of application is a Web Application.
    * Google will provide you a client ID and Secret **Keep it for IGO2 and API config.** 
    * Edit this application to setup the Authorized JavaScript origins as http://localhost:4200 & http://localhost:5000 & http://localhost:8000, respectivly for IGO2, API and KONG. Do not set local IP as 192.x.x.x because Google API do not autorize these IP ranges



## Setup for Kong:
1. Start your Kong Instance (kong start). From a Windows machine, sometime, the Kong Backend (Postgresql) do not start. In this case `sudo service postgresql start -exec kong start`
1. Add Api and user and plugins.
2. OR
3. Use this [python script](https://gist.github.com/pelord/1aef893c90b7d5941f21c063fa0c8b20) to configurate your Kong. Important, the script will output 2 ids. Anonymous ID & Admin ID. Keep them to configure your API. 
4.Your can also retrieve user's id at : http://YOUR_KONG_IP:8001/consumers


## Setup for API:
1. Configure config.dev.json  with:
`{ "database": {"host": "localhost","dialect": "sqlite","storage": "./igo.db"},
    "server": {
        "port": 5000,
        "adminProfil": "admin",
        "jwtExpiration": "1h",
        "googleKey": "YOUR_API_KEY_FROM_GOOGLE_DEV_CONSOLE_CREDENTIAL",
        "userApi": {"host": "localhost","port": 8001},
        "plugins": ["logger","sanitizer","swagger"]
    },
    "test": {
      "admin": {
      "xConsumerId": "YOUR_ADMIN_ID_FROM_KONG",
      "xConsumerUsername": "admin"
      },
      "anonymme": {
        "xConsumerId": "YOUR_ANONYMOUS_ID_FROM_KONG",
        "xConsumerUsername": "anonymme"
        }
      } 
}
`
2. Intialize you sqlite container by running `npm run initDB`
3. You now have a sqlite containing default context (map) and some layers included.
4. Start the API with `npm start `


## Setup for IGO2:
1. Configure or append to config.json this section:
`{
      "auth": {
        "url": "/igo2/users",
        "tokenKey": "token_igo2",  
        "intern": {"enabled": false},
        "google": {
          "enabled": true,
          "apiKey": "YOUR_API_KEY_FROM_GOOGLE_DEV_CONSOLE_CREDENTIAL",
          "clientId": "YOUR_CLIENT_ID_GOOGLE_DEV_CONSOLE_CREDENTIAL" 
        }
      },
    "context": {
        "url": "/igo2",
        "defaultContextUri": "1"
      }
}
`
2. Note the the url that were set. /igo2 and /igo2/users . This is refering to the name of the API created into Kong. If your name differs, change it here!!!.
3. In a dev mode, setup or append to your proxy.conf.js : `    
    "/igo2": {
        "target": "http://YOUR_KONG_IP:8000",
        "changeOrigin": true,
        "secure": false,
        "logLevel": "debug"
          },`
4. npm start (Do not start on local IP as 192.x.x.x because Google API do not autorize these IP ranges. Use Localhost instead. 
4. Navigate to http://localhost:4200

