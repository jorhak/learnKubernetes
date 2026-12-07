Otras cargas de trabajo que podemos utilizar dentro de K8S para lanzar **pods**.
Que otros workloads podemos utilizar?
- StatefullSets: mantienen el estado, son diferentes a los **deployment** que son stateless no tienen estado.
- DaemonSets: Son unos despliegues concretos que hacen que cada nodo del cluster tenga un pod de este recurso. Sirven para monitorizacion, gestion de logs, etc.
- Jobs: Son recursos que nos permiten lanzar tareas de tipo bach (tipo lote por decir) en un determinado tiempo.
- CronJobs: Jobs que se pueden planificar para que se ejecuten en un momento dado en el tiempo o tambien bajo cada cierto tiempo (todos los dias a tal hora).