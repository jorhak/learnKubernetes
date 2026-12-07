# WorkSpace
```bash
cd /home/jon/Documents/kubernetes/20 OTROS WORKLOADS/recursos/job
```
Es un componente, proceso que se lanza en un momento determinado, termina su trabajo, se completa y se sale del pod. Sus estados son: Completado o Error.
Cuando se lanza no esta continuamente funcionando como otros pods sino que se lanza nuevamente para una tarea concreta: para hacer un backup, algun proceso que quiero realizar cada cierto tiempo.
Tambien tenemos otro CronJob estos se puden planificar: por ejemplo lanzar todos los dias a las 17:00, los **Jobs** no son proceso individuales que yo lanzo en un momento determinado para terminar alguna tarea (procesos por lotes).
# Ejecutar job
```bash
kubectl apply -f job.yaml
kubectl get pod
kubectl get job
kubectl logs job1-<hash>
kubectl describe job job1
```

Hay algo diferente en los Jobs y es que no se pueden modificar, si modificamos nuestro job.yaml y lo volvemos a ejecutar nos va dar un error. Lo que debemos hacer es eliminar ese **Job** y volver a ejecutarlo.
```bash
kubectl delete job job1
kubectl apply -f job.yaml
kubectl get pod
kubectl logs job1-<hash>
```
# Job con varias replicas
Podemos lanzar jobs que tengan mas de una replica?
La respuesta es si. Tenemos un proceso que deseamos que se ejecute de forma masiva. Imaginar que deseamos actualizar una base de datos de tipo datawarehouse a partir de base de datos individuales. A lo mejor lo queres hacer en un proceso batch de manera masiva para eso necesitamos multiples jobs que hagan ese trabajo.
```bash
kubectl apply -f job-varios.yaml
```
# Job en paralelo
```bash
kubectl apply -f job-paralelo.yaml
kubectl get jobs
kubectl describe job job3
```
#### Borrar todos los job del namespace
```bash
kubectl delete job --all -n curso
```
# Jobs con problemas
Si un **job** falla el intenta volver a lanzar el job una y otra ves. Como evitamos este comportamiento?
```bash
kubectl apply -f job-limit.yaml
kubectl get pod
kubectl logs job4-<hash>
```

En la propiedad de **spec** debemos agregar:
```text
spec:
  backoffLimit: 2
  template:
```
Se va detener en el tercer intento, uno pensaria que se va detener en el segundo intento pero no, hace uno mas y recien se detiene.
Eliminamos el job para volver a ejecutarlo:
```bash
kubectl delete job job4
kubectl apply -f job-limit.yaml
kubectl get pod
kubectl describe job job4
kubectl get pod
```
De esta forma solo vamos a tener tres intentos, de lo contrario seguiria intentando.

Tambien hay otra propiedad muy interesante en el que se le dice de cuanto tiempo puede trabajar un job antes de detenerse si no se termina correctamente.
Modificamos el fichero job-limit.yaml:
```text
spec:
  activeDeadlineSeconds: 15
  template:
```
Si en 15 segundos no haz conseguido lanzar el job parate.
```bash
kubectl delete job job4
kubectl apply -f job-limit.yaml
kubectl get pods
kubectl get jobs
kubectl describe job job4
```