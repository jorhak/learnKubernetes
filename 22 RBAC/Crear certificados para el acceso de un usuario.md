# Generar clave privada
```bash
mkdir certs && cd certs
openssl genrsa -out desa1.key 4096
cat desa1.key
cat desa1.crs.cnf
openssl req -config desa1.crs.cnf -new -key desa1.key -out desa1.csr
```

```bash
cat << EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1beta1
kind: CertificateSigningRequest
metadata:
  name: desa1-req-auth
spec:
  groups:
  - system: authenticated
  request: $(cat desa1.csr | base64 | tr -d '\n')
  usages:
  - digital signature
  - key encipherment
  - server auth
  - client auth
EOF
```
Copiamos y ejecutamos en la terminal.

```bash
kubectl get csr
```
Aprobar certificado
```bash
kubectl certificate approve desa1-req-auth
kubectl get csr
```
## Copiar componente
Vamos a recuperar el certificado
```bash
kubectl get crs desa1-req-auth -o jsonpath='{.status.certificate}' | base64 --decode > desa1.crt
```
# Configurar config para acceder con el usuario
```bash
mkdir .kube && cd .kube
cp /home/<user>/.kube/config .
vi config
```

```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority: /home/kubernetes/.minikube/ca.crt
    server: https:192.168.99.101:8443
  name: minikube
contexts:
- context:
    cluster: minikube
    namespace: ventas
    user: desa1
  name: desa1-context
current-contex: desa1-context
kind: Config
preferences: {}
users:
- name: desa1
  user:
    client-certificate: /home/kubernetes/certs/desa1.crt
    client-key: /home/kubernetes/certs/desa1.key
```
La forma correcta seria crear un usuario linux y colocar esta configuracion en el usuario.
Para fines educativos no lo vamos hacer de esa forma.
```bash
kubectl --kubeconfig=/home/kubernetes/certs/.kube/config get pods
```
Nos va dar un error de forbidden y esta bien porque nuestro usuario desa1 no tiene ningun permiso. Acabamos de crear nuestro usuario pero no le hemos dado ningun rol, por lo tanto no tiene ningun permiso para trabajar.