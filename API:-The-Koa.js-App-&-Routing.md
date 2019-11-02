The main entry point is [index.js](https://github.com/tunapanda/swag/blob/master/server/index.js) this just sets up the app and environment and starts the koa server.

The [server.js](https://github.com/tunapanda/swag/blob/master/server/server.js) is where most of the koa.js set up lies.

The middleware is effectively loaded backwards, so the first middleware will run last.
The order at time of writing is

* Error Handler
* Commandline logger
* Body Parser (parses JSON)
* Authentication, add user to the session if an authorization token is present
* Routes are Loaded

# Routes

koa-router is used to create routes for urls/endpoints.

Each CRUD endpoint must have GET (Many), GET (Single), POST, PUT and DELETE methods implemented and tested.