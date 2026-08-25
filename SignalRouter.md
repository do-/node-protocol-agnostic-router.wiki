`SignalRouter` is a [Router](Router) that listens to [system signals](https://nodejs.org/docs/latest/api/process.html#signal-events) and forwards event names to registered destinations.

It may appear to be just a needless cumbersome wrapper over the standard event handling, but indeed it do have some sense when using [`events-to-winston`](https://www.npmjs.com/package/events-to-winston) for general logging.

# Constructor

```js
const {SignalRouter} = require ('protocol-agnostic-router')

const router = new SignalRouter ({
    name: 'sig',
    logger: myLogger,
    handler: {
        signals : ['SIGTERM', 'SIGINT', 'SIGBREAK'],
        handler : myApp.onExit,
        once    : true
    },
/* OR
    handlers: [
      {
        signal  : 'SIGPIPE'
        handler : myApp.onBrokenPipe,
      },
      {
        signals : ['SIGFPE', 'SIGSEGV']
        handler : sig => console.log (sig + ' happened!'),
      },
    ],
*/
})

// add message processors here

router.listen ()
```
