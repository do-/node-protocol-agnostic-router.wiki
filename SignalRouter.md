`SignalRouter` is a [Router](Router) that listens to [system signals](https://nodejs.org/docs/latest/api/process.html#signal-events) and forwards event names to registered destinations.

It may appear to be just a needless cumbersome wrapper over the standard event handling, but indeed it do have some sense when using `events-to-winston` for general logging.