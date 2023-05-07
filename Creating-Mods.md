# Project Setup

## Prerequisites
+ FortRise
+ Visual Studio 2015 or newer or another IDE that supports C# or you can use the [dotnet CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/). You need to have a .NET Framework >= 4.7.2 target pack installed as this is the current version that the mod loader is using.

## Setup
This section will helps you how you can setup your mod in both Visual Studio or in the CLI.

**Visual Studio:**
+ Open Visual Studio.
+ Create a new project.
+ Select the template `Class Library` or `Class Library (.NET Framework)`
+ Name your mod and select a path.

**Dotnet CLI:**
+ Create and/or open any folder.
+ Open your command prompt.
+ run `dotnet new classlib` to create a class library.

After you initialized your project.
+ Create a file called `meta.json` text file with the following content:
```json
{
	"name": "<YourModName>",
	"version": "1.0.0",
	"author": "<An author of this mod>",
	"description": "A very awesome mod created by you",
	"dll": "Path/To/Your.dll"
}
```
To add the needed library to your project.

**Visual Studio:**
+ Add the `meta.json` as your content file to your project.
+ Right click your project's "References" and select "Add Reference" then "Browse" into the TowerFall directory. Find the following in this block and add it to your reference. You can add TowerFall as a reference and its also the one that you mostly needed:
```
TowerFall
MMHOOK_TowerFall
Microsoft.Xna.Framework
Microsoft.Xna.Framework.Game
TeuJson
```
You can usually find Xna libraries in this directory C:\WINDOWS\Microsoft.NET\assembly\GAC_32

+ Make sure to avoid all of your reference being copies of those files in your output directory of your mod to easily pack it when you're done, right-click, select "Properties" and set "Copy Local" to "False" to avoid being copied.


Alternatively, you can edit your project files and reference them manually:
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net472</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <Content Include="meta.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
  </ItemGroup>

  <ItemGroup>
    <Reference Include="TowerFall">
      <HintPath>..\TowerFall.exe</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="TowerFall">
      <HintPath>..\TeuJson.exe</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="Microsoft.Xna.Framework">
      <HintPath>lib\Microsoft.Xna.Framework.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="Microsoft.Xna.Framework.Game">
      <HintPath>lib\Microsoft.Xna.Framework.Game.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="MMHOOK_TowerFall">
      <HintPath>..\MMHOOK_TowerFall.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

## Your First Fort
In FortRise, you will create a Fort to Rise. Create a class that extends with the `FortModule` in your project. Then annotate your class with a `FortAttribute` with a GUID and a name. Your module class should look like this.

See most of the [examples](https://github.com/Terria-K/ExampleFortRiseMod) here.

```csharp
using FortRise;
using Monocle;
using TowerFall;

namespace ExampleMod;


[Fort("com.terriatf.testmod", "ExampleMod")]
public class ExampleModModule : FortModule
{
    public static ExampleModModule Instance;

    public ExampleModModule() 
    {
        Instance = this;
    }

    public override void LoadContent()
    {
       // This is where you load your contents.  
    }

    public override void Load()
    {
       // This is where your hooks located.
    }

    public override void Unload()
    {
       // Unload the hooks you've loaded.
    }
}
```

### When you're done, go to the `Mods` folder. It should be in the root of TowerFall directory. If you can't see one, create one. Create a new directory that should be the name of your mods, then put the mod in that folder.

**File Hierarchy Example:**
```
Content
DarkWorldContent
Gamepad_Config
Mods
L ExampleMod
  L ExampleMod.dll
    meta.json
Workshop
```