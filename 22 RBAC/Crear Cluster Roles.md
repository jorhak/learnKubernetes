# Workspace
```bash
cd /home/jon/Documents/kubernetes/22 RBAC/recursos/clusterroles
```
# Aplicar Cluster Role
```bash
kubectl apply -f cluster-role.yaml
kubectl get clusterroles desarrollo
kubectl describe clusterrole desarrollo
kubectl describe clusterrole desarrollo -o wide
```