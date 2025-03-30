If you feel limited by the friendly methods of the basic Communicator methods (normally you shouldn't, I think. I believe I made it free enough) and are used to tinerking with the Newgrounds.IO API, you may opt to execute components manually.

This gives you full control over your requests and your responses, and if you REALLY know what you're doing you can even use any new functionality that is not yet in the core NGIO.NET library!

Do note that some of the friendly features and safeguards of the package may not be available to you when executing components directly, although many should still be OK.

To use this, you must access the Communicator the same way you'd do it when using the friendly, safeguarded methods: ``NGIONet.Engine.Comms``

All other requirements prior to using the Communicator remain.

The Unity Coroutine Communicator has two methods to send custom requests: ``SendRequest`` and ``SendRequestCoroutine``. Both accept almost the same kind of parameters. (Coroutine has an extra parameter that asks if you want to force Secure on all sent components.)

```cs
SendRequest(INgioComponentRequest[] components, Action<NgioServerResponse> callback, Session? forcedSession = null)
```

SendRequest uses the GameObject "vessel" to execute a Coroutine to handle the web request, while SendRequestCoroutine is a coroutine you can execute directly on another GameObject if you so wish.

That first argument (Components array) is indeed an array of Components, you create them using the ``new`` operator. They're all type-safe, so you can decide to create them with any parameters you see fit guiding yourself by [the Newgrounds.IO documentation](https://www.newgrounds.io/help/components/) on them. You can find a list of all the components NGIO.NET has properly defined on its own [API Reference](https://github.com/GlitchyPSIX/NGIO.NET/wiki/!-%E2%80%90-API-Reference-Index) (look for the Request namespaces).

The callback function provided to ``callback`` will call when the server executes the components and gets back to you with or without an error. You can see its API reference [here](https://github.com/GlitchyPSIX/NGIO.NET/wiki/newgroundsiodotnet.ngioserverresponse). The thing you may be looking for, however, is the Results array. There all component Responses will be present for each of your component requests. The responses are also documented in the API Reference.

The last argument is whether to use a specific Session object to execute the request. This is normally used internally (to fully fetch a pre-saved session, for instance), but there may be some use you want to give it if it's within reason of the Newgrounds API.