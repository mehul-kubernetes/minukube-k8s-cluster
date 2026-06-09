# minukube-c8s-cluster (windows)

# 1) Installation

Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

minikube start --driver=hyperv

minikube config set driver hyperv

kubectl get po -A

minikube dashboard

# 2) Pod & Service Creation

kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0

kubectl expose deployment hello-minikube --type=NodePort --port=8080

kubectl port-forward service/hello-minikube 7080:8080



