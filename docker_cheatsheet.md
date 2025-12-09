# Guía Completa de Comandos Docker

Esta guía te ayudará a entender los conceptos de Docker y los comandos más importantes, desde los básicos hasta algunos más avanzados.

## 1. Conceptos Fundamentales: Imagen vs. Contenedor

### Imagen de Docker 🎂 (La Receta)
Una **plantilla inmutable** que contiene todo lo necesario para ejecutar una aplicación (código, librerías, etc.). Las imágenes se usan para crear contenedores.

### Contenedor de Docker 🍰 (El Pastel)
Una **instancia en ejecución** de una imagen. Es el entorno vivo y aislado donde tu aplicación corre.

---

## 2. Gestión de Imágenes

*   `docker images`: Lista todas las imágenes locales.
*   `docker pull <nombre>:<tag>`: Descarga una imagen de un registro (ej. Docker Hub).
    *   *Ejemplo:* `docker pull python:3.9-slim`
*   `docker rmi <id_o_nombre>`: Elimina una o más imágenes locales.
    *   `-f`: Fuerza la eliminación.
*   `docker build -t <nombre>:<tag> .`: Construye una imagen a partir de un `Dockerfile` en el directorio actual.
*   `docker tag <id_imagen> <nuevo_nombre>:<tag>`: Crea un alias (una etiqueta) para una imagen.
*   `docker history <id_o_nombre>`: Muestra las capas que componen una imagen.
*   `docker inspect <id_o_nombre>`: Muestra información detallada de bajo nivel sobre una imagen.

---

## 3. Gestión de Contenedores

### Ciclo de Vida
*   `docker run <imagen>`: Crea y arranca un nuevo contenedor a partir de una imagen.
    *   `--name <nombre>`: Asigna un nombre al contenedor.
    *   `-d`: Corre en segundo plano (modo "detached").
    *   `-p <puerto_host>:<puerto_contenedor>`: Mapea puertos (ej. `-p 8080:80`).
    *   `-e <variable>=<valor>`: Establece variables de entorno.
    *   `-v <volumen_o_ruta_host>:<ruta_contenedor>`: Monta un volumen o un directorio.
    *   `--net <red>`: Conecta el contenedor a una red específica.
    *   `--rm`: Elimina el contenedor automáticamente cuando se detiene.
*   `docker ps`: Lista los contenedores en ejecución.
    *   `-a`: Lista todos los contenedores (corriendo y detenidos).
*   `docker stop <id_o_nombre>`: Detiene un contenedor en ejecución.
*   `docker start <id_o_nombre>`: Inicia un contenedor detenido.
*   `docker restart <id_o_nombre>`: Reinicia un contenedor.
*   `docker rm <id_o_nombre>`: Elimina uno o más contenedores detenidos.
    *   `-f`: Fuerza la eliminación de un contenedor en ejecución.

### Interacción y Depuración
*   `docker logs <id_o_nombre>`: Muestra los logs de un contenedor.
    *   `-f`: Sigue los logs en tiempo real.
*   `docker exec -it <id_o_nombre> <comando>`: Ejecuta un comando en un contenedor en marcha. Ideal para "entrar" a un contenedor.
    *   *Ejemplo:* `docker exec -it mi_contenedor bash`
*   `docker inspect <id_o_nombre>`: Muestra información detallada de bajo nivel sobre un contenedor.
*   `docker cp <ruta_origen> <contenedor>:<ruta_destino>`: Copia archivos/carpetas entre el host y un contenedor.
    *   *Ejemplo:* `docker cp ./mi_archivo.txt mi_contenedor:/app/`

---

## 4. Gestión de Datos (Volúmenes)

Los volúmenes son la forma preferida de dar persistencia a los datos generados por los contenedores.

*   `docker volume create <nombre_volumen>`: Crea un volumen.
*   `docker volume ls`: Lista los volúmenes.
*   `docker volume inspect <nombre_volumen>`: Muestra información detallada de un volumen.
*   `docker volume rm <nombre_volumen>`: Elimina uno o más volúmenes.
*   `docker volume prune`: Elimina todos los volúmenes locales no utilizados.

---

## 5. Gestión de Redes

Permite que los contenedores se comuniquen entre sí de forma aislada.

*   `docker network create <nombre_red>`: Crea una nueva red.
*   `docker network ls`: Lista las redes.
*   `docker network inspect <nombre_red>`: Muestra información detallada de una red.
*   `docker network rm <nombre_red>`: Elimina una o más redes.
*   `docker network connect <red> <contenedor>`: Conecta un contenedor a una red.
*   `docker network disconnect <red> <contenedor>`: Desconecta un contenedor de una red.

---

## 6. Docker Compose (Orquestación de Múltiples Contenedores)

`Docker Compose` es una herramienta para definir y ejecutar aplicaciones Docker de múltiples contenedores. Usa un archivo `docker-compose.yml` para configurar los servicios de la aplicación.

*   `docker-compose up`: Crea y arranca todos los servicios definidos en `docker-compose.yml`.
    *   `-d`: Corre en segundo plano.
    *   `--build`: Construye las imágenes antes de arrancar los servicios.
*   `docker-compose down`: Detiene y elimina los contenedores, redes y (opcionalmente) volúmenes.
    *   `-v`: Elimina los volúmenes declarados en el archivo `yml`.
*   `docker-compose ps`: Lista los contenedores de la aplicación.
*   `docker-compose logs`: Muestra los logs de los servicios.
*   `docker-compose exec <servicio> <comando>`: Ejecuta un comando en un servicio específico.

---

## 7. Limpieza del Sistema

Estos comandos ayudan a liberar espacio en disco. ¡Úsalos con cuidado!

*   `docker system prune`: Elimina todos los contenedores detenidos, redes no utilizadas, imágenes "colgantes" (dangling) y cachés de construcción.
    *   `-a`: Elimina todas las imágenes no utilizadas (no solo las colgantes).
    *   `--volumes`: Elimina también los volúmenes no utilizados.
*   `docker container prune`: Elimina todos los contenedores detenidos.
*   `docker image prune`: Elimina las imágenes no utilizadas.
*   `docker volume prune`: Elimina los volúmenes no utilizados.
*   `docker network prune`: Elimina las redes no utilizadas.
