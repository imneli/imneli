```javascript
public record Developer
{
    public string Name       { get; } = "Matheus Montovaneli";
    public string Role       { get; } = "Full Stack Developer";
    public string[] Stack    { get; } = ["C#", "Python", "TypeScript", "Node.js", "React"];
    public string[] Building { get; } = ["Holofote 🔦: radar open source de contratos públicos"];
    public string Contact    { get; } = "contatodoneli@email.com";

    public string Status() => "building stuff..";
}

var dev = new Developer();
Console.WriteLine(dev.Status());
```
