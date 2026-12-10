**Cluster Roles**: Son componetes que nos permiten trabajar a nivel de cluster para dar permisos a diferencia de los roles que estan sujetos a dar permisos a un namespace. Los Cluster Roles lo puedo hacer a nivel global.

```bash
kubectl get clusterroles
kubectl describe clusterrole system:node
```