All models and maps in **httpengine** have a special queue by which they are called. Maps are called first, models called after maps. Maps and models are called in order of registering in application.
```c#
app.Map("/test", request => new("1")); // First in queue
app.MapGet("/test2", request => new("2")); // Second in queue

app.UseModel<IndexModel>(); // First in queue
app.UseModel<LoginModel>(); // Second in queue
app.UseModel<AboutModel>(); // Third in queue
```

## Route skipping
To skip current model or map and transfer control to other model or map you can use `Model.Skip()` method:
```c#
app.Map("/", request => Model.Skip()); // First in queue (will be skipped)
app.Map("/", request => new("Hello, world!")); // Second in queue (will be called)
```
Calling */* address will give us "Hello, world!" result because first map will be skipped.