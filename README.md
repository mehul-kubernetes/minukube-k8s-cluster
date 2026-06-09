# minukube-c8s-cluster (Windows)


Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

minikube start --driver=hyperv

minikube config set driver hyperv

kubectl get po -A

minikube dashboard
