# Wiki

First of all, follow [lethal.wiki](https://lethal.wiki/dev/initial-setup) to have a working development environment.

# Dotnet version

> [!Note]
> [.NET 7 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) is recommended to build the project.

If you need to set the dotnet version, you can use the following command:

- Command to list the installed SDKs:

```bash
dotnet --list-sdks
```

- Command to set the dotnet version:

```bash
dotnet new globaljson --sdk-version <version>

# Example
dotnet new globaljson --sdk-version 7.0.405
```

A new [global.json](https://learn.microsoft.com/en-us/dotnet/core/tools/global-json) file is created to set the SDK
version to use.

# Tools

You need to install the following tools to use the project:

- [Netcode Patcher](https://github.com/EvaisaDev/UnityNetcodePatcher): `dotnet tool install -g evaisa.netcodepatcher.cli`

# Configuration

The build configuration properties are findable in the `PropertyGroup` section of the files.

## Common

The common build configuration is defined in
the [Common.props](https://github.com/Distractic/LethalCompanyTemplate/blob/main/Common.props) file.
It's applied to [Template](https://github.com/Distractic/LethalCompanyTemplate/tree/main/Template)
and [Test](https://github.com/Distractic/LethalCompanyTemplate/tree/main/Test) projects.

| Property        | Description                                      |
|-----------------|--------------------------------------------------|
| GameDir         | The directory where the game is installed        |
| PluginGameDir   | The directory where the plugins are installed    |
| AssemblyGameDir | The directory where the assemblies are installed |
| GameExe         | The name of the game executable                  |

## Plugin

> [!Note]
> The configuration inherits from the [common configuration](#common).

The plugin build configuration is defined in
the [Template.csproj](https://github.com/Distractic/LethalCompanyTemplate/blob/main/Template/Template.csproj) file.
It's applied only to [Template](https://github.com/Distractic/LethalCompanyTemplate/blob/main/Template) projects.

| Property                     | Description                                                                                                                                               |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| NumberOfClients              | The number of clients to launch when the project is built                                                                                                 |
| DelayBetweenClientsInSeconds | The delay between the start of each client. This is recommended to be between 5 and 10 seconds to avoid problem with BepInEx terminal and auto-start mods |
| StartGame                    | If true, the clients will be started when the project is built                                                                                            |
| BuildThunderstorePackage     | If true, the Thunderstore package is built when the project is built                                                                                      |

# Simplify in-game test

To start the game automatically when a client is launched, you can install an auto-start mod
like [AutoStart](https://thunderstore.io/c/lethal-company/p/qwbarch/AutoStart/).