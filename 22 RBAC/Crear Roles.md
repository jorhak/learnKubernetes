# Workspace
```bash
cd /home/jon/Documents/kubernetes/22 RBAC/recursos/roles
```

```bash
kubectl api-resources
```
# Crear Role
```bash
kubectl apply -f rol.yaml
kubectl get roles -n ventas
kubectl describe roles operador -n ventas
```
# Cambiar de contexto
```bash
kubectl config set-context --current --namespace=ventas
kubectl get roles
```