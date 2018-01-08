The Default Port for the API is `8082`.
There is also a very simple web interface (`http://<proteus-host>:<port>/`) which shows all deployed processes and process instances.

For Java there are some examples in the [`eu.vicci.process.client.rest`](https://github.com/IoTUDresden/proteus/tree/master/bundles/utils/eu.vicci.process.client.rest/src/main/java/eu/vicci/process/client/rest/examples) package.
One Javascript example is in the [`eu.vicci.process.server`](https://github.com/IoTUDresden/proteus/blob/master/bundles/engine/eu.vicci.process.server/src/main/resources/web/js/app.js) project

# REST
PROtEUS supports a RESTful API, which allows you the deployment and execution of processes.
For a complete documentation of the API get the latest `vicci-runtime ` from [releases](https://github.com/IoTUDresden/proteus/releases). Start the runtime and visit `http://<proteus-host>:<port>/api/` in your browser.
The API description is done with the help of [Swagger](https://swagger.io/). This allows you to auto-generate all models for different languages. For this method you can download the API description file from `http://<proteus-host>:<port>/api/swagger.json`.   

If you want to receive updates or statechanges, read the [SSE](#sse-(server-sent-events)) part below.

# SSE (Server Sent Events)
[SSE](https://en.wikipedia.org/wiki/Server-sent_events) allows you to receive updates from the engine, such as `StateChangeMessages` or `EngineUpdates`.

For debug purposes you can also enter the addresses below in your browser.

## StateChanges
When process execution state changes (e.g. from `executing` to `executed`).

* `http://<proteus-host>:<port>/events/statechanges`  
 
   Get StateChanges from all processes.

* `http://<proteus-host>:<port>/events/statechanges/<process-instance-id>`   

   Get StateChanges only for the specified process instance.

## EngineUpdates
* `http://<proteus-host>:<port>/events/engineupdates/`   
   Get updates if a new process or process instance was deployed.