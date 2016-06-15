# Argent Networking

The Argent engine utilises [Kryonet](https://github.com/EsotericSoftware/kryonet) to handle communications over network, however the engine supplies classes and annotations to make online implementation as painless as possible, allowing for variables to be replicated across all connected clients while maintaining integrity of the client data.

You can also specify methods to be invoked upon a few different conditions:
* On Change: When the variable is changed, it will be replicated to the specified target, default value
* On Tick: Replicated on every client tick (by default will be tied to framerate, and as such is discouraged)
* On Interval: Replicated when the specified interval has passed (preferred over On Tick), defaults to 1 second