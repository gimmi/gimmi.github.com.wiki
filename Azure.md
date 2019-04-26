### Resource organization

* Organization / Tenant / Active Directory entity
  * User
  * Subscription / Account: `az account list` - `az account set --subscription <subs id>`
    * Resource Group: `az group list` - `az configure --defaults group=<group name>`
      * Resource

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

### Regioni

To list all available regions

```
az account list-locations
```

To set default location for all CLI commands

```
az configure --defaults location=<location>
```

|Azure Region   |CLI Name| Location (en) | Location (it) |
|--- |--- |--- |--- |
|North Europe   | `northeurope` | Ireland       | Irlanda       |
|West Europe    | `westeurope` |Netherland    | Paesi Bassi   |

### Resource Groups

Create

```
az group list
az group create --name <group name>
```