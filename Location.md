Helper methods for location-related things.

```cs
using Nake.Location;

// will print out current directory
Console.WriteLine(CurrentDirectory());

// you can dynamically substitute current directory
// this will affect some functions in utility library
// which rely on Location.CurrentDirectory();
CurrentDirectory = ()=> "C:\Temp";

// will print out path to directory in which Nake was started
Console.WriteLine(NakeStartupDirectory);

// will print out path to directory in which entry script is residing
Console.WriteLine(NakeScriptDirectory);
```