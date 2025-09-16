
# Docker Compose 

- Es una forma fácil de escribir todos los comandos de Docker en un solo archivo, y que sea más fácil de mirar y administrar.

Comando para ver si está instalado docker compose:

```
docker-compose --version
```

# Crear Docker Compose

Contenido del docker-compose:

```
# version: "3.7" # versión de la sintaxis que escribimos en este código

# Corremos varios contenedores usando un solo archivo
# Automaticamente mete los contenedores en una misma red 
services: 

  # docker run -dp 3001:3001 --network todo-app -e MYSQL_HOST=mysql 
  # -e MYSQL_USER=root -e MYSQL_PASSWORD=secret  -e MYSQL_DB=todos  getting-started:v2
  app: 
    image: estvn/getting-started:v2 
    ports:  
      - 3001:3001 
    environment: 
      MYSQL_HOST: mysql
      MYSQL_USER: root
      MYSQL_PASSWORD: secret
      MYSQL_DB: todos 

  # docker run -d --network todo-app --network-alias mysql 
  # -v todo-mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=secret 
  # -e MYSQL_DATABASE=todos mysql:5.7
  mysql:
    image: mysql:5.7
    volumes:
      - todo-mysql-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todos
      

# Docker compose crea automáticamente una red para conectar los servicios.   
# Docker compose asigna un nombre DNS a cada servicio, con el nombre de servicio que indicamos en la definición de la imagen.
```

- **Docker compose crea una red para la conexión entre los contenedores.**
- Docker compose automáticamente asigna un nombre DNS a cada servicio, por el nombre de servicio que le asignamos a la imagen.

> [!IMPORTANT] Compartir volúmenes
> Puede definir volumentes y compartirlos entre diferentes contenedores.

# Ejecutar Docker Compose

**Comando para ejecutar docker-compose:**

```
docker-compose up -d
```

![[Pasted image 20250904120420.png]]

![[Pasted image 20250904120637.png]]

- Con docker-compose si me crea la base de datos, con docker run no lo había hecho y tuve que entrar al contendor de MySQL para crear la base de datos.

```
docker ps
docker-compose ps
```








