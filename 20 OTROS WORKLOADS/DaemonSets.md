# WorkSpace
```bash
cd /home/jon/Documents/kubernetes/20 OTROS WORKLOADS/recursos/daemonSet
```
Lo que hace es que cuando lanzo un **DaemonSets** genera un pod en cada nodo del cluster, si aumento los nodos automaticamente le va asignar un pod.
Para que son utiles los **DaemonSets** normalmente para usar procesos o ejecutar procesos que debo lanzar en cada nodo.
- Supongamos que tenemos un backup y queremos hacer un backup de ese nodo cada cierto tiempo en una cabina comun (un disco comun), cada que se ejecute el pod se va ejecutar en cada nodo.
- Supongamos que deseamos monitorear el cluster con algun producto elasticSearch, prometheus. Puedo hacer que en cada uno de los nodos se ejecute el pod que monitorice ese nodo y mande la informacion a donde sean.
- Supongamos que deseamos guardar todos los logs que se vayan generando dentro de ese nodo, y igual los quiero llevar a un disco compartido, quiero que almacene todos los logs de los nodos.

Por ejemplo **DaemonSets** no sirve para tener frontales, por decir, de tipo web. No se puden usar servicios con los daemonSets.
# DeamonSet Logstash
Permite recoger ficheros de logs, carga y los manda a un **elasticsearch**.
Este es un ejemplo tipico donde se quiere que se ejecute un logstash en cada nodo que va lanzar los logs a un determinado sitio.
```bash
kubectl get nodes
kubectl apply -f daemonset-logstash.yaml
kubectl get pods
kubectl get pods -o wide
```

Que pasa si agrego un nuevo nodo va agregar un pod a ese nuevo nodo?
```bash
minikube node add -p cluster
```
Con esto vamos agregar un nuevo nodo y se va tener que agregar un pod a ese nodo.
```bash
kubectl get pods
kubectl get pods -o wide
kubectl get daemonset
```