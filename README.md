# minukube-c8s-cluster (windows)

# 1) Installation

cmd run as administrator

Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

minikube start --driver=hyperv

minikube config set driver hyperv

kubectl get po -A

minikube dashboard

# 2) Pod & Service Creation

# Default Minikube (NodePort)

kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0

kubectl expose deployment hello-minikube --type=NodePort --port=8080 --name=my-svc

kubectl get svc (check node port)

kubectl get node (check node ip)

http://nodeip:nordport

minikube service hello-minikube

kubectl port-forward service/hello-minikube 7080:8080

# NodePort

kubectl create deployment my-dep --image=nginx

kubectl expose deployment my-dep --type=NodePort --port=80 --name=my-svc

minikube service my-svc

kubectl get svc (check node port)

kubectl get node (check node ip)

http://nodeip:nordport

kubectl port-forward service/hello-minikube 7080:80

# ClusterIP

kubectl create deployment my-dep --image=nginx

kubectl expose deployment my-dep --type=ClusterIP --port=80 --name=my-svc

minikube service my-svc

kubectl get svc (check cluster ip)

http://clusterip:port

kubectl port-forward service/hello-minikube 7080:80

# Load Balancer

kubectl create deployment my-dep --image=nginx

kubectl expose deployment my-dep --type=LoadBalancer --port=80 --name=my-svc

minikube tunnel (run it in onother window)

kubectl get svc (check external ip)

http://externalip:port

# Delete Minikube Cluster

minikube delete --all
