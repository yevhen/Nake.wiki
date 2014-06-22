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
// build Nake.sln using default target
MSBuild("Nake.sln");

// multiple projects could be specified
MSBuild(new[]{"Nake.csproj", ""Nake.Tests.csproj"});    

// globbing is also supported
MSBuild("*.csproj|-:*.Tests.csproj");    

// optional parameters give you more granular control
MSBuild(
 "*.csproj",                               
 properties: "Prop1=Value;Prop2=Value",    // optional
 targets: "Target1;Target2",               // optional
 buildInParallel: true,                    // optional ('true' by default)
 maxDegreeOfParallelism: 8,                // optional (Environment.CpuCount by default)
 toolsVersion: "4.0",                      // optional ('4.0' by default)
 verbosity: MSBuildVerbosity.Normal)       // optional (Normal by default)
```
Verbosity levels are:
* **Detailed ** - displays errors, warnings, messages with high or normal importance, all status events, and a build summary
* **Diagnostic ** - displays all errors, warnings, messages, status events, and a build summary
* **Minimal ** - displays errors, warnings, messages with high importance, and a build summary
* **Normal ** - displays errors, warnings, messages with high importance, some status events, and a build summary
* **Quiet ** - displays only build summary

**Normal ** is the default verbosity level.