
# Network

- **Es buena práctica separar los contenedores por las tareas que realizan** 

- Lo más común es tener un contenedor con una base de datos, y tener otro contenedor con un código que se conecta con esa base de datos.

- Queremos contenedores que interactúen entre ellos.
- No es correcto tener un contenedor que contenga un Backend y base de datos.

- Lo que vamos a hacer es correr un contenedor con DB y otro con nuestro proyecto.
- **Lo primero es construir una Network de Docker.**

# Network de Docker

- Vamos a hacer una red en la que los dos contenedores puedan comunicarse entre ellos.

**Comando para crear una Network de Docker:**

```
docker network create todo-app
```

# Levantar una imagen de MySQL Dentro de la Red

Correr una imagen dentro de una Network:

```
docker run -d \
> --network todo-app \
> --network-alias mysql \
> -v todo-mysql-data:/var/lib/mysql \
> -e MYSQL_ROOT_PASSWORD=secret \
> -e MYSQL_DATABASE=todos \
> mysql:5.7
```

```
docker run -d --network todo-app --network-alias mysql -v todo-mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=todos mysql:5.7
```

- **--network todo-app** -> Levanta un contenedor dentro de esta red
- **--network-alias mysql** -> Asigna un nombre DNS para acceder a MySQL
- **-v todo-mysql-data:/var/lib/mysql** -> Crea un volumen
- **- e MYSQL_ROOT_PASSWORD=secret** -> Contraseña para el usario
- **- e MYSQL_DATABASE=todos** -> Crea la base de datos
- **mysql:5.7** -> Esta es la imagen que queremos correr.

Con este siguiente comando accedemos dentro de MySQL del contenedor:

```
docker exec -it 689873141a7e mysql -p
```

![[Pasted image 20250904103647.png]]

Comandos usados dentro de MySQL del contenedor:

```
show databases;
create database todos;
```

# ¿Cómo nos conectamos a MySQL dentro de esa red por medio de otro contenedor?


Vamos a correr esta imagen pública dentro de la red donde está MySQL

```
docker run -it --network todo-app nicolaka/netshoot
```

- Habilita una terminal interactiva, porque esta imagen se maneja por medio de terminal

Ver MySQL desde netshoot:

```
dig mysql
```

> [!NOTE] ¿Qué es DIG?
> El comando `dig` (Domain Information Groper) se usa para **consultar información del sistema de nombres de dominio (DNS)**. 🔍

![[Pasted image 20250904104627.png]]

- **Con el comando DIG vimos si existe un DNS con el nombre mysql dentro de la red.**

# Levantar Nuestro Proyecto Dentro de la Network

- Nuestra aplicación todo se conecta a un servicio de SQLite
- Vamos a hacer que ahora se conecte a nuestro servicio de MySQL dentro de la Network.
- **La aplicación permite que le pase variables de entorno para conectarme con MySQL.**

Comando para levantar nuestra aplicación con los parámetros de conexión a MySQL:

```
docker run -d -p 3001:3001 \
> --network todo-app \
> -e MYSQL_HOST=mysql \
> -e MYSQL_USER=root \
> -e MYSQL_PASSWORD=secret \
> -e MYSQL_DB=todos \
> getting-started:v2
```

- Fíjese que no hacemos un volumen para la app, solo para el contenedor de MySQL.

```
docker run -dp 3001:3001 --network todo-app -e MYSQL_HOST=mysql -e MYSQL_USER=root -e MYSQL_PASSWORD=secret  -e MYSQL_DB=todos  getting-started:v2
```

Dos imagenes corriendo

![[Pasted image 20250904110245.png]]

App conectada a MySQL

![[Pasted image 20250904110400.png]]

**Evidencia de inserción de datos en MySQL:**

![[Pasted image 20250904110835.png]]

> [!IMPORTANT]
> - Podemos correr dos contenedores conectados entre sí por medio de una Network de Docker.
> - Podemos hacer volúmenes persistentes para los contenedores.







