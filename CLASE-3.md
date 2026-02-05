## DATOS
- bit: 4 
- bytes : 8 
- nibble : 16 
- Linux es le principio de la seguridad, el sistema Linux tiene una cosa que se llama kernel.
- ARP: es el protocolo para buscar el link de la MAC
- Una red puede ser publica y privada al mismo tiempo, depende desde que punto de vista se vea. 
- Todo el internet es cableado y todos los paises estan conectados a estados unidos para tener conexion a internet.
- Puerto de un sistema: 65535 
- aircrack-ng curioso ejercicio de wifi

## Comandos basicos de linux
### Navigation
- pwd // print working directory
- cd // change directory
- ls // list files
- cat // show what is into the file 

### Permissions
- chmod // change mode, cambia los permisos (lectura, escritura, ejecucion)
- chown // change owner, cambia los permisos del owner, le da los permisos a otros usuarios (7,7,7 -> permisos a todos)
- rwx // read, write, execute

### File manipulation 
- mkdir // make directory
- cp // copy
- mv // move
- rm // remove
- touch // create file 

### System and network 
- ifconfig // interface confing 
- kill // terminate process 
- top // show all the process running in the machine 
- htop // same as top but pretty 


## Modelo OSI
Este modelo estandariza cómo los sistemas de comunicación interactúan, permitiendo que diferentes tecnologías y protocolos trabajen juntos de manera eficiente. Cada capa del modelo tiene funciones específicas y se comunica con las capas adyacentes, facilitando la interoperabilidad entre sistemas heterogéneos. Las capas son:

1. Capa Física -> _Fisical cabling_. Maneja la transmisión de datos en forma de bits a través de medios físicos como cables o señales inalámbricas.
2. Capa de Enlace de Datos -> _L2 switches, routers_ .Garantiza la transferencia de datos sin errores dentro de una misma red, dividiendo los paquetes en tramas.
3. Capa de Red -> _l3 switches, routers_ .Se encarga del enrutamiento y direccionamiento de datos entre diferentes redes, utilizando protocolos como IPv4 e IPv6.
4. Capa de Transporte -> _TCP, UDP_ .Asegura la entrega confiable de datos entre dispositivos, utilizando protocolos como TCP y UDP.
5. Capa de Sesión -> _SQL,RPC,NFS_ .Administra las conexiones entre aplicaciones, estableciendo, manteniendo y finalizando sesiones.
6. Capa de Presentación -> _JPG, MPEG, PHG_ .Traduce, comprime y cifra los datos para que sean comprensibles por la capa de aplicación.
7. Capa de Aplicación -> _FTP,HTTP,SMTP_ Proporciona servicios directamente al usuario final, como HTTP, FTP o SMTP.

## TERMINOS 
### IP y MAC
IP: publica 
MAC: privada
### DNS 
Es el traductor de nombre a IP
### ARP
adress resolution protocol, used to find the mac address (physical address) of a device on a local network when only its IP address is known.

## Ports 
- 0 - 1023: well-known ports
- 1024 - 49151: registered ports
- 49152 - 65535: Dynamic/private ports 

## Protocols 
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/dfc57e69-7d1e-4195-b00e-c9b5f7849791" />

- Todo protocolo tiene forma segura de ser usado.


## VPN
- Es como una caja fuerte y una mascara para acceder a una página web aparte 




