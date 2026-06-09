# minukube-c8s-cluster (windows)

# 1) Installation

Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

minikube start --driver=hyperv

minikube config set driver hyperv

kubectl get po -A

minikube dashboard

# 2) Pod & Service Creation

# Sample-1

kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0

kubectl expose deployment hello-minikube --type=NodePort --port=8080 --name=my-svc

minikube service hello-minikube

kubectl port-forward service/hello-minikube 7080:8080

# Sample-2

kubectl create deployment my-dep --image=ngnix

kubectl expose deployment my-dep --type=NodePort --port=80 --name=my-svc

minikube service my-svc

# Delete Minikube Cluster

minikube delete --all


minikube service my-svc

kubectl port-forward service/hello-minikube 7080:80



