# Workspace
```bash
cd /home/jon/Documents/kubernetes/20 OTROS WORKLOADS/recursos/cronjob
```
Vamos hablar de los trabajos planificados, que diferencia hay con los **jobs** anteriores, basicamente cuando un job se lanza este se completa y se termina. En cambio los **CronJobs** se ejecutan de manera planificada, cada cierto tiempo.
# CronJob Ejemplo
```bash
kubectl apply -f cronjob.yaml
kubectl get pods
kubectl logs cron-job1-<hash>
kubectl logs cron-job1-<hash> 
```