# Workspace
```bash
cd /home/jon/Documents/kubernetes/22 RBAC/recursos/roles
```

```bash
kubectl get roles -n ventas
kubectl describe role operador
kubectl run nginx --image=nginx
kubectl get pods
```
# Otra terminal
```bash
kubectl --kubeconfig=/home/kubernetes/certs/.kube/config get pods
```
Nos va dar el error de forbidden.
```bash
export KUBECONFIG=/home/kubernetes/certs/.kube/config
kubectl get pods
```
Me sigue dando el mismo error pero ya no tengo que escribir todo el path de la configuracion: _kubeconfig=/home/kubernetes/certs/.kube/config_.
# Volvemos a la terminal previa
```bash
kubectl apply -f role-binding.yaml
kubectl get rolebindings -n ventas
kubectl describe rolebinding role-operador -n ventas
```
# Volvemos a la otra terminal
```bash
kubectl get pods
```
Ahora ya puedo acceder con los permisos que se le asignaron al usuario.
### Vamos a intentar crear un pod
```bash
kubectl run nginx1 --image=nginx
```
Vamos a tener un error de forbindden porque no tenemos los permisos para crear un pod.