File-system convenience functions.

```cs
using Nake.FS;

// copy "a.txt", "b.txt" to "aa.txt", "bb.txt"
Copy(
    new[]{"a.txt", "b.txt"},
    new[]{"bb.txt", "bb.txt"},
    overwriteReadOnlyFiles: false,         // optional argument
    skipUnchangedFiles: true               // optional argument
);

// copy "a.txt", "b.txt" to folder "Dir"
Copy(
    new[]{"a.txt", "b.txt"},
    "Dir",
    overwriteReadOnlyFiles: false,         // optional argument
    skipUnchangedFiles: true               // optional argument
);

// recursively copy all files ending with ".txt" to folder "Dir",
// excluding file with the name "foo.txt"
Copy(
    @"**\*.txt|-:foo.txt",                 // globbing could be used
    "Dir",
    overwriteReadOnlyFiles: false,         // optional argument
    skipUnchangedFiles: true               // optional argument
);

// move "a.txt", "b.txt" to "aa.txt", "bb.txt"
Move(
    new[]{"a.txt", "b.txt"},
    new[]{"bb.txt", "bb.txt"},
    overwriteReadOnlyFiles: false          // optional argument
);

// move "a.txt", "b.txt" to folder "Dir"
Move(
    new[]{"a.txt", "b.txt"},
    "Dir",
    overwriteReadOnlyFiles: false          // optional argument
);

// recursively move all files ending with ".txt" to folder "Dir", 
// excluding file with the name "foo.txt"
Move(
    @"**\*.txt|-:foo.txt",                 // globbing could be used
    "Dir",
    overwriteReadOnlyFiles: false          // optional argument
);

// delete files "a.txt" and "b.txt"
Delete("a.txt", "b.txt");

// recursively delete all files ending with ".txt",
// excluding file with the name "foo.txt"
Delete(@"**\*.txt|-:foo.txt");             // globbing could be used

// create directories "Foo" and "Bar
MakeDir("Foo", "Bar");

// delete directories "Foo" and "Bar
RemoveDir("Foo", "Bar");

// recursively delete directories starting from "Foo"
RemoveDir("Foo\**\*");                    // globbing could be used

// checks that "codegened.cs" file exists and is up to date
// in respect to set of files ending with ".dbml" extension
if (!UpToDate("codegened.cs", "*.dbml")   // globbing could be used
    ...
```