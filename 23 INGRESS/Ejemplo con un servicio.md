# Workspace
```bash
cd /home/jon/Documents/kubernetes/23 INGRESS/recursos
```

Previamente tenemos que crear un pod con apache y un servicio de tipo nodeport que apunte al pod.
Debo agregar el host a mi DNS.
# Aplicar ingress
```bash
kubectl apply -f ingress1.yaml
```
# Configurar DNS
```bash
minikube ip -p cluster1
vi /etc/hosts
```

Agregamos la ip con el host del ingress
```
192.168.34.34 curso.prueba.com
```

Abrimos el navegador y colocamos el host
```bash
curso.prueba.com
curso.prueba.com/apache
```
# Ejemplo con dos servicios
Nos creamos un pod con Nginx y un servicio de tip nodePort que apunte a ese pod.
## Aplicar ingress
```bash
kubectl apply -f ingress2.yaml
```