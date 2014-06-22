Helper methods for printing to console in custom color

```cs
using Nake.Color;

// this temporarily switches console color, 
// while executing specified action
With(ConsoleColor.Cyan, ()=> Console.WriteLine("Foo"))
```