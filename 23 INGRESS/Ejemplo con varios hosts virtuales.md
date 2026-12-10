# Workspace
```bash
cd /home/jon/Documents/kubernetes/23 INGRESS/recursos
```
# Crear pods
```bash
kubectl run apache --image=httpd
kubectl run nginx --image=nginx
kubectl run blog --image=apasoft/blog
kubectl run web --image=apasoft/web
kubectl get pod
```
# Crear servicios
```bash
kubectl expose pod apache --type=NodePort --port=80
kubectl expose pod nginx --type=NodePort --port=80
kubectl expose pod blog --type=NodePort --port=80
kubectl expose pod web --type=NodePort --port=8080
kubectl get svc
```
# Aplicar ingress
```
kubectl apply -f ingress3.yaml
```
# Agregar DNS
```bash
vi /etc/hosts
```

```text
desarrollo.curso.com 192.168.32.21 
produccion.curso.com 192.168.32.21
```

#### Verificar conexion
```bash
ping -c3 desarrollo.curso.com
ping -c3 produccion.curso.com
```