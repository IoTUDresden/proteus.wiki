# Vicci Runtime

## Configuration

+ `PROTEUS_WAMP_PORT`

   Defines the port for the WAMP connection.   
   Default: `8081`

+ `PROTEUS_WAMP_NAMESPACE`

   Defines the namespace for the WAMP connection.   
   Default: `vicciWs`
+ `PROTEUS_WAMP_REALM_NAME`

   Default: `vicciRealm`
+ `PROTEUS_LOG_LEVEL`

   Defines the log level.
   Default: `debug`
+ `PROTEUS_DEVICES`

   List devices, which are connected to the peer, separated by `,`.
   Leave empty or comment out, if no devices connected, or controlled by this peer.    
   Example: `PROTEUS_DEVICES = proteus_turtle_move_1, homematic_dimmer_dimmer_1, homematic_keymatic_keymatic_1`

+ `PROTEUS_SUPER_PEER_IP`

   The runtime will act as a peer if the ip to a SuperPeer   
   is set. Comment out or delete to let the runtime act      
   as SuperPeer.      
+ `PROTEUS_IP_FILTER`

   This is used to check for the correct (local) IP address, since "Inet4Address.getLocalHost().getHostAddress()" may return the wrong address, cause the host can have more than one network interface.                                  
                                                                
   The filter will be used like the following:                  
    ```java                                                            
    String candidate = "10.5.x.x.x";                            
    candidate.startsWith(ipFilter);  
    ```	
   	                                                            
   An example for a local address filter would be `192.168`   
+ `OPENHAB_URI`

   TODO
+ `ELASTICSEARCH_HOST`

   TODO
+ `START_CEP_ENGINE`

   TODO
+ `FEEDBACK_CONTEXT_URI`

   TODO
+ `DEPLOY_EXISTING_PROCESSMODELS`

   TODO

# Docker Image

[![docker status image](http://dockeri.co/image/iotudresden/vicci-runtime)](https://hub.docker.com/r/iotudresden/vicci-runtime/)

PROtEUS Vicci-Runtime is also available in the [Docker Hub](https://hub.docker.com/r/iotudresden/vicci-runtime/).
The following is a simple example, how to use it:
Create a file named `docker-compose.yml` with the content below. In the same directory execute `docker-compose up`.
Docker will pull the image from the Docker Hub and start it. PROtEUS should now be available on the local machine on the specified port.

For more information about the environment variables, see the details under [Vicci Runtime](#configuration).

```
version: '2'

services:

  proteus:
    image: iotudresden/vicci-runtime
    container_name: vicci-runtime
    environment:
      PROTEUS_WAMP_PORT: 8081
      PROTEUS_WAMP_NAMESPACE: vicciWs
      PROTEUS_WAMP_REALM_NAME: vicciRealm
      # PROTEUS_LOG_LEVEL: debug
      # PROTEUS_DEVICES:  
      # PROTEUS_SUPER_PEER_IP: localhost
      PROTEUS_IP_FILTER: 1
      # ELASTICSEARCH_HOST: 172.17.0.1:9200
      # OPENHAB_URI: http://localhost:8080
      # START_CEP_ENGINE: true
      # FEEDBACK_CONTEXT_URI: http://localhost:9000/contexts/2048
      # FEEDBACK_SERVICE_URI: http://localhost:9000
      # DEPLOY_EXISTING_PROCESSMODELS: false

    ports:
      - "8081:8081"
```