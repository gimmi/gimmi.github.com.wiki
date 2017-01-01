## Installazione dei commandline tools di NuGet

[Windows x86 Commandline](https://dist.nuget.org/index.html)

## Scaricare un pacchetto

`GET http://nuget.org/api/v2/package/name/version`

## Cache locale

`C:\Users\ggherardi\AppData\Local\NuGet`

## User settings

`C:\Users\ggherardi\AppData\Roaming\NuGet\NuGet.config`

## Impostare la posizione dei repositories

`nuget config -ConfigFile ConsoleApplication2\NuGet.Config -Set repositoryPath="..\..\lib"`