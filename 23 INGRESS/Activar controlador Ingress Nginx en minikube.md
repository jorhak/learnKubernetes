En minikube vamos agregar un plugin
```bash
minikube addons list -p cluster1
minikube addons enable ingress -p cluster1
kubectl get pods -n kube-system
kubectl get ns
kubectl get all -n ingress-nginx
```
