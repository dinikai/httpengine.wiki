## HttpApplication
`HttpApplication` represents an application. You need to call `HttpApplicationBuilder.Build()` to build application object:
```c#
var builder = new HttpApplicationBuilder(options);
var app = builder.Build();
```
Next we can run application with `Run()` method:
```c#
app.Run();
```