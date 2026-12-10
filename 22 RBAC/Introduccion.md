Debemos tener en cuenta de todos los objetos que hemos visto hasta ahora no hay una API que implemente la gestion de usuarios no hay un:
```bash
kubectl create user
kubectl create group
```
Es decir, no hay un componente especifico en el core de k8s que nos permita trabajar con: usuarios, grupos, permisos, etc.

  Esto hay que hacerlo de forma externa, habra un administrador que se encargara de gestionar los usuarios por fuera para que luego se puedan conectar a la base de datos de una manera mas transparente.
Algunas opciones son:
- Certificados
- Tokens
- Basic Authentication
- OAUTH2

Nosotros vamos a ver el de certificados, por el motivo de que lo vamos a encontrar en la mayoria de los sitios.

Vamos a tener una serie de usuario (usuarios externos) o un componente muy especifico que es un Service Account.
**Service Account**: no es nada mas que un usuario de servicio que creamos internamente dentro de k8s y solo para la gestion interna de determinados componentes.
Recursos, estos clientes necesitan acceder a recursos (pods, service, job, deploy, etc).
Verbos - Operaciones, que es lo que puedo hacer (list, create, delete, watch, get, etc).

Los Roles son un conjunto de permisos que identifican que es lo que se puede hacer contra un objeto. Un rol va identificar recursos y va identificar verbos y por supuesto la namespace donde se reproduce. Los Roles son siempre de namespace, siempre debe estar asociado a una namespace.

Cluster Role son como los roles tambien podemos dar los permisos sobre distintos recursos pero lo podemos hacer a nivel de cluster, estan en un ambito superior al del rol.
Por ejemplo un cluster rol puede definir acceso a los nodos que es un objeto de cluster y no de namespacer.
Como asigno los cluster role a los usuarios o a los clientes, utilizando un RoleBinding, una asociacion entre el rol y el cliente, y un ClusterRoleBinding, es decir, una asociacion entre el cluster role y el cliente
