Helper methods to control Nake's runner.

```cs
using static Nake.Session;

// will exit Nake with success code (0)
Exit();    

// will exit Nake with success code (0)
// and will print "Bye" message upon exit                
Exit("Bye");

// will exit Nake with failure code (-1)
Fail();

// will exit Nake with failure code (-1)
// and will print "Err" message upon exit                
Fail("Err");                
```