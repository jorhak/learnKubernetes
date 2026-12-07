Vamos a ver otros componentes que trabajan en K8S, recordar que un Workloads no es nada mas que un recurso que ejecuta **Pods** por debajo.
Solo hemos visto los **Deployment** que nos permiten generar _pod_ para que hagan algo.
- Los **deployment** tienen una caracteristica que son sin estado, son de tipo Stateless y por lo tanto me son utiles para aplicaciones de tipo frontal o middleware, en los que guardar datos de la sesion o del trabajo no son habituales.

- Recordar que los ReplicaSet estan asociados a un Deployment.

- StatefullSet que son diferentes a los deployment en el sentido de que nos permiten tener aplicaciones con estado. Lo cual esta muy bien para aplicaciones de alta disponibilidad, persistencia completa. Suelen ser utiles para backend, procesos automatizados (StatefullSet, DaemonSet, Job).

- DaemonSet es un conjunto de pods muy interesantes porque lo que hacen es tener un pod en cada nodo, esta muy bien cuando quiro hacer login, monitorizacion.

- Job y CronJob son workloads que se lanzan en un momento determinado y que suelen ser de tipo bach (de tipo lotes), por ejemplo: backup, copia de un fichero cuando se copia a otro sitio. Y luego ya no se necesitan mas.

- Custom resource crear nuestros propios workloads si tenemos el conocimiento,