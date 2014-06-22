Helper class to ease working with environment variables.

```cs
using Nake.Env;

// will set environment variable Log to value 1
// on the process level
Var["Log"] = 1;

Console.WriteLine(Var["Log"]);
```