# Thinq2Mqtt

Cette image pour Docker n'est pas à proprement parler un plugin Jeedom mais une librairie pour connecter les appareils LG (de l'API v2 de la marque) avec un broker MQTT.

## Guide de l'installation pour Jeedom

### Prérequis

* Docker : il s'agit d'un container Docker, il faut donc l'avoir installé. Soit via le **plugin officiel Jeedom Docker Management**, soit sur un autre appareil.
* MQTT : le container fait 'proxy' et renvoie les messages vers un broker MQTT, il faut donc également ce broker: soit via l'un des plugins Jeedom disponible - **jMQTT**, **MQTT Manager** ... en ayant bien activé l'installation de MQTT en local, ou bien alors soit via un autre container Docker mqtt (par exemple [Eclipse-Mosquitto](https://hub.docker.com/_/eclipse-mosquitto))

## Initialisation

Via l'éditeur de fichier de Jeedom (Réglages / Système / Editeur de Fichiers), créer le fichier state.json par défaut:
```
html/plugins/docker2/data/config/thinq2mqtt/state.json
```

Coller ce contenu en modifiant les valeurs correspondant à votre broker MQTT: l'URL `pubMqttServer`, le `pubUserName` et `pubPassword`
```
{
    "region": "fr-FR",
    "countryCode": "FR",
    "pubMqttServer": "tcp://mqtt:1883",
    "langCode": "fr-FR",
    "certSource": "Use Cloud Service",
    "pubClientId": "thinq",
    "pubMqttTopic": "thinq",
    "pubUserName": "mqtt",
    "pubPassword": "TopSecretPW",
    "pubMqttLWTTopic": "thinq/LWT",
    "pollTime": 30
}
```

Démarrer une 1ère fois le container en SSH pour l'initialisation : 
```
docker run -ti --rm -e "TZ=Europe/Paris" -v=/var/www/html/plugins/docker2/data/config/thinq2mqtt/state.json:/home/app/state.json pifou25/thinq2mqtt init
```

Le container affiche beaucoup de log, et puis une URL (fr.m.lgaccount.com/spx/login/signIn? ...) et il demande une _autre_ URL:
```
Enter the URL you are redirected to after logging in
```
_Comme d'habitude_, il faut copier l'URL dans un navigateur, s'identifier sur le compte LGAccount, qui redirige vers une autre URL, et copier / coller cette dernière directement dans le SSH du container Docker qui attend toujours.

Fin de l'initialisation.

## Démarrage normal

Une fois l'initialisation terminée, il faut lancer le container en mode normal, toujours à partir du répertoire contenant le fichier state.json:
```
docker run -e "TZ=Europe/Paris" -d --name thinq2mqtt -v=/var/www/html/plugins/docker2/data/config/thinq2mqtt/state.json:/home/app/state.json pifou25/thinq2mqtt
``` 

Et voilà ! Le container se connecte à la fois au cloud LG et à votre broker MQTT et publie des messages. Vous pouvez voir ses logs en SSH avec cette commande: `docker logs thinq2mqtt` ou bien dans le plugin `Docker Management` onglet équipement, bouton `Log conteneur`.

## Reste à faire...

Il s'agit ensuite de créer le bon template dans le plugin Jeedom MQTT de votre choix pour piloter les appareils.

Pour MQTT je conseille d’installer sur votre propre pc Windows [MQTT-explorer](http://mqtt-explorer.com/) et le connecter sur votre broker MQTT, il va surveiller en direct tout ce qui passe.