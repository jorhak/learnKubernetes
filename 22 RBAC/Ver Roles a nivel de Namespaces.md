Un rol es un conjunto de permisos que van a permitir que usuarios o service account puedan acceder a los recursos de una determinada namespace.  Los roles estan definidos a nivel de namespace no a nivel de cluster entonces los recursos a los que demos permiso van a ser los recursos a los que  esten dentro de ese namespace.
# Crear namespace
```bash
kubectl create namespace ventas
kubectl get ns
```
# Ver roles
```bash
kubectl get roles -n default
kubectl get roles -n kube-system
kubectl describe role kube-proxy -n kube-system
kubectl describe role cloud-provider -n kube-system
```