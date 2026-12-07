# Workspace
```bash
cd /home/jon/Documents/kubernetes/20 OTROS WORKLOADS/recursos/stateful
```
Primero debemos tener configurada una Storage Class. Este ejemplo se va a desarrollar en minikube.
# Verificar el tipo de Storage Class
En minikube solo nos permite crear SC de tipo **hostPath**
```bash
kubectl get sc
```
## Crear Storage Class
```bash
kubectl apply -f sc-mongo.yaml
kubectl get sc
kubectl describe sc estado
```
## Crear Service
```bash
kubectl apply -f servicio-mongo.yaml
kubectl get svc
```
Para que sea un servicio de tipo Headless debe tener esta propiedad: **`clusterIP: None`**, para que no se balancee en las distintas IPs y apunte a donde debe.
## Crear StatefullSet
```bash
kubectl apply -f mongo.yaml
kubectl get pod
kubectl get statefulset
kubectl describe statefulset mongo
kubectl get pvc
kubectl get pv
kubectl describe pod mongo-0
```
# Habilitar las replicas
```bash
kubectl exec -it mongo-0 -- bash

mongo

rs.initiate({_id: "rs0", version: 1, members: [{ _id: 0, host :"mongo-0.mongodb-svc:27017" },{ _id: 1, host: "mongo-1.mongodb-svc:27017" }, { _id: 2, host: "mongo-2.mongodb-svc:27017" } ]});

rss.conf()

exit
exit

kubectl exec -it mongo-0 --bash

mongo

exit
exit
```
# Desplegar mongo-express
```bash
kubectl apply -f mongo-client.yaml
kubectl get svc
kubectl get pods
minikube ip -p cluster1
```
Abrimos el navegador y colocamos la IP:30570 con el puerto del servicio.
Creamos una base de datos **db1**, luego creamos una coleccion **c1**, finalmente creamos un **Nuevo Documento**
#### Conexion a la mongodb
```bash
kubectl exec -it mongo-0 -- bash
mongo
show dbs;
use db1;
show collections;
```
#### Ingresar en el segundo pod
```bash
kubectl exec -it mongo-1 -- bash
mongo
show dbs; # Aqui nos va dar un error dado que es un esclavo
rs.secondaryOk()
show dbs;
use db1;
show collections;
```
No basta con crear el **StatefulSet** para la replicas, es el software que hay dentro tiene que ser el obligado cumplidor de que la replica o la sincronizacion se lleva acabo satisfactoriamente entre los **pods**, porque sino voy a tener tres pods que en si mismo son independientes.
# Escalar 
```bash
kubectl get pods
kubectl scale statefulset mongo --replicas=4
kubectl get pods
```
Tenemos tres pods y vamos a crear un cuarto, este no se crea si el pod previo no esta funcionando correctamente.
```bash
kubectl scale statefulset mongo --replicas=5
kubectl get pods
```
# Desescalar
```bash
kubectl scale statefulset mongo --replicas=4
kubectl get pods
kubectl scale statefulset mongo --replicas=3
kubectl get pods
```
Cuando se desescala o escala lo hace de forma ordenada. Cuando escala, el identificador aumenta de 3 a 4, y cuando desescala lo invierte si esta en 4 lo baja a 3. No toma cualquier pod lo realiza de forma secuencial.
# Eliminar un pod
```bash
kubectl delete pod mongo-1
kubectl get pods
```
Si nosotros intentamos eliminar mongo-1 el va a intentar recrear mongo-1, siempre lo recrea con el mismo nombre.
Como podemos ver la escalada, desescalada y la eliminacion son controladas, no como en un deployment que no se cual va escalar, desescalar o eliminar.
# Servicios en StatefulSet
Nos conectamos a un pod
```bash
kubectl exec -it mongo-0 -- bash
```
Va depender del DNS que hayamos instalado, pero en esta caso como estamos usando minikube.
```bash
cat /etc/resolv.conf
nslookup mongodb-svc
nslookup mongo-0.mongodb-svc
```
Conectarme a mongo-express
```bash
kubectl get pod
kubectl exec -it pod/mongo-express-<hash> -- bash
cat /etc/resolv.conf
nslookup mongo-0.mongodb-svc.curso.svc.cluster.local
nslookup mongo-1.mongodb-svc.curso.svc.cluster.local
nslookup mongodb-svc.curso.svc.cluster.local
```
La diferencia en un Statefulset es que voy a tener en nombre del servicio con su IP correspondiente.