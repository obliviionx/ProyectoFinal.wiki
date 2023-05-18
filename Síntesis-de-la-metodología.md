
En este proyecto se utilizó Virtualbox, Mininet y Pox (controlador SDN de código abierto que permite a los investigadores desarrollar y ejecutar sus propios controladores personalizados utilizando el lenguaje de programación Python), como implementadores del protocolo OpenFlow, y se construirán algunas redes utilizando primitivas SDN.

### Parte 1
En la primera parte, se construyó una red completa con varios conmutadores capaces de gestionar el tráfico en una topología estática. Y en la segunda parte, se implementará un enrutador IP de aprendizaje de capa 3 que gestione ARP y enrute el tráfico dinámicamente entre subredes.

Imagen de referencia de la topología:
![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/8d15ebec-9052-4892-92a7-d4c7cede6495)

<img width="328" alt="Screenshot 2023-05-18 at 10 19 47 AM" src="https://github.com/obliviionx/ProyectoFinal/assets/93276000/f605a15c-d1e5-465e-9aea-bbcc0b996568">

En este proyecto se debe permitir la transmisión de tráfico entre todos los hosts autorizados de la empresa. Se permite inundar en el tráfico en los routers secundarios (s1,s2,s3,dcs31) utilizando un puerto de destino of.OFPP_FLOOD. Sin embargo, en el router central (cores21) se especificarán los puertos específicos para todo el tráfico IP. 

Además, mientras que todos los hosts autorizados deberían poder comunicarse entre ellos y el servidor del centro de datos, necesitamos proteger la red de la Internet no confiable (hnotrust1), y se cuenta con los siguientes requisitos:

Bloquear todo el tráfico IP desde hnotrust1 a serv1, mientras se sigue permitiendo a los hosts normales (h10, h20, etc.) comunicarse con hnotrust1.
Para evitar que Internet descubra las direcciones IP internas, se quiere bloquear todo el tráfico ICMP desde hnotrust1 hacia los hosts normales (h10, h20, etc.) y serv1.


En este caso, creamos un controlador Pox con las siguientes características: 

Todos los nodos pueden comunicarse EXCEPTO
* hnotrust1 no puede enviar tráfico ICMP a h10, h20, h30, o serv1 (pero debería poder enviar tráfico IP a hosts).
* hnotrust1 no puede enviar tráfico IP a serv1.


A continuación se puede ver en el controlador como se reenvia todo el tráfico a todos los puertos y se define el flood en cada uno de los switches.

<img width="787" alt="Screenshot 2023-05-18 at 10 30 21 AM" src="https://github.com/obliviionx/ProyectoFinal/assets/93276000/91cb17b0-6149-4807-bca5-2165549c79d2">

Seguido a esto, se hizo la respectiva programación que prohibe todo paquete ICMP que llegue de hnotrust.

<img width="739" alt="Screenshot 2023-05-18 at 10 36 05 AM" src="https://github.com/obliviionx/ProyectoFinal/assets/93276000/add9bb85-3f00-4203-a2eb-fc10aafaa5d5">


### Parte 2

Para la parte 2, se extendió el código de la parte 1 para implementar un router de nivel 3 más realista a partir del switch cores21. Para la topología, de nuevo proporcionamos un archivo (part2.py). La diferencia entre las topologías part1.py y part2.py es que ya no hay un mapeo estático de direcciones L3<->L2 cargado en cada host, y la ruta por defecto 'h{N}0-eth0' fue cambiada a 'via 10.0.{N}.1' donde '10.0.{N}.1' es la dirección IP de la puerta de enlace (es decir, router) para esa subred en particular. Esto cambió la red de una red conmutada (con hosts enviando a una dirección MAC) a una red enrutada (hosts enviando a una dirección IP que puede requerir una pasarela fuera de la red L2). 

Esto requiere una implementación de forma dinámica. No puede instalar rutas estáticas al inicio. En su lugar, el router aprendió qué puertos y qué direcciones L2 corresponden a direcciones L3 particulares, y se instalaron las reglas apropiadas en el switch cores21 dinámicamente.

<img width="1083" alt="Screenshot 2023-05-18 at 11 37 39 AM" src="https://github.com/obliviionx/ProyectoFinal/assets/93276000/9014e767-a002-4fce-abe8-1f3f801b5583">

En este caso, ya que no se puede instalar rutas estáticas en cores21 al inicio. El router debe aprender qué puertos y qué direcciones L2 corresponden a direcciones L3 particulares. Esto se implementó con las reglas apropiadas en el switch cores21 dinámicamente, como puede verse a continuación siguiendo las recomendaciones de la lectura recomendada. En este caso, pudo ser inferida procesando el contenido de los mensajes ARP recibidos.
![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/039d31a2-ab84-4590-b66b-08908ea25209)

Los paquetes no manejados por las reglas del enrutador serán reenviados a este método para ser gestionados por el controlador, como se evidencia a continuación:

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/d5aa0863-fab8-42a0-b860-acff2346d837)


En resumen, la implementación realizará lo siguiente:

* Manejar el tráfico ARP en múltiples subredes (sin reenvío)
* Generar respuestas ARP válidas cuando sea necesario
* Reenviar tráfico IP a través de redes L2 así como dentro de ellas (lo que puede requerir actualizar la cabecera L2)
* Aprender dinámicamente la topología L3 de la red (qué subredes son accesibles en qué puertos) a través del tráfico ARP snooping (u otro método).
* Permitir que todos los hosts se comuniquen bidireccionalmente con el servidor y entre sí después de que se hayan aprendido las direcciones de destino.
* Evitar que hnotrust1 envíe tráfico IP a serv1
* Evitar que hnotrust1 envíe ICMP a cualquiera de los hosts regulares (h10, h20, etc.) o serv1
* Permitir comunicación IP bidireccional entre hosts regulares (h10, h20, etc.) y hnotrust1


