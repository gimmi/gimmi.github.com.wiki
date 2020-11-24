### Install on Hyper-V

* Download Ubuntu Server 18.04
* Create new Gen 2 VM on Hyper-V
  * Once created go to Settings => Security => Secure Boot => Microsoft UEFI Certificate Authority
* Install Ubuntu
  * Enable `ssh` when asked
* Login with SSH
* Follow [THIS](https://docs.microsoft.com/it-it/azure/iot-edge/how-to-install-iot-edge-linux)
* To set HTTP proxy follow [THIS](https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-configure-proxy-on-ubuntu-18-04/)
* To add CA cert follow [THIS](https://www.techrepublic.com/article/how-to-install-ca-certificates-in-ubuntu-server/)

### Create IoT Hub

```sh
az group create --name iotexperiment --location westeurope
az iot hub create --name iotexperiment --resource-group iotexperiment --sku F1
az iot hub device-identity create --resource-group iotexperiment --device-id edgedevexp --hub-name iotexperiment --edge-enabled
az iot hub device-identity show-connection-string --resource-group iotexperiment --device-id edgedevexp --hub-name iotexperiment
```

### Force update of modules

```
docker rm edgeAgent edgeHub -f
```

### CreateOptions

[LINK](https://docs.microsoft.com/en-us/azure/iot-edge/how-to-use-create-options?view=iotedge-2018-06)