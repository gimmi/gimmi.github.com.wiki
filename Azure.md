### Resource organization

* Organization / Tenant / Active Directory entity
  * User
  * Subscription / Account: `az account show` - `az account list` - `az account set -s <subs id or name>`
    * Resource Group: `az group list`
      * Resource

### Run CLI with Docker

Create file `az.ps1` in the `PATH`

```
$ErrorActionPreference = "Stop"

$SettingsVol = New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.azure"
$SettingsVol = $SettingsVol.FullName + ':/root/.azure'
$WorkDir = (Get-Location).Path + ':/data'
$Params = @(
    'run',
    '-i',
    '-t',
    '--rm',
    '--volume', $SettingsVol,
    '--volume', $WorkDir,
    '--workdir', '/data',
    '--env', 'HTTPS_PROXY', # 'HTTPS_PROXY=http://my.proxy.com:80',
    '--env', 'REQUESTS_CA_BUNDLE', # 'REQUESTS_CA_BUNDLE=/data/cacert.pem',
    'mcr.microsoft.com/azure-cli'
)
if ($args.Count -gt 0) {
    $Params += 'az'
    $Params += $args
}

& docker $Params
```

Run like this

```
$env:HTTPS_PROXY = 'http://my.proxy.com:80'
$env:REQUESTS_CA_BUNDLE = '/root/.azure/cacert.pem'
az --version
```

Login

```
az login
az account show
```

### Regioni

Per valutare la latenza: [LINK](http://azurespeedtest.azurewebsites.net/)

| Id          | Prices | Location                                         |
|-------------|--------|--------------------------------------------------|
| northeurope | Low    | [LINK](http://www.google.com/maps/place/53.3478,-6.2597) |
| westeurope  | Hight  | [LINK](http://www.google.com/maps/place/52.3667,4.9)     |

To set default location for all CLI commands

```
az configure --defaults location=northeurope
```

### Resource Groups

Create and set default

```
az group create --name my_group --location northeurope
az group list
az configure --defaults group=my_group

az group delete --name my_group
```

### Storage Accounts

* `Standard_LRS` is the least expensive replication option
* Name must be globally unique

```
az storage account create \
    --name my_storageaccount \
    --resource-group my_group \
    --location northeurope \
    --sku Standard_LRS
```

create storage container

```
az storage container create \
    --name my-storage-container \
    --account-name my_storageaccount
```

show connection string (better to use Service Principal)

```
az storage account show-connection-string \
    --resource-group my_group \
    --name my-storage-container
{
  "connectionString": "***"
}
```

### Service Principal (Azure AD)

Service principal are Azure AD entities that represent applications rather than users

```
az ad sp create-for-rbac --name http://my_serviceprincipal --skip-assignment

{
  "appId": "XXX", // Application (client) ID, client_id
  "password": "XXX", // client_secret, save it for later use
  "tenant": "XXX"
}
```

Assign role to service principal

```
az role assignment list --all --assignee http://my_serviceprincipal

az role assignment create \
    --role 'Storage Blob Data Reader' \
    --assignee http://my_serviceprincipal \
    --scope /subscriptions/d0e4c69b-380b-47a2-82d0-1e6a0334d94f/resourceGroups/my_group/providers/Microsoft.Storage/storageAccounts/mysa4
```

`--scope` is the "resource ID" found in "Properties" of the resource (e.g. Storage account)

See [HERE](https://github.com/gimmi/randomhacking/tree/master/dotnet/SpikeAzureStorageRest) for an example of how to use it in C#

Use service principal with AzureCli

```
az login --service-principal --tenant <tenant> --username <appId> --password <password>
```

### Event Hub

```
LOCATION=northeurope
GROUP=my_evthub_group
NS=evthubns5246
HUB=my_evthub

az group create --name $GROUP --location $LOCATION

az eventhubs namespace create \
    --resource-group $GROUP \
    --name $NS \
    --location $LOCATION

az eventhubs eventhub create \
    --resource-group $GROUP \
    --namespace-name $NS \
    --name $HUB \
    --partition-count 2 \
    --message-retention 1

az eventhubs namespace authorization-rule keys list \
    --resource-group $GROUP \
    --namespace-name $NS \
    --name RootManageSharedAccessKey
{
  "primaryConnectionString": "***"
}
```

### Use AzCopy

```
$env:AZCOPY_SPA_CLIENT_SECRET='SERVICE_PRINCIPAL_CLIENT_SECRET'
azcopy login --service-principal `
  --application-id SERVICE_PRINCIPAL_APP_ID `
  --tenant-id SERVICE_PRINCIPAL_TENANT_ID
azcopy list https://mysa4.blob.core.windows.net/my_storageaccount
azcopy logout
```

### Create Docker container registry

```
az acr create --name <name> --sku Basic
```

The container registry will be available at `<name>.azurecr.io`. To login from commandline, create a new "App Registration"

* [Azure Portal](https://portal.azure.com/) > Azure Active Directory > App Registrations > New Registration
  * Docker username will be the `Application (client) ID` that is a GUID
* Certificates & secrets > New Client Secret
  * The generated password is the Docker password
* Go to container registry resource > Access control (IAM) > Role Assignment > Add > Add Role Assignment
  * Grant `AclPush` and `AclPull` the the user

```
docker login --username <application client id> --password <password> <name>.azurecr.io
docker tag hello-world:latest <name>.azurecr.io/hello-world:latest
docker push <name>.azurecr.io/hello-world:latest
```

to import images from another registry (with all architectures and so on)

```
az acr import \
  --force \
  --name <name> \
  --source docker.io/library/hello-world:latest \
  --image hello-world:latest
```

### Create Azure Log Analytics Workspace

```
az monitor log-analytics workspace create \
    --resource-group my_group \
    --location westeurope \
    --workspace-name my-la-ws
{
  "customerId": "***"
}

az monitor log-analytics workspace get-shared-keys \
    --resource-group my_group \
    --workspace-name my-la-ws
{
  "primarySharedKey": "***"
}
```

You can connect by using `customerId` (AKA WorkspaceId) and `primarySharedKey` (AKA SharedKey)

### Create Application Insight

```
GROUP=my_group
REGION=northeurope

az extension add -n application-insights
az monitor app-insights component create \
  --app my_applicationinsight \
  --resource-group $GROUP \
  --location $REGION \
  --retention-time 30
```

### Functions

Create Function App to host multiple NodeJS v12 functions

```
az functionapp create \
  --resource-group my_group \
  --name my_functionapp \
  --storage-account my_storageaccount \
  --os-type Linux \
  --disable-app-insights true \
  --consumption-plan-location northeurope \
  --functions-version 3 --runtime node --runtime-version 12
```

### Kubernetes

```
# Create service principal for k8s
az ad sp create-for-rbac --name http://my_serviceprincipal --skip-assignment
{
  "appId": "XXX",
  "password": "XXX"
}

# Create k8s
az aks create \
    --resource-group my_group \
    --name my-k8s \
    --service-principal <appId> \
    --client-secret <password>


# Grant k8s service principal acrpull on a container registry
az acr show --name mycontainerregistry
{
    "id": "<registryId>"
}

az role assignment create \
    --assignee <appId> \
    --scope <registryId> \
    --role acrpull
```