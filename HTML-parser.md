The view's `File (string)` method returns an instance of `ModelFile` class that provides a different ways to parse **HTML** file:

## `ParseView (Dictionary<string, object>)`
`ParseView` method parses file by replacing special tags. For example, this HTML file:
```html
<h1>@tag;</h1>
```
will be parsed by this code:
```c#
var file = File("file.html", request);
file.ParseView(new()
{
    ["tag"] = DateTime.Now
});
```
Result:
```html
<h1>04/28/2024 09:54:24</h1>
```

## `GetSection (string, Dictionary<string, object>)`
Sections example in HTML code:
```html
<ul>
    @listElements;
</ul>

!==element;
<li>$content;</li>
==!
```

```c#
var file = File("file.html", request);

string listElements = "";
for (int i = 0; i < 5; i++)
{
    listElements += file.GetSection("element", new()
    {
        ["content"] = i
    });
}

file.ParseView(new()
{
    ["listElements"] = listElements
});
```
Result:
```html
<ul>
    <li>0</li>
    <li>1</li>
    <li>2</li>
    <li>3</li>
    <li>4</li>
</ul>
```