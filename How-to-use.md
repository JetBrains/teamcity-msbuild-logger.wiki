# Command line arguments

```
tool args /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,path_to_TeamCity_MSBuild_Logger_dll[;logger_parameters]
```

Where:
* _**tool**_ - a build tool like [_**.NET CLI**_](https://www.microsoft.com/net/core) or [_**MSBuild**_](https://msdn.microsoft.com/en-US/library/0k6kkbsd.aspx)
* _**args**_ - a set of arguments for the specified build tool
* _**/noconsolelogger**_ - the command line argument to hide the information displayed from the default console logger
* _**/l**_ - the command line argument to use _TeamCity_ logger (format: `logger_class,path_to_logger_assembly[;logger_parameters]`)
* _**logger_parameters**_ - a set of [logger parameters](Logger-parameters) separated by a semicolon.

# [.NET CLI](https://www.microsoft.com/net/core) samples

* to build a project in a current directory
* to use the _TeamCity_ logger from the directory _"c:\loggers\"_
* to turn on a _TeamCity_ integration via [TeamCity service messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity)
use the following command:

```
dotnet build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
```

# [MSBuild](https://msdn.microsoft.com/en-US/library/0k6kkbsd.aspx) samples
* to build _"my.csproj"_
* to use the _TeamCity_ logger from the directory _"c:\loggers\"_
* to turn on a _TeamCity_ integration via [TeamCity service messages](https://confluence.jetbrains.com/display/TCD10/Build+Script+Interaction+with+TeamCity)
use the following command:

```
msbuild.exe my.csproj t:/build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
```

and the same scenario for the [cross-platform _**MSBuild**_](https://github.com/Microsoft/msbuild/wiki):

```
dotnet msbuild my.csproj t:/build /noconsolelogger /l:TeamCity.MSBuild.Logger.TeamCityMSBuildLogger,c:\loggers\TeamCity.MSBuild.Logger.dll;teamcity
```
