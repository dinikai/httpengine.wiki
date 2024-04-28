## Models
Every page represented as model. We can inherit `Model` class to create new page:
```c#
class IndexModel : Model
{
    public IndexModel()
    {
        Routes = new()
        {
            "/",
            "/index"
        };
    }
    
    public override ModelResult OnRequest(ModelRequest request)
    {
        var view = View<IndexView>();
        view.StringParameter = "Hello, world!";
        return new ModelResult(view.GetView(request));
    }
}
```
In constructor we have set list of routes. If we leave routes empty, model will be called anyway. Any model may override `OnRequest` method that called when user requests any of routes.

In this example we got an view via `View` method and returned view result. Also we passed a string parameter to a view.

## Enabling a model
To make the model enabled you need to add it to model list at `HttpApplication` class via `UseModel<T>()` method:
```c#
app.UseModel<IndexModel>();
```

After this moves we can call our model by making a request to */index* or */* address.