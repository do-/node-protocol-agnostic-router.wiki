`HttpRouter` is a [Router](Router) that listens to some [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) port and forwards incoming [response](https://nodejs.org/api/http.html#class-httpserverresponse) objects (including [requests](https://nodejs.org/api/http.html#class-httpclientrequest) as `.req` properties) to registered destinations.

# Constructor

```js
const {HttpRouter} = require ('protocol-agnostic-router')

const router = new HttpRouter ({
    name: 'HTTP Endpoint',
    logger: myLogger,    
    listen: {port: 8000},
//  server: ...
})

// add message processors here

router.listen ()
```

The only parameter here is the bag of options.

## Options
| Name | Description
| ----------| - 
| `listen` | options for the [`listen()`](https://nodejs.org/docs/latest/api/net.html#serverlistenoptions-callback) method. At least, the `port` should be set.
| `logger` | a [winston](https://github.com/winstonjs/winston) logger
| `name` | the name of this router to use in logs etc.
| `server` | options for the server [construstor](https://nodejs.org/docs/latest/api/net.html#netcreateserveroptions-connectionlistener). May be omitted.

## Events
| Name | Description
| ----------| - 
| `start` | emitted at the end of the `listen ()` method. [Tracker.LOGGING_DETAILS](https://github.com/do-/node-events-to-winston/wiki#details-declaration) have the `{listen}` format
| `finish` | emitted at the end of the `close ()` method

# Methods
## `listen ()`
Starts listening to incoming requests. For each of them, creates an [HttpRequestContext](HttpRequestContext) and feeds it to the first matching processor, following the basic [Router](Router) logic.

## `close ()`
This asynchronous method makes the router stop listening to incoming requests.