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

Create directory if not exists

```
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\MyNewdir"
```
