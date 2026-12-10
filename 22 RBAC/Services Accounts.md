Hay dos tipos de usuario:
- Service Accounts (Gestionado por k8s)
- Usuarios normales

Recordar que k8s no tiene una API concreta para manejar usuarios, sino que es totalmente externo a k8s.

Que es un Service Account?
Nos permite darle identeidad a un pod para que pueda acceder al API SERVER.
Debemos tener en cuenta una cosa, si dejaramos libres a los pods cuando alguien crea un pod para poder hacer llamada internamente al API SERVER estaria ante un grave problema de seguridad, esto quiere decir que cualquiera  puede crear un pod externamente yo me lo bajo lo ejecuto como deploy por ejemplo y de pronto ese pod puede tener acceso a todo mi entorno a traves del API SERVER.
# Como funciona un SA. Integracion con el POD
```bash
kubectl get sa
kubectl get sa --all-namespaces
kubectl describe sa default
```
Podemos preguntarnos si esta SA esta a nivel de namespace o de cluster y es siempre a nivel de namespace.
Cada que me creo un deploymen o pod se le va a dar por defecto este default service account.

Para que sirve un Service Account?
Sirve para que un pod pueda lanzar comandos contra el API SERVER. Por defecto el service account **default** no puede hacer nada (no tiene permiso), pero tiene que tener un service account porque asi lo dice la especificacion.
```bash
kubectl run apache1 --image=httpd
kubectl get pod apache1 -o yaml
```

Otra pregunta seria, Ya le he dado el Service Account pero como este pod se autentica con el API SERVER.
```bash
kubectl describe pod apache1
```
Nos dirigimos a **Mounts**
```bash
kubectl exec -it apache1 -- bash
cd /var/run/secrets/kubernetes.io/serviceaccount
ls -l
```
Copiamos el token y abrimos nuestro navegador en la pagina [jwt.io](https://jwt.io)

Cuando me cree un Service Account este lo debo injectar en el pod, mi pod asumira ese Service Account y ahora si que podra hacer ciertas cosas contra mi API SERVER.
# Comprobar que el SA Default no tiene permisos
Vamos hacer un ejemplo de como podemos utilizar o acceder al API SERVER a traves de uno de nuestros SERVICE ACCOUNTS.
Lo primero que vamos hacer es comprobar que efectivamente nuestro pod no puede hacer nada, no puede llamar al API SERVER porque realmente no tiene permisos para hacer nada.
```bash
kubectl get pod
```
Vamos a ver que no puedo acceder a esa api de forma directa
```bash
kubectl exec -it apache1 -- bash
curl
curl -X GET https://kubernetes/api
```
Nos va dar un error: Estas intentando acceder a esta api pero no tienes un certificado valido que me estes mostrando.
Donde tenemos ese certificado
```bash
cd /var/run/secrets/kubernetes.io/serviceaccount
ls -l
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
curl --cacert $CA -X GET https://kubernetes/api
```
Ya no me da el error de certificado, pero me da otro error: Lo siento mucho pero por defecto los usuarios anonimos no pueden acceder a la api. Por lo tanto no solo necestio el certificado para autenticarme sino que tambien necesito el token, el token que yo ofresco para trabajar.
Para el token necesito el contenido, en **cacert** necesitaba la direccion del fichero.
```bash
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
echo $TOKEN
curl --cacert $CA -X GET https://kubernetes/api --header "Authorization: Bearer $TOKEN"
```
Ahora si me deja entrar, aunque se un usuario que no tiene permisos si que pudedo hacer una llamada a la api, otra cosa es que dentro no pueda hacer nada. Porque no tengo permisos.
```bash
curl --cacert $CA -X GET https://kubernetes/api/v1/namespaces/default/pod --header "Authorization: Bearer $TOKEN"
```
Me va dar el error: Lo siento mucho pero no puedes listar los recursos pod dentro de la namespace default. Forbidden.
Me perminte hacer un login pero no me permite hacer ninguna otra cosa.
Ahora si abrimos otra terminal y ejecutamos:
```bash
kubectl get pod
```
Nos va dejar ver los pods porque estamos usando las credenciales y tokens del fichero **.kube/config**.
# Crear un Service Account, un Secret y asociarlo a un pod
#### Workspace
```bash
cd /home/jon/Documents/kubernetes/22 RBAC/recursos/service-account
```
### Aplicar Service Account
```bash
kubectl apply -f sa.yaml
kubectl get sa
```
### Aplicar Secret
```bash
kubectl apply -f secret.yaml
kubectl get secret
kubectl describe secret sa1-token
```

Como podemos asociarlo a un determinado pod, mira pod no utilices el service account por defecto, sino quiero que utilices el service account que acabo de crear que se llama sa1.
### Aplicar deploy
```bash
kubectl apply -f deploy_nginx.yaml
kubectl get deploy,pod
kubectl describe pod nginx-d-<hash>
kubectl get pod -o yaml | grep service
kubectl exec -it nginx-d-<hash> -- bash
ls /var/run/secrets/kubernetes.io/serviceaccount
```
Dentro del _spec_ vamos a ver una property **serviceAccount: sa1**, con esta property es que le asigno un service account a un pod.
No voy a realizar las pruebas porque me va seguir rechazando, puesto que este service account no tiene ningun tipo de permiso.
# Asignar permisos a un Service Account y probar el pod
### Aplicar Role
```bash
kubectl apply -f role.yaml
kubectl get role
kubectl describe role sa-role
```
Como asocio este role al service account?
```bash
kubectl apply -f binding.yaml
kubectl describe rolebinding binding-sa
```
### Realizar pruebas
```bash
kubectl get pod
kubectl exec -it nginx-d-<hash> -- bash
```

```bash
CA=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)

curl --cacert $CA -X GET https://kubernetes/api --header "Authorization: Bearer $TOKEN"

curl --cacert $CA -X GET https://kubernetes/api/v1/namespaces/default/pod --header "Authorization: Bearer $TOKEN"
```
Ahora si nos va devolver los pod, si quiero acceder a otra cosa, por decir, los service account no me va dejar porque no tengo esos permisos. Forbidden.