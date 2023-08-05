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
    
    public ModelResult OnRequest(ModelRequest request)
    {
        return new(File("index.html", request));
    }
}
```
In constructor we have set list of routes. If we leave routes empty, model will be called anyway.<br>
Any model must have `OnRequest` method that called when user requests any of routes. In example we calling `File` method, that open a file from public directory, applies an layout and returns array of bytes.