### AssemblyInfo in Net Core

AssemblyInfo attributes can be passed via commandline, even via `dotnet publish` (this is an undocumented feature)

```
dotnet publish .\src\MySolution.sln `
  --configuration Release `
  /property:InformationalVersion=XOXOXOX
```

[Equivalent to AssemblyInfo in dotnet core/csproj](https://stackoverflow.com/a/42183749/66629)

### Debug sln

```
Set MSBuildEmitSolution=1
msbuild MySolution.sln
```

will crate a file `MySolution.sln.metaproj` that is the solution converted to msbuild

### Debug proj files

With `dotnet` tool

```
dotnet msbuild -preprocess > ./Output.proj
```

With plain `msbuild`

```
msbuild MyProj.csproj /preprocess:Output.proj
```



### PostBuild events moderni

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <Target Name="CopyFilesToOutputDirectory_MyLib" BeforeTargets="CopyFilesToOutputDirectory">
    <Copy SourceFiles="$(MSBuildThisFileDirectory)lib\$(PlatformToolset)\$(Platform)\$(Configuration)\ltcg\cdecl\MyLib.dll" DestinationFolder="$(OutDir)" />
  </Target>
</Project>
```

[MSBuild 4.0 BeforeTargets and AfterTargets](http://mikefourie.wordpress.com/2009/06/24/msbuild-4-0-beforetargets-and-aftertargets/)

### Links

* [MSBuild Docs](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild)
* [NuGet pack and restore as MSBuild targets](https://docs.microsoft.com/en-us/nuget/reference/msbuild-targets)
