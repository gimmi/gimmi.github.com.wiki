Use curl

```
curl.exe https://httpbin.org/anything `
    -H 'Content-Type: application/json' `
    -d '{ "this": "is proper json" }'.Replace('"', '""')
```

Please note that [cURL is built into Windows 10](https://devblogs.microsoft.com/commandline/tar-and-curl-come-to-windows/), but [PowerShell shadows it with an alias](https://daniel.haxx.se/blog/2016/08/19/removing-the-powershell-curl-alias/), so you have to use `curl.exe`

Curl like use

```
$Headers = @{
    Accept = 'application/json';
    Authorization = 'Basic ' + [Convert]::ToBase64String([System.Text.Encoding]::Unicode.GetBytes('user:password'))
}
$Response = Invoke-WebRequest -Method Get -Uri https://httpbin.org/get -Headers $Headers -UseBasicParsing
Write-Output $Response.RawContent

Invoke-WebRequest `
    -UseBasicParsing `
    -Method Post `
    -Uri https://httpbin.org/anything `
    -Headers @{ 'Content-Type' = 'application/json'; Accept = 'application/json' } `
    -Body '{ "ax": "bx" }' `
    | Select-Object -ExpandProperty Content
```

Work with env vars

```
$env:DOCKER_HOST = 'XOXOXO'
ls env:\
rm env:\DOCKER_HOST
```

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

### Download, unzip and run file

```
$ErrorActionPreference = "Stop"

$ZipPath = Join-Path -Path $PSScriptRoot -ChildPath 'azcopy.zip'
Invoke-WebRequest -Uri https://aka.ms/downloadazcopy-v10-windows -OutFile $ZipPath
Expand-Archive -Path $ZipPath -DestinationPath $PSScriptRoot -Force
$dirs = Get-ChildItem -Directory -Path $PSScriptRoot -Filter 'azcopy_windows_amd64_*'
$AzCopyPath = Join-Path -Path $dirs[-1] -ChildPath 'azcopy.exe'
& $AzCopyPath
```

### Wrap executables in powershell functions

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