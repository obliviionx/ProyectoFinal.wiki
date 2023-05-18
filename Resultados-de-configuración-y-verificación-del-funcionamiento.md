Logramos configurar todo según las páginas brindadas por el profesor, clonando primeramente el github y allí buscando la forma de configurar todo perfectamente mediante los controladores. Todo salió según lo estipulado y podremos ver la verificación a continuación. Primero abrimos el controlador de la parte 2:

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/0fb4af86-3cd9-4f2c-8efe-d71052a589d4)

Acá se evidencia la apertura del controlador.

Por otro lado, debemos abrir una interfaz nueva y allí correr el proyecto.

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/ef1de8db-f5c9-4f53-8233-d49169a30942)

acá se puede evidenciar que el proyecto empezó a correr.

Luego realizamos un primer ping all:

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/f1975419-15a3-4f2f-a860-ebcdec4184e1)

Al inicio vemos muchos fallos, puesto que apenas se está armando la tabla de enrutamiento. Hnotrust no puede enlazar trazas ICMP que son las que utilizan el ping. Es decir, fallan todos porque es lo que está haciendo el firewall. Hnotrust no puede mandar ni recibir peticiones ICMP.

Volvemos a realizar un ping all: 

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/fc91cfc7-f972-4ea1-afa9-6eebe14f9cf9)

Ya podemos ver que todo quedo bien, como la tabla de enrutamiento está llena no va a fallar. 

También hicimos las pruebas con el otro comando iperf y podemos ver que todo esta perfecto.

![image](https://github.com/obliviionx/ProyectoFinal/assets/87861344/f89c0f34-9543-4ca2-8a9a-9a5be128740a)
