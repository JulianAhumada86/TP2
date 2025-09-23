Como aplicacion base voy a usar el siguiente repositorio sacado de internet
https://github.com/parzibyte/api_rest_go_mysql

Esta todo subido al repo donde esta este archivo decisiones
https://github.com/JulianAhumada86/TP2

Elegí esta api porque es sencilla y esta en go, que es un lenguaje fresco que ya dockerice, por ende tengo experiencia y se los desafios a los que me puedo enfrentar. 

Ahora paso a configurar mi entorno Docker de go. Use la misma version de go que uso en mi gomod y tambien use la tecnica multi stage para evitar tener tanto peso en mi imagen. Osea primero copie los archivos que tienen las dependencias, instale las dependencias y compile. Por ultimo solo copie el codigo ya compliado. 

Expuse el puerto 8000 del contenedor, que es el que usa mi app de go.

Use alphine linux porque es la de tamaño mas reducido. 


despues pase a subirlo a docker hub con la convencion:
<usuario_dockerhub>/<nombre_del_repositorio>:<tag>

y me quedo asi 
docker tag videojuegos:v1 julianahuma/videojuegos:v1
y despues lo tagie y lo pushie.

https://hub.docker.com/repository/docker/julianahuma/videojuegos/



los puntos 4 5 y 6 los hice juntos, ya que voy a crear dos volumenes persistentes, uno para qa y otro para prod. Asi mantengo al base de datos aislada. 

Elegi mysql porque es el que venia en la api.

A la hora de usar variables de entorno ya tenia echo el codigo de vars.go, asi que solo necesitaba cargar mi .env dependiendo de si era prod o qa. Esto se lo hice en el docker compose.

En resumen arme el docker compse que levante los cuatro servicios necesarios, define los volumenes persistentes y sus puertos. Asi se podria ejecutar en cualquier maquina. 



Para el punto 7 cree una version etiquetada. 