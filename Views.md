Each view represents single HTML file that can be changed with template.

Let's make a view:
```c#
public class IndexView : View
{
    public string StringParameter { get; set; }

    public ModelFile GetView(ModelRequest request)
    {
        var file = File("file.html", request);
        return file;
    }
}
```
This view reads *file.html* file and returns it when called. Also it accepts *StringParameter* parameter.

To add the view to view list we need to call `HttpApplication.View<T>();` method:
```c#
app.View<IndexView>();
```