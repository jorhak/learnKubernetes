Esta instalacion la hacemos en un entorno virutal donde tenemos un Control Plane y dos Worker Nodes.
Cuando instalo un cluster con kubeadm, tengo un inconveniente y es que por defecto no cuenta con un recurso el balanceador (load balancer) que balancee las peticiones de acceso para que llegen a los controladores ingress, la forma mas facil de utilizar es la de NodePort.
[Instalar Ingress Controller](https://kubernetes.github.io/ingress-nginx/deploy/#bare-metal-clusters)
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/baremetal/deploy.yaml
```

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Ya tenemos instalado **Ingress Nginx** en nuestro cluster. Para hacer pruebas ejecutamos el fichero ingress1.yaml, previo se debe tener el pod y el servicio creado.

La diferencia son los metodos de instalacion para los distintos proveedores en nuestro caso estamos usando el de la comunidad.

Como vimos en minikube lo que debemos hacer es agregar el plugin y con kubeadm debemos instalar el de la comunidad.