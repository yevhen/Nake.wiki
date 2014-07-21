##### Working with command-line

```cs
using Nake.Run;

// call command-line executables, commands or batch scripts
Cmd("Zip.exe {files}");

// optional parameters give you more granular control
Cmd("install.bat"
    string[] environmentVariables = null, 
    string workingDirectory = null,
    bool echoOff = true, 
    bool ignoreStdOutErrors = false,
    bool ignoreExitCode = false,
    bool disableStdOutLogging = false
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
using Nake.Run;

// build Nake.sln using default target
MSBuild("Nake.sln");

// multiple projects could be specified
MSBuild(new[]{"Nake.csproj", "Nake.Tests.csproj"});    

// globbing is also supported
MSBuild("*.csproj|-:*.Tests.csproj");    

// optional parameters give you more granular control
MSBuild(
 "*.csproj",                               
 properties: "Prop1=Value;Prop2=Value",    // optional
 targets: "Target1;Target2",               // optional
 buildInParallel: true,                    // optional ('true' by default)
 maxDegreeOfParallelism: 8,                // optional (Env.CpuCount by default)
 toolsVersion: "4.0",                      // optional ('4.0' by default)
 verbosity: MSBuildVerbosity.Normal)       // optional (Normal by default)
```
Verbosity levels are:

| Level    | Description |
|:---------|:--------------------------------------------------|
|Detailed  |displays errors, warnings, messages with high or normal importance, all status events, and a build summary|
|Diagnostic|displays all errors, warnings, messages, status events, and a build summary|
|Minimal   |displays errors, warnings, messages with high importance, and a build summary|
|Normal    |displays errors, warnings, messages with high importance, some status events, and a build summary|
|Quiet     | displays only build summary|

##### Executing external MSBuild tasks

To make the transitioning from MSBuild easier, Nake comes with the ability to execute any external MSBuild task. You can simply reference any .NET dll, which contains MSBuild tasks (such as CommunityTasks or ExtensionPack) and execute any task from it.

```cs
#r "Packages\MSBuildTasks.1.4.0.56\tools\MSBuild.Community.Tasks.dll"

using Nake;
using Nake.Run;

using MSBuild.Community.Tasks.Xml;

[Task] void UpdateWebConfig()
{
    MSBuild(new XmlMassUpdate
    {
         ContentFile = "{OutputPath}\web.config",
         SubstitutionsFile = "{SubstitutionsFilePath}", 
         ContentRoot = "/configuration",
         SubstitutionsRoot = "/configuration/substitutions/{Configuration}"
    });
}
```

The `MSBuild()` function above, will also return the given task back, after execution. This allows you to inspect any `Output` properties of the task, so you can easily obtain any task outputs (results).

```cs
var xmlUpdate = MSBuild(new XmlMassUpdate
{
     ContentFile = "{OutputPath}\web.config",
     SubstitutionsFile = "{SubstitutionsFilePath}", 
     ContentRoot = "/configuration",
     SubstitutionsRoot = "/configuration/substitutions/{Configuration}"
});

Console.WriteLine(xmlUpdate.ContentPathUsedByTask);
Console.WriteLine(xmlUpdate.MergedPathUsedByTask);
Console.WriteLine(xmlUpdate.SubstitutionsPathUsedByTask);
```