# Wordpress Local

## EN

This repository contains a complete configuration to run WordPress locally using Docker.  
It is optimized to handle heavy plugins such as Divi, WooCommerce, and others, ensuring smooth performance during development.

## ES

Este repositorio contiene una configuración completa para ejecutar WordPress en tu PC de manera local con Docker.  
Está optimizado para soportar plugins pesados como Divi, WooCommerce y otros, garantizando un buen rendimiento durante el desarrollo.

## Services Included:

- **WordPress:** (latest, Apache + PHP)
- **MariaDB:** (v11)
- **phpMyAdmin:** (for database management)

---

---

# GESTION DE CONTENEDORES

### Levantar los contenedores en segundo plano

docker compose up -d

### Ver el estado de los contenedores

docker compose ps

### Ver logs en tiempo real de todos los servicios

docker compose logs -f

### Ver logs de un servicio en particular

docker compose logs -f wordpress
docker compose logs -f db
docker compose logs -f phpmyadmin

### Reiniciar servicios

docker compose restart
docker compose restart wordpress nginx db

### Apagar contenedores (sin borrar volumenes)

docker compose down

### Apagar y borrar también volumenes (datos de WP y DB)

docker compose down -v

---

---

# GESTION DE IMAGENES Y CONTENEDORES

# Listar todos los contenedores en ejecucion

docker ps

# Listar todos los contenedores (incluidos apagados)

docker ps -a

# Detener un contenedor

docker stop NOMBRE_O_ID

# Eliminar un contenedor

docker rm NOMBRE_O_ID

# Listar imagenes descargadas

docker images

# Eliminar una imagen

---

---

### GESTION DE VOLUMENES Y REDES

# Listar volumenes

docker volume ls

# Inspeccionar un volumen

docker volume inspect NOMBRE_VOLUMEN

# Eliminar un volumen

docker volume rm NOMBRE_VOLUMEN

# Listar redes

docker network ls

---

---

### ACCESO DENTRO DE LOS CONTENEDORES

# Abrir una terminal dentro del contenedor de WordPress

docker compose exec wordpress bash

# Abrir dentro de la base de datos (MariaDB)

docker compose exec db mysql -u wpuser -p

# (te pedira la contraseña definida en tu .env)

# Salir de un contenedor

exit

---

---

### ACTUALIZACION Y LIMPIEZA

# Descargar ultimas versiones de las imagenes

docker compose pull

# Reconstruir imagenes hubo cambios en Dockerfile

docker compose build

# Limpiar recursos que no se usan (contenedores, volúmenes, imágenes)

docker system prune -a
