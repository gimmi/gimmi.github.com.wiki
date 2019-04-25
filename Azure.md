### Run CLI with Docker

Create file `az.ps1` in the `PATH`

```
$ErrorActionPreference = "Stop"

$Volume = New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.azure"
$Volume = $Volume.FullName + ':/root/.azure'
$Params = @(
    'run',
    '-i',
    '-t',
    '--rm',
    '--volume', $Volume,
    'mcr.microsoft.com/azure-cli'
)
if ($args.Count -gt 0) {
    $Params += 'az'
    $Params += $args
}

& docker $Params
```

Login

```
az login
az account show
```