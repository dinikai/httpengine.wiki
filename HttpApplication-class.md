# `HttpApplication`
`HttpApplication` represents an application. You need to call `HttpApplicationBuilder.Build()` to build application object:
```c#
var builder = new HttpApplicationBuilder(options);
var app = builder.Build();
```
Next we can run application with `Run()` method:
```c#
app.Run();
```

## Builder
`HttpApplicationBuilder` is a class for building `HttpApplication` with given options listed in `HttpApplicationBuilderOptions`:
* *Router* - the router associated with the application
* *Hosts* - hosts that the application will listen to
* *Layout* - default layout for the application
* *ResourcesDirectory* - directory where resources are located
* *PublicDirectory* - directory where public files are located
* *CacheControl* - cache control options
* *Handler* - handler parameter name for the application
* *ContentEncoding* - the encoding for the pages.

Any options that are not set will be set with the default options.