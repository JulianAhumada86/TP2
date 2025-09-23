# Decisiones de Diseño – TP2 Introducción a Docker
IMPORTANTE: Todo este documento esta generado con ia, primero yo lo escribo con mis palabras y despues le pido que me lo ponga presentable y lo separe en puntos. 


## 1. Aplicación base
Para este trabajo utilicé como punto de partida el repositorio público:  
👉 [parzibyte/api_rest_go_mysql](https://github.com/parzibyte/api_rest_go_mysql)  

Subí todo el código y configuraciones a mi propio repositorio:  
👉 [JulianAhumada86/TP2](https://github.com/JulianAhumada86/TP2)  

Elegí esta API porque:
- Es **sencilla** y fácil de probar.
- Está escrita en **Go**, un lenguaje moderno que ya había dockerizado anteriormente.
- Al tener experiencia previa con Go, conozco sus desafíos y pude anticiparme a problemas.

---

## 2. Imagen Docker personalizada
- Configuré un **multi-stage build** en el `Dockerfile`:
  - **Stage 1:** compilo la aplicación con la misma versión de Go que se declara en el `go.mod`.
  - **Stage 2:** copio únicamente el binario compilado a una imagen **Alpine Linux** para reducir el peso final.
- Expuse el **puerto 8000**, que es el usado por la API.
- Elegí **Alpine** porque es una distribución mínima y liviana, lo que ayuda a reducir el tamaño de la imagen.

---

## 3. Publicación en Docker Hub
La imagen final la subí a mi cuenta de Docker Hub con la convención:  

```
<usuario_dockerhub>/<nombre_repositorio>:<tag>
```

En mi caso:
```
docker tag videojuegos:v1 julianahuma/videojuegos:v1
docker push julianahuma/videojuegos:v1
```

Repositorio en Docker Hub:  
👉 [julianahuma/videojuegos](https://hub.docker.com/repository/docker/julianahuma/videojuegos)

---

## 4. Base de datos en contenedor
Decidí usar **MySQL**, ya que era la base de datos incluida en la API original.  
Configuré dos servicios distintos: `mysql-qa` y `mysql-prod`.

Cada base:
- Tiene su **propio volumen persistente** (`mysql_qa_data` y `mysql_prod_data`).
- Se inicializa con un script SQL (`scheme.sql`) al momento de levantar el contenedor.
- Usa variables de entorno para definir usuario, contraseña y base inicial.

Esto garantiza que los datos persistan fuera del ciclo de vida del contenedor y que QA y PROD estén totalmente **aislados**.

---

## 5. Variables de entorno y configuración QA/PROD
La aplicación ya contaba con un archivo `vars.go` para leer configuración desde un archivo `.env`.  
Aproveché esto y creé dos archivos separados:

- `.env.qa` → para configuración del entorno QA.  
- `.env.prod` → para configuración del entorno PROD.  

En el `docker-compose.yml` usé la directiva `env_file` para que cada servicio cargue el archivo correspondiente.

De esta forma:
- Ambos entornos usan **la misma imagen** de la aplicación.
- La configuración varía únicamente por las variables de entorno (base de datos, usuario, log level, etc.).

---

## 6. docker-compose.yml
Creé un archivo `docker-compose.yml` que levanta los **cuatro servicios**:

- `mysql-qa`  
- `mysql-prod`  
- `app-qa` (expone puerto `8001`)  
- `app-prod` (expone puerto `8002`)  

Este archivo define:
- Los volúmenes persistentes.  
- Los puertos expuestos.  
- La dependencia de cada app respecto a su base de datos.  

Con esto se puede reproducir el entorno en cualquier máquina con el comando:

```bash
docker-compose up -d
```

---

## 7. Versionado de imágenes
Decidí usar la siguiente estrategia de versionado:
- **`:latest`** o `:dev` → para desarrollo.  
- **`vX.Y`** → para versiones estables.  

Por ejemplo, la primera versión estable de mi aplicación quedó publicada como:

```
julianahuma/videojuegos:v1
```

Esto asegura que se pueda identificar rápidamente qué imagen usar en QA o PROD.

---

## 8. Evidencia de funcionamiento
- **Contenedores corriendo en QA y PROD**:  
  - QA en `localhost:8001`  
  - PROD en `localhost:8002`  
- **Conexión exitosa a MySQL** en ambos entornos.  
- **Datos persistentes** después de reiniciar los contenedores gracias a los volúmenes.  

- Estos son los docker que tengo funcionando
![Imagen de docker con los contenedores](app/fotos/docker.png)
- Aca inserto en QA un juego
![Imagen de docker con los contenedores](app/fotos/post%20juego.png)
Elimino los contenedores
![Imagen de docker con los contenedores](app/fotos/elimino%20QA.png)
- Recreo los contenedores con:
```
PS C:\Users\Julian\Documents\Programacion\IngSoft3\TP2\app> docker-compose up --build
``` 
- Y por ultimo purueba de que sigue estando:
![Imagen de docker con los contenedores](app/fotos/Get%20juegos.png)
- Todas estas acciones fueron realizadas cronologicamente con postman 
---

## 9. Problemas y soluciones
- **Tamaño de la imagen inicial**: resolví esto con el **multi-stage build**.  
- **Aislamiento de entornos**: asegurado mediante volúmenes separados y archivos `.env` distintos.  
- **Inicialización de la base**: resuelto montando `scheme.sql` en `/docker-entrypoint-initdb.d/`.





