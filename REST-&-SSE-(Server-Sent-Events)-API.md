# REST
PROtEUS supports a RESTful API, which allows you the deployment and execution of processes.
For a complete documentation of the API get the latest `vicci-runtime ` from [releases](https://github.com/IoTUDresden/proteus/releases). Start the runtime and visit `http://localhost:8082/api/` in your browser.
The API description is done with the help of [Swagger](https://swagger.io/). This allows you to auto-generate all models for different languages. For this method you can download the API description file from `http://localhost:8082/api/swagger.json`.   

If you want to receive updates or statechanges, read the [SSE](#sse-(server-sent-events)) part below.

# SSE (Server Sent Events)
[SSE](https://en.wikipedia.org/wiki/Server-sent_events) allows you to receive updates from the engine, such as `StateChangeMessages` or `EngineUpdates`.