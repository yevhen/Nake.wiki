File-system convenience functions.

```cs
using Nake.FS;

// copy "a.txt", "b.txt" to "aa.txt", "bb.txt"
Copy(
    new[]{"a.txt", "b.txt"},
    new[]{"bb.txt", "bb.txt"},
    overwriteReadOnlyFiles: false,         // optional
    skipUnchangedFiles: true               // optional
);

// copy "a.txt", "b.txt" to folder "Dir"
Copy(
    new[]{"a.txt", "b.txt"},
    "Dir",
    overwriteReadOnlyFiles: false,         // optional
    skipUnchangedFiles: true               // optional
);

// recursively copy all files ending with ".txt" to folder "Dir",
// excluding file with the name "foo.txt" (globbing patterns)
Copy(
    @"**\*.txt|-:foo.txt",                 
    "Dir",
    overwriteReadOnlyFiles: false,         // optional
    skipUnchangedFiles: true               // optional
);

There is also an overload which takes [[FileSet]] as first parameter.

// move "a.txt", "b.txt" to "aa.txt", "bb.txt"
Move(
    new[]{"a.txt", "b.txt"},
    new[]{"bb.txt", "bb.txt"},
    overwriteReadOnlyFiles: false          // optional
);

// move "a.txt", "b.txt" to folder "Dir"
Move(
    new[]{"a.txt", "b.txt"},
    "Dir",
    overwriteReadOnlyFiles: false          // optional
);

// recursively move all files ending with ".txt" to folder "Dir", 
// excluding file with the name "foo.txt" (globbing patterns)
Move(
    @"**\*.txt|-:foo.txt",               
    "Dir",
    overwriteReadOnlyFiles: false          // optional
);

There is also an overload which takes [[FileSet]] as first parameter.

// delete files "a.txt" and "b.txt"
Delete("a.txt", "b.txt");

// recursively delete all files ending with ".txt",
// excluding file with the name "foo.txt" (globbing patterns)
Delete(@"**\*.txt|-:foo.txt");             

// create directories "Foo" and "Bar
MakeDir("Foo", "Bar");

// delete directories "Foo" and "Bar
RemoveDir("Foo", "Bar");

// recursively delete directories starting from "Foo" (globbing patterns)
RemoveDir("Foo\**\*");

// checks that "codegened.cs" file exists and is up to date
// in respect to set of files ending with ".dbml" extension  (globbing patterns)
if (!UpToDate("codegened.cs", "*.dbml")
    ...
```