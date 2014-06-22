##### Selecting files and folders

```cs
// use object initializer to specify file selection paths
var files = new FileSet
{
    "a.txt",
    "b.txt"
}

// use globbing patterns, like '**' for recursive selection
// and standard wildcards, like '*' and '?' are supported as well
var files = new FileSet
{
    @"Output\**\*.txt",
    "b?.txt"
}

// file set supports TeamCity-style inclusion/exclusion patterns
// the below spec will exclude all files with the name 'b.txt'
var files = new FileSet
{
    @"Output\**\*.txt",
    "-:b.txt"                 
}

// separate multiple patterns with '|' symbol
var files = new FileSet
{
    @"Output\**\*.txt|-:b.txt"
}

// use implicit conversions, to convert 
// from string to file set and vice versa
FileSet tests = @"{outputPath}\*.Tests.dll";

// the implicit conversion from file set to string
// will resolve all paths and will return string 
// with all file paths separated by ' '
Cmd(@"nunit-console.exe {tests}");

// use explicit add methods to manipulate file set
var files = new FileSet();
files.Add("a.txt|b.txt");
files.Add(new[]{"a.txt", "b.txt|c.txt"});

// use explicit inclusion/exclusion methods
var files = new FileSet();
files.Include("*.txt");
files.Exclude("b.txt");

// exclude files by Regex
FileSet files = @"**\*.*";
files.Exclude(new Regex("[0-9]+\.txt"));

// exclude files by custom function
// (refer to FileSet.Item below for details)
FileSet files = @"**\*.*";
files.Exclude(item => item.Extension == "txt");
```

You can also specify base path when constructing FileSet. This is similar to NAnt way of selecting files and fodlers.

```cs
// so instead of this
var files = new FileSet
{
    @"Output\Nake.dll",
    @"Output\Utility.dll"                 
}

// you can do this
var files = new FileSet("Output")
{
    "Nake.dll",
    "Utility.dll"                 
}
```

##### Transforming file paths

```cs

```