
- [Dockerfile](#Dockerfile)
- [Explicando Build](#DOCKER_BUILD)
- [Explicando Run](#DOCKER_RUN)

# Dockerfile

- El archivo Dockerfile puede tener otro nombre, pero ya tiene un nombre estandarizado.

```
FROM node:12.22.1-alpine3.11

WORKDIR /app
COPY . .
RUN yarn install --production

EXPOSE 3001

CMD ["node", "/app/src/index.js"]
```

- **FROM es el comando inicial en un Dockerfile**

- Cuando creamos una imagen de Docker, tenemos que pasarle una imagen padre
- Esa imagen padre puede ser una imagen que ya creó otra persona o nosotros.

- Tenemos que buscar una imagen con las herramientas que necesitemos, por ejemplo, si nuestro proyecto está funcionando con NODE, necesitamos una imagen de NODEJs.
 
 > [!DANGER] ¿Qué es Alpine Buster, etc.?
 > - Son distribuciones **super livianas,** usadas para la creación de imagenes de Docker, en las que hacen las imagenes de Node Js.
 > -
 > - La distribución de Alpine-Linux apenas pesa 5MB, por eso se usan para crear imágenes de entornos de producción de proyectos.
 > - 
 > - No tiene sentido levantar una imagen con Ubuntu que pesa 300MB, si nuestra imagen solo quiere levantar contenedores con un código.

> [!NOTE] CMD vs ENTRYPOINT
> - Ambos comandos se usan pasa la ejecución de un comando dentro de la imagen.
> - Pero Entrypoint deja abierto un comando para poder pasarle parámetros.

# DOCKER_BUILD

Este comando genera una imagen de nuestro proyecto:

```
docker build .
```

- **Este comando no es tan usado porque general la imagen, pero sin nombre ni etiquetas.**
- La imagen hecha con este comando solo puede ser referenciada por su ID

**Este otro comando añade un nombre a la imagen y la construye:**

```
docker built -t getting-started .
```

- **-t** -> Con este parámetro añade un nombre a la imagen, y el tag por defecto es **latest**.

# DOCKER_RUN

**Comando para correr la imagen creada:**

```
docker run getting-started
```

- En este punto, no podemos acceder al contenido del contenedor, porque está corriendo en un puerto de la red interna del contenedor de Docker.
- **El contenedor corre en una red interna de Docker que no se comparte con nuestro HOST**


**Este siguiente comando conecta el puerto de Docker con un puerto de nuestro host, y levanta un contenedor:**

```
docker run -p 3000:3001 getting-started
```

Este comando levanta un contenedor, asigando la conexión de puertos y que se ejecute como un proceso Background:

```
docker run -dp 3001:3001 getting-started
```

```
docker ps
```

```
docker logs -f {id_container}
```

```
docker stop {id_container}
```










