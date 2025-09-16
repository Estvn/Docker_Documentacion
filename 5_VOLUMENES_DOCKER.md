
# Volúmenes

Comando para crear un volumen para los contenedores.

```
docker run -d -v ./ejemplo-docker/app/etc:/etc/todos -p 3001:3001 getting-started
```

- **La primera ruta se genera en el directorio de mi Host**
- La segunda ruta se genera en el directorio del contenedor

- Estos volúmenes sirven para hacer que la información generada dentro del contenedor se guarde permanente.

- Cuando un contenedor se baja y crea uno nuevo, puede dedicarle el mismo volumen creado anteriormente para que tenga la información del contenedor anterior.

- **Los contenedores son efímeros**

- Los archivos de los volumenes son bidireccionales
- Si modifico el archivo del volúmen en mi máquina local, se modifica en el contenedor, y viceversa.

> [!NOTE] Información persistente con volúmenes
> - Los volumenes permiten crear directorios para guardar informacion de los contenedores de forma permanente.
> - Si bajo un contenedor, y levanto uno nuevo relacionandolo con el volúmen en el host, podrá acceder a información persistente del contenedor anterior.

> [!WARNING] Modificación bidireccional de volúmenes
> - Cuando crea volúmenes, crea un directorio en el host y otro en el contenedor, estos directorios están enlazados bidireccionalmente.
> - La modificación en un directorio se refleja en el otro.

# Programar Dentro de un Contenedor

- Gracias a los volúmenes puede editar el código desde VS code y modificar el proyecto dentro de un contenedor.
- **Esto facilita a no tener que reconstruir la imagen cada vez que tenga que hacer un cambio.**
- Una vez modificado el código del contenedor, tiene que volver a meter los cambios en la imagen

Puede hacer dos volúmenes, uno para guardar datos permanentes, y otro para apuntar al directorio de código del contenedor

```
docker run -d -v ./ejemplo-docker/app/etc:/etc/todos -p 3001:3001 -v ./ejemplo-docker/app/src:/app/src getting-started 
```

- De esta forma puede hacer cambios en el código sin tener que bajar el contenedor siempre.

```
docker run -d -v ./volumes/app/etc:/etc/todos -p 3001:3001 -v ./volumes/app/src:/src  getting-started
```

# Como me funcionó a mi

- En el vídeo me di cuenta que no estaba creando carpetas para volúmenes en el host
- **En el vídeo usaba el código de imagen como volúmenes.**

- Des esta forma, cualquier cambio ya lo estaba haciendo directamente en la imagen por si deseara hacer un build.

Código que usa el directorio de la imagen como volúmenes (usa rutas absolutas):

```
docker run -v $(pwd)/etc:/etc/todos -p 3001:3001 -v $(pwd)/src:/app/src getting-started
```

- En este comando guarda información de DB y cambios en el código 

Comando de vi

```
vi app.js
```

- i -> Habilita editación de código
- Esc -> sale de modo edition
- Shift + ZZ -> guarda y sale










