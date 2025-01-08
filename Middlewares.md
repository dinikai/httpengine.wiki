Middleware is intermediary between model and response, each middleware in a chain gets previous result (from model or middleware). For example:

`Router` --> `IndexModel` --> `CheckAuthMiddleware` --> `ClearCookiesMiddleware` --> `Client`

## Creating a middleware
```c#
class MyMiddleware : Middleware
{
    public override ModelResult OnRequest(ModelRequest request, ModelResult previous)
    {
        if (new Random().Next(100) > 50)
            return previous;
        else
            return Model.Skip();
    }
}
```
This useless middleware will be skip request with 50% chance. Let's enable it.
```c#
app.UseModel<IndexModel>().Middleware<MyMiddleware>();
```
Okay, let's figure out how it works. The request chain is:

`Router` --> `IndexModel` --> `MyMiddleware` --> `Client`

If we are lucky, middleware will pass us to page sended by `IndexModel`, else this model will be skipped and we will get 404 error.

## Common middlewares
We can enable middlewares for all models once if we need with `HttpApplication.AddMiddleware<T>()` method:
```c#
app.UseModel<IndexModel>();
app.UseModel<AboutModel>();

app.AddMiddleware<MyMiddleware>();
```
Now every request will be pass through `MyMiddleware` middleware.