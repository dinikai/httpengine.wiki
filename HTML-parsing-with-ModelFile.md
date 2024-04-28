The view's `File (string)` method returns an instance of `ModelFile` class that provides a different ways to parse **HTML** file:

## Tags
`ParseView (Dictionary<string, object>)` method parses file by replacing special tags. For example, this HTML file:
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

## Sections
ModelFile has `GetSection (string, Dictionary<string, object>)` method to parse sections.
Sections is code blocks that enclosed in `!==` and `==!`. These blocks have name and we can get and parse it.

> [!IMPORTANT]  
> All sections must be located at the end of file and there should be nothing between it.

Sections example:
```html
<ul>
    @listElements;
</ul>

!==element; // Section name
<li>$content;</li>
==!
```
Will be parsed with:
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