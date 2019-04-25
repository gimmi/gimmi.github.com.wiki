### Run CLI with Docker

```
md "$env:USERPROFILE\.azure"
docker run -it --rm `
  -v "$env:USERPROFILE\.azure:/root/.azure" `
  mcr.microsoft.com/azure-cli
az login
az account show
```