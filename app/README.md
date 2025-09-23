# TP2 – API REST Go + MySQL con Docker

Este proyecto es una adaptación del repositorio original  
👉 [parzibyte/api_rest_go_mysql](https://github.com/parzibyte/api_rest_go_mysql)  

El objetivo es **dockerizar la aplicación en Go** junto con **bases de datos MySQL** en contenedores separados, simulando entornos de **QA** y **PROD** con volúmenes persistentes y variables de entorno.

---

## 📦 Requisitos
- Docker  
- Docker Compose  

---

## 🚀 Instalación y ejecución

1. Clonar este repositorio:
   ```bash
   git clone https://github.com/JulianAhumada86/TP2.git
   cd TP2
Crear los archivos de entorno:

.env.qa

.env.prod

Basados en .env.example, con las credenciales y configuraciones necesarias.

Levantar todos los servicios (QA, PROD y sus bases de datos):

bash
Copiar código
docker-compose up -d
Verificar que los contenedores estén corriendo:

bash
Copiar código
docker ps
🌐 Acceso a la aplicación
QA → http://localhost:8001

PROD → http://localhost:8002

Ambas aplicaciones usan la misma imagen de Docker, diferenciándose solo por variables de entorno.

🗄️ Base de datos
QA → contenedor mysql-qa

Puerto: 3307

Volumen persistente: mysql_qa_data

Base inicializada con scheme.sql

PROD → contenedor mysql-prod

Puerto: 3308

Volumen persistente: mysql_prod_data

Base inicializada con scheme.sql

Para conectarte desde un cliente MySQL local (ejemplo DBeaver, Workbench, etc.):

bash
Copiar código
host: localhost
user: user
password: user
database: video_games_qa   # o video_games_prod
port: 3307                 # o 3308 para prod
🛠️ Versionado de la imagen
La imagen de la aplicación fue publicada en Docker Hub:
👉 julianahuma/videojuegos

Tags usados:

julianahuma/videojuegos:latest → versión de desarrollo

julianahuma/videojuegos:v1 → primera versión estable

📸 Evidencia de funcionamiento
En el repositorio se incluyen:

Capturas de la aplicación corriendo en QA y PROD.

Logs mostrando conexión exitosa a MySQL.

Ejemplo de persistencia de datos tras reinicio de contenedores.

👨‍💻 Autor original
Creado originalmente por Parzibyte
👉 https://parzibyte.me/blog

Adaptado y dockerizado por Julian Ahumada para el TP2 – Introducción a Docker.

yaml
Copiar código
