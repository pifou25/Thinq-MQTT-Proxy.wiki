Welcome to the Thinq-MQTT-Proxy wiki!

my private reminder :) 

```
docker build -t thinq2mqtt .
docker run -ti --rm -e "TZ=Europe/Paris" -v=$PWD/state-example.json:/home/app/state.json thinq2mqtt init
docker run -e "TZ=Europe/Paris" --name thinq2mqtt -v=$PWD/state-example.json:/home/app/state.json thinq2mqtt
```

### Dockerfile
```
# the regular command line without argument is the entrypoint
ENTRYPOINT ["java","-jar","/home/app/thinq-mqtt-proxy.jar"]
# the default parameter for the programm is the command
CMD ["run"]
```