### Install kubectl on Windows

Copy [this exe](https://storage.googleapis.com/kubernetes-release/release/v1.14.0/bin/windows/amd64/kubectl.exe) in the PATH

### Install minikube on Windows with HyperV

* Download the windows binary from [HERE](https://github.com/kubernetes/minikube/releases/latest) and copy to the PATH
* Configure to use hyperv (configuration is in `~/.minikube`)

```
minikube config set vm-driver hyperv
```

* Start

```
minikube start
```
