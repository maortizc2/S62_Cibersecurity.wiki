## Notas
- JDVC: java data base conection
- monolito: todo el servidor contiene el backend el frontend y la gestion de datos.( Al caerse uno, se caen todos, es económico pero a gran escala no es funcional)
- microservicios: 
- API: servicio que corre en el backed 
- swagger: documentacion de API's estandarizada ayuda al desarrollo moderno, conjunto de herramientas que funcionan como diccionario. 
- Es seguro uno mandar un query por metodo post? R/= no es muy seguro, la mejor forma es que la API haga la consulta a la base de datos, no la url.


## HTTP codes 
<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/2620df27-be9d-47b7-aaa4-15434247c584" />

- Ejemplo: al generar un 503, que es cuando el front no conecta con el back, se puede volver una vulnerabilidad y al momento de generar ese protocolo, generas un DoS
> DoS, es la denegación de servicios de alguna forma, se conocen dos formas

## HTTP Methos 
- get: solicita informacion, la informacion va en el head.
- post: envia informacion, la informacion que envia va en el body.
- put: modifica informacion desde la raiz
- head: pregunta por una respuesta identico a GET request, el envió es mas eficiente, no tiene una respuesta en body(es donde se concentran los datos). Sirve para ver que esta funcional
- delate: elimina desde la raiz.
- connect: establece un tunel para saber si el servidor esta bien.
- options: describe la comunicacion que hay entre servicios, ejermplo del borrado de estudiantes en la base de datos ya que encontro con el options el delete.
- Trace: donde estan los recursos  
- Patch: para debug 

## Autenticacion y autorizacion
Autenticacion es quien es usted?, identifiquese. en la autorizacion son los permisos que tiene el usuario.
- MFA
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/7d54302b-d478-480c-8093-e6061e8e5531" />

- OTP: one time password 

## URL, URI and Parameters

**https://www.markdownguide.org/basic-syntax/**

- https: protocolo 
- wwww.: subdominio
- marketdownguide.org: dominio 
- .org: TLD
- /basic-sytax: path
