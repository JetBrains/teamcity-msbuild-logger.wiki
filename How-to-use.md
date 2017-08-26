# Command line arguments

```
tool args /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,path_to_TeamCity_MSBuild_Logger_dll[;logger_parameters]
```

Where:
* `tool` - a build tool like _**.NET CLI**_ or _**MSBuild**_
* `args` - a set of arguments for specified build tool
* `/noconsolelogger` - to hide the information displayed from the default console logger
* `/l` - to use _TeamCity_ logger
* `logger_parameters` - a set of additional logger parameters.

# .NET CLI samples

* to build a project in a current directory
* to use the _TeamCity_ logger from the directory _`c:\loggers\`_
* to turn on a _TeamCity_ integration via [TeamCity service messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity)
use the following command:

```
dotnet build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
```

# MSBuild samples
* to build _my.csproj_
* to use the _TeamCity_ logger from the directory _`c:\loggers\`_
* to turn on a _TeamCity_ integration via [TeamCity service messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity)
use the following command:

'''
msbuild.exe my.csproj t:/build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
'''

and the same scenario via cross-platform _**MSBuild**_

'''
dotnet msbuild my.csproj t:/build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
'''
