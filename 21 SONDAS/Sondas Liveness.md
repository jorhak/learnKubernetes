# Workspace
```bash
cd /home/jon/Documents/kubernetes/21 SONDAS/recursos/liveness
```
# Liveness
Aquellas sondas que no supone que sino funcionan lo que va hacer sera matar al contenedor y luego el contenedor dependiendo de su politica de re-arranque pues arrancara o se quedara parado. Por defecto la policita sera Alwaes siempre la va reiniciar.
Las sondas por defecto son intrusivas
### Ejecutar sonda
```bash
kubectl apply -f pod-sonda.yaml
kubectl get pod
kubectl describe pod sonda-liveness
kubectl get pod -o wide
```
# Workspace
```bash
cd /home/jon/Documents/kubernetes/21 SONDAS/recursos/liveness1
```
## Construir imagen
```bash
docker build -t apasoft/sonda-web .
docker image list
docker push apasoft/sonda-web
```
## Construir deploy
```bash
kubectl apply -f .
kubectl get pods
kubectl get rs
kubectl get deploy
kubectl get svc
```
Para probar abrimos nuestro navegador y colocamos la IP de nuestro minikube y el puerto del servicio.
## Forzar que falle
```bash
kubectl exec -it web-d<hash> -- bash
cd htdocs/
ls
rm sonda.html
exit
```

```bash
kubectl describe pod web-d<hash>
kubectl get pod
kubectl exec -it web-d<hash> -- bash
cd htdocs
ls
```

