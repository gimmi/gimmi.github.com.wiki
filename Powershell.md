File for storing profile settings

```
> $profile | Format-List -Force
AllUsersAllHosts       : C:\Windows\System32\WindowsPowerShell\v1.0\profile.ps1
AllUsersCurrentHost    : C:\Windows\System32\WindowsPowerShell\v1.0\Microsoft.PowerShell_profile.ps1
CurrentUserAllHosts    : C:\Users\gimmi\Documents\WindowsPowerShell\profile.ps1
CurrentUserCurrentHost : C:\Users\gimmi\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
```

Get location of executable

```
> (Get-Command notepad.exe).Path
C:\WINDOWS\system32\notepad.exe
```

Wrap executables in powershell functions

```
$ErrorActionPreference = "Stop"

function Install-NuGetTool($Id, $Version) {
    $OutputDirectory = "$PSScriptRoot\packages"
    $NuGetApp = (Get-Command -Name nuget -CommandType Application).Source
    $NuGetArgs = @(
        "install", $Id,
        "-Version", $Version,
        "-Verbosity", "quiet",
        "-ForceEnglishOutput",
        "-OutputDirectory", $OutputDirectory
    )
    & $NuGetApp $NuGetArgs
    if ($LASTEXITCODE -ne 0) {
        throw "NuGet invocation returned $LASTEXITCODE"
    }

    return "$OutputDirectory\$Id.$Version"
}

$GrpcTools = Install-NuGetTool -Id "Grpc.Tools" -Version "1.15.0"
```

Create directory if not exists

```
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\MyNewdir"
```

* [Powershell Git Batch](https://gist.github.com/gimmi/66725adead5c459b0e3c56cce3e48d55)