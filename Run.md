### Running shell commands

```cs
using Nake.Run;

// batch scripting is fully supported
Cmd(@"
    @ECHO OFF 
    CD C:\source
    FOR %%f IN (*.doc *.txt) DO XCOPY C:\Source\""%%f"" C:\Text /m /y
");

// optional parameters gives you more granular control
Cmd("{script}"
    string[] environmentVariables = null, 
    string workingDirectory = null,  // current directory if null (default)
    bool echoOff = true, 
    bool ignoreStdOutErrors = false,
    bool ignoreExitCode = false,
    bool disableStdOutLogging = false
);

```
### Running executables

```cs
using Nake.Run;

// run external tools, such as MSBuild, NUnit, etc
Exec(@"$ProgramFiles(x86)$\MSBuild\12.0\Bin\MSBuild.exe", 
     "Nake.sln /p:Configuration={config};OutDir={outDir}; /m");

// optional parameters gives you more granular control
Exec("{exe}", "{args}",
    string workingDirectory = null,   // current directory if null (default)
    bool ignoreExitCode = false,
);
```
### Running external MSBuild tasks

To make the transitioning from MSBuild easier, Nake comes with the ability to execute any external MSBuild task. You can simply reference any .NET dll, which contains MSBuild tasks (such as CommunityTasks or ExtensionPack) and execute any task from it.

```cs
#r "Packages\MSBuildTasks.1.4.0.56\tools\MSBuild.Community.Tasks.dll"

using Nake;
using Nake.Run;

using MSBuild.Community.Tasks.Xml;

[Task] void UpdateWebConfig()
{
    Exec(new XmlMassUpdate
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
var xmlUpdate = Exec(new XmlMassUpdate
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

There also set of extension methods exposed to help you deal with conversion from string to ITaskItem object (which is usually expected by MSBuild tasks):

```cs
using MSBuild.ExtensionPack.SqlServer;

void RunSql(string dbName, string[] sqlFiles)
{
    Exec(new SqlCmd
    {
        InputFiles = sqlFiles.AsTaskItems(),
        Server = "localhost",
        TaskAction = "Execute",
        SeverityLevel = 5,
        Database = dbName
    });
}

void CreateDatabase(string dbName)
{
    Exec(new MsSqlServerDatabase
    {
        DatabaseItem = dbName.AsTaskItem(),
        TaskAction = "Create",
        CompatibilityLevel = "110",
        MachineName = "localhost",
        Collation = "Cyrillic_General_CI_AS"
    });
}
````