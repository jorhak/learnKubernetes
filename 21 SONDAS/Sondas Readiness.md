# Workspace
```bash
cd /home/jon/Documents/kubernetes/21 SONDAS/recursos/readiness
```
Las sondas readiness son aquellas que verifican si el servicio esta funcionando, la aplicacion. No si el contenedor esta funcionando, el contenedor estara funcionando pero lo que hay dentro no.
Vamos hacer que funcione correctamente al comienzo para luego darle un **timeout** que va simular un error.
## Construir imagen
```bash
docker build -t apasoft/tomcat .
```
## Subir imagen
```bash
docker push apasoft/tomcat
```
# Levantar Readiness
```bash
kubectl apply -f .
kubectl get pod
kubectl describe pod tomcat-<hash> 
kubectl get pod
```
# App
Para ingresar a la aplicacion abrimos nuestro navegador y colocamos la IP de minikube con el puerto del servicio.
```
IP:3005/app1
```