# Vicci Runtime

+ Download the latest runtime from [Releases](https://github.com/IoTUDresden/proteus/releases).   
Depending on your OS either run `vicci-runtime.bat` or `vicci-runtime.sh`. Configuration is done in the `server.conf` file.
+ If you want to run the runtime in a container environment (like Docker), you can start the runtime with: `vicci-runtime -container`.   
All config settings can now be defined as environment variables. See the [Docker example](#simple-docker-example).

## Configuration

+ `PROTEUS_WAMP_PORT`

   Defines the port for the WAMP connection.   
   Default: `8081`

+ `PROTEUS_WAMP_NAMESPACE`

   Defines the namespace for the WAMP connection.   
   Default: `vicciWs`

+ `PROTEUS_WAMP_REALM_NAME`

   Default: `vicciRealm`

+ `PROTEUS_LOG_LEVEL`  (optional)

   Defines the log level.
   Default: `debug`

+ `PROTEUS_HTTP_PORT` (otional)

   The port for the HTTP/REST interface of proteus.
   Default: `8082`

+ `PROTEUS_DEVICES`  (optional)

   List devices, which are connected to the peer, separated by `,`.
   Leave empty or comment out, if no devices connected, or controlled by this peer.    
   Example: `PROTEUS_DEVICES = proteus_turtle_move_1, homematic_dimmer_dimmer_1, homematic_keymatic_keymatic_1`

+ `PROTEUS_SUPER_PEER_IP`  (optional)

   The runtime will act as a peer if the ip to a SuperPeer   
   is set. Comment out or delete to let the runtime act      
   as SuperPeer.

+ `PROTEUS_IP_FILTER`

   This is used to check for the correct (local) IP address, since "Inet4Address.getLocalHost().getHostAddress()" may
   return the wrong address, cause the host can have more than one network interface.                                  
                                                                
   The filter will be used like the following:                  
    ```java                                                            
    String candidate = "10.5.x.x.x";                            
    candidate.startsWith(ipFilter);  
    ```	
   	                                                            
   An example for a local address filter would be `192.168`
 
+ `OPENHAB_URI` (optional)

   OpenHAB Remote Address.

+ `ELASTICSEARCH_HOST` (optional)

   Elasticsearch Metrics Reporting:   
   Docker Network used. Default Lab settings: `172.17.0.1:9200`   
   Also be sure to set the same date on elasticSearch host and on vicci runtime host.

+ `START_CEP_ENGINE` (optional)

   Event processing.                                     
   If enabled, events can be received from openhab (if enabled) and are pushed to
   eventprocessing, which can trigger process for certain rules.

+ `DEPLOY_EXISTING_PROCESSMODELS` (optional)

   If set to false, existing model files will be removed from server at startup.   
   If set to true, exisiting model files will be deployed at startup (not implemented yet).   
   Note: If set to true, existing model files will not be overidden by processes which are newer and have the same process 
   id. This can lead to unexpected behavior.   
   Default: `false`

+ `FEEDBACK_CONTEXT_URI` (optional)

   Sets the context URI for the [Feedback-Service Context](https://github.com/IoTUDresden/feedback-service).
   If no context is set, [Compensation](https://github.com/IoTUDresden/proteus/wiki/Compensation) will not work.   
   Example: `FEEDBACK_CONTEXT_URI = http://localhost:9000/contexts/2048`

+ `FEEDBACK_SERVICE_URI` (optional)

   Sets the URI for the the [Feedback-Service](https://github.com/IoTUDresden/feedback-service).
   If no URI is set, [Compensation](https://github.com/IoTUDresden/proteus/wiki/Compensation) will not work.   
   Example: `FEEDBACK_CONTEXT_URI = http://localhost:9000`

# Docker Image

[![docker status image](http://dockeri.co/image/iotudresden/vicci-runtime)](https://hub.docker.com/r/iotudresden/vicci-runtime/)

PROtEUS Vicci-Runtime is also available in the [Docker Hub](https://hub.docker.com/r/iotudresden/vicci-runtime/).
The following is a simple example, how to use it:
Create a file named `docker-compose.yml` with the content below. In the same directory execute `docker-compose up`.
Docker will pull the image from the Docker Hub and start it. PROtEUS should now be available on the local machine on the specified port.

For more information about the environment variables, see the details under [Vicci Runtime](#configuration).

## Simple Docker Example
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