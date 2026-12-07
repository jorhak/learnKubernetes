Una sonda es un componente que puede asociar a un **pod**, con lo cual puedo comprobar si lo que hay dentro esta funcionando correctamente.
Esto nos sirve muy bien cuando el **pod** esta arrancado (esta funcionando), con lo cual todo parece estar bien pero en realidad lo que esta dentro no funciona, por lo tanto cuando intento acceder no me funciona correctamente.
Hay dos tipos de **sondas**
- Liveness
- Readiness
La principal diferencia es que hago cuando hay un error, lo tiro todo, reboto, etc.
## Sondas command
Es un componente que lanzo un comando para saber si ese **pod** esta funcionando correctamente, por ejemplo, un comando de OS.
## Sondas socket
Comprueba si hay un determinado socket abierto dentro de **pod**, un ejemplo tipico puede ser **mysql**.
## Sondas http
Estan pensadas en aplicaciones web, son sondas que hacen ping a una url para ver el acceso.
# Sondas
Una sonda es un objeto que nos va permitir realizar determinados diagnosticos sobre los **pods** de K8S. Basicamente lo que haces es ver que nuestro entorno este bien.
Tenemos tres tipos de sonda
- Comando: Aquellas que lanzan un comando dentro de un contenedor, por ejemplo: un echo, un script que nos devuelva algo y con ese algo podamos comprobar si el contenedor esta bien o no esta bien.
- Http Get: Como muchos de los contenedores frontend que vamos a tener no son nada mas que aplicaciones web. La prueba seria consultar si la web esta respondiendo, es muy facil hacer este tipo de sondas con aplicaciones de tipo web.
- Socket: Puedo acceder por este puerto, si pudo acceder quiere decir que el contenedor esta vivo, activo. Si me responde una llamada a un socket el contenedor me esta respondiendo.

Las **sondas** me pueden dar tres tipos de respuestas:
- Success
- Failure
- Unknown
# Tipos de comportamiento
Vamos a tener tres tipos de comportamiento de las **sondas**:
- **Liveness**: Estas sondas nos permiten saber, conocer si nuestro pod esta funcionando.
- **Readiness**: Si el contenedor esta listo para dar servicios, esto que quiere dicer, puede que mi contenedor este funcionando pero la aplicacion que hay dentro no. Supongamos que tengo un contenedor que tiene un **mysql**, y la base de datos se ha caido, esta roto (acacharado) y esta ahi sin funcionar, pero el contenedor sigue vivo, activo, aceptando peticiones pero no le llegan a la base de datos por que se ha estropeado. En este caso no queremos matar al contenedor porque la base de datos puede estar en ese momento en un estado **mal** que luego se pueda recuperarse o que haga pensar que es un error temporal. Quitan la IP del contenedor de la lista del servicio, lo dejan inaccesibe, lo dejo en cuarentena y luego sigo probando en el momento en que la sonda vuelva a dar **OK** el contenedor se vuelve a activar.
- **Startup**: Lo  unico que me dice es si la aplicacion dentro del contenedor esta bien, a arrancado correctamente entonces continuo. De hecho cuando la sonda de startup esta haciendo su trabajo no puedo tener ninguna de las otras dos.