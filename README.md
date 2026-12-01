<img width="921" height="522" alt="image" src="https://github.com/user-attachments/assets/96f7c782-cf89-448b-94a6-f2306b5b88fa" />
<img width="921" height="494" alt="image" src="https://github.com/user-attachments/assets/fecf0d60-8852-42c1-8ce5-07c0f5cf07c5" />

<img width="921" height="491" alt="image" src="https://github.com/user-attachments/assets/aed540e1-f789-41b2-8b1a-c3e4915ef25b" />
<img width="921" height="486" alt="image" src="https://github.com/user-attachments/assets/5343706f-2923-422e-9c58-c9631d6f2ca4" />
<img width="921" height="458" alt="image" src="https://github.com/user-attachments/assets/29192e0a-2266-4af8-bd7f-2f0a200ba789" />
<img width="921" height="483" alt="image" src="https://github.com/user-attachments/assets/de1dca02-ddb0-4436-b583-f27beba74df5" />


# Despliegue de Producción - Mini-Sistema de Videojuegos

Este repositorio contiene la versión de producción de la aplicación web de videojuegos desarrollada con Flask, configurada para ejecutarse bajo Gunicorn y conectarse a una base de datos MySQL 8.0 mediante Docker y Docker Compose.

Una vez dentro de la carpeta del proyecto, se construyen las imágenes y se levantan ambos servicios en segundo plano ejecutando docker compose up --build -d. Docker descargará la base de datos MySQL 8.0, instalará las dependencias de Python definidas en el Dockerfile y arrancará el servidor Gunicorn escuchando en el puerto interno 8000, el cual queda mapeado directamente al puerto 80 de la máquina anfitriona. Después de unos segundos mientras inicializa la base de datos, ya se puede abrir el navegador en http://localhost para registrar un usuario, iniciar sesión y realizar las operaciones de listado, creación y edición de videojuegos.

Variables de entorno
La configuración de conexión y seguridad no está escrita directamente en el código, sino que app.py la lee dinámicamente usando os.environ a partir de lo declarado en el Dockerfile y el archivo docker-compose.yml.

Para el contenedor de la aplicación (web), se utilizan las variables DATABASE_URL con el valor mysql+pymysql://user:pwd@db/videojuegos para enlazar SQLAlchemy con el servicio de base de datos, SECRET_KEY (configurada como cambia_esta_clave) para firmar las cookies de sesión de Flask-Login, y FLASK_ENV establecida en production. Por su parte, el contenedor de la base de datos (db) inicializa su entorno utilizando MYSQL_ROOT_PASSWORD (rootpwd), MYSQL_DATABASE (videojuegos), MYSQL_USER (user) y MYSQL_PASSWORD (pwd), guardando la información de forma persistente en el volumen db_data.

Comandos Docker y Docker Compose utilizados
docker compose up --build -d
docker compose ps
docker compose logs -f web
docker compose down
