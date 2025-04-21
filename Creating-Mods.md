# Project Setup

## Prerequisites
+ FortRise
+ .NET 9.0

## Setup
This section will helps you how you can setup your mod in both Visual Studio or in the CLI.

**Visual Studio:**
+ Open Visual Studio.
+ Create a new project.
+ Select the template `Class Library`.
+ Name your mod and select a path.

**Dotnet CLI:**
+ Create and/or open any folder.
+ Open your command prompt.
+ run `dotnet new classlib` to create a class library.

After you initialized your project.
+ Create a file called `meta.json` text file with the following content:
```json
{
	"name": "<You>.<YourModName>",
        "displayName": "<Your Mod Display Name>"
	"version": "1.0.0",
	"author": "<You>",
	"description": "A very awesome mod created by you",
	"dll": "Path/To/Your.dll",
        "dependencies": [
             {
                   "name": "FortRise",
                   "version": "5.0.0"
             }
        ]
}
```

After creating the `meta.json`, you need to edit your project's csproj to add an additional package:

```diff
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

+ <ItemGroup>
+   <PackageReference Include="FortRise.Configuration" Version="1.2.2" />
+ </ItemGroup>

</Project>
```

The package will locate possible FortRise installation such as Steam's game path, should be close to your TowerFall's game installation. If it cannot find it, you could manually override the path location.
```diff
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
+   <ModLoaderPath>path/to/FortRise</ModLoaderPath>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="FortRise.Configuration" Version="1.2.1" />
  </ItemGroup>

</Project>
```

## Your First Fort
In FortRise, you will create a Fort to Rise. Create a class that extends with the `FortModule` in your project.

See most of the [examples](https://github.com/Terria-K/ExampleFortRiseMod) here.

```csharp
using FortRise;
using Monocle;
using TowerFall;

namespace ExampleMod;


public class ExampleModModule : FortModule
{
    public static ExampleModModule Instance;

    public ExampleModModule() 
    {
        Instance = this;
    }

    public override void Initialize()
    {
       // This is where you register a lot of features such as custom arrows, variants, pickups, etc..
       // Use the Registry property to do so.
    }

    public override void LoadContent()
    {
       // This is where you load your contents.
       // Use Content property to do so.
    }

    public override void Load()
    {
       // This is where your hooks located.
       // Common hooks such as On.TowerFall. are always called here.
    }

    public override void Unload()
    {
       // Unload the hooks you've loaded.
    }
}
```

When you're done, go to the `Mods` folder. It should be in the root of FortRise directory. If you can't see one, create one. Create a new directory that should be the name of your mods, then put the mod in that folder.

**File Hierarchy Example:**
```
Mods
L ExampleMod
  L ExampleMod.dll
    meta.json
L blacklist.txt
```

Launch the game, and the mod should appear in to the mod list!