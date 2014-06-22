##### Working with command-line
```cs
// call command-line executables, commands or batch scripts
Cmd("Zip.exe {files}");

// optional parameters give you more granular control
Cmd("install.bat"
    string[] environmentVariables = null, 
    string workingDirectory = null,
    bool echoOff = true, 
    bool ignoreStdOutErrors = true
);

// batch scripting is fully supported
Cmd(@"
    @ECHO OFF 
    CD C:\source
    FOR %%f IN (*.doc *.txt) DO XCOPY C:\Source\""%%f"" C:\Text /m /y
");
```
##### Running MSBuild

```cs
MSBuild("Nake.sln",                          // solution name, array of project paths or use globbing
        string properties = null,            // additional properties as "Prop1=Value;Prop2=Value"
        string targets = null,               // specify targets "Target1;Target2" string
        bool buildInParallel = true,         // enable or disable parallel build (on by default)
        int? maxDegreeOfParallelism = null,  // control degree of parallelism (CPU count by default)
        string toolsVersion = "4.0",         // specify tools version to use  
        MSBuildVerbosity verbosity = null)   // define logging verbosity
```
Verbosity levels are:
* Detailed - displays errors, warnings, messages with high or normal importance, all status events, and a build summary
* Diagnostic - displays all errors, warnings, messages, status events, and a build summary
* Minimal - displays errors, warnings, messages with high importance, and a build summary
* Normal - displays errors, warnings, messages with high importance, some status events, and a build summary
* Quiet - displays only build summary

Normal is the default verbosity level.