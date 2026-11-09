**Important: Please do not install PTMagic if you are already running Profit Trailer Feeder. Both tools write to your bot .PROPERTIES files and there may be side effects.**

**Note:** As we are no Mac experts we are not able to support you with MacOS specific issues.

## Quick Start
To run PTMagic on a Mac you have to install .NET Core and a webserver. 

### Download and setup ASP.NET Core and the .NET Runtime version 10
Go to https://dotnet.microsoft.com/en-us/download/dotnet/10.0 to download. You'll need:

1. .NET Desktop Runtime
2. ASP.NET Core Runtime


### Configure PT Magic
After installing .NET Core proceed with the [setup guide](https://github.com/PTMagicians/PT-Magic/wiki/Setup-Guide) to configure your installation. After that go to the **PT Magic** folder in a terminal window and start with the command

> dotnet PTMagic.dll

and the monitor application with

> dotnet Monitor/Monitor.dll


If something is not working as expected please have a look at our [Post Install Checklist](https://github.com/PTMagicians/PT-Magic/wiki/Post-Install-Checklist) and [FAQ](https://github.com/PTMagicians/PT-Magic/wiki/FAQ-and-Tips).