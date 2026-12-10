# Workspace
```bash
cd /home/jon/Documents/kubernetes/22 RBAC/recursos/clusterroles
```
Vamos hacer un Cluster RoleBindings, es decir vamos asociar un Cluster Role a aun componente de tipo usuario, en este caso a **desa1**.

Antes vimos que con el usuario desa1 no podiamos crear pods, ya que solo contaba con los permisos de listar (lectura). Ahora le vamos a asignarle un Cluster Role que le permita crear esos pods.
# Describir nuestro Cluster Role desarrollo
```bash
kubectl describe clusterrole desarrollo
```
Vamos a ver que tenemos mas permisos entre ellos esta el de crear pods.
# Aplicar Cluster Role
```bash
kubectl apply -f cluster-binding.yaml
kubectl get clusterrolebinding cluster-role-ejemplo
kubectl api-resources
kubectl describe clusterrolebindign cluster-role-ejemplo
```
# Nos abrimos otra terminal
Vamos a probar si los cambios asignados al usuario son correctos.
No debemos olvidarnos de esta configuracion de lo contrario las pruebas no funcionaran.
```bash
export KUBECONFIG=/home/kubernetes/certs/.kube/config
```

```bash
kubectl get pods
kubectl run apache --image=httpd
```
Ahora vemos que va poder ver pods por Role y va crear por Cluster Role.