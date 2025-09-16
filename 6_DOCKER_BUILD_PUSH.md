
# DOCKER BUILD

- Una vez que ya ha hecho los cambios necesarios a la imagen, puede hace build

```
docker build -t getting-started:v2
```

- Durante el build, las líneas de código que dicen **CACHED**, significan que estos comandos del Dockerfile no ocupan cambios.
- Las líneas que no dicen **CACHED** es donde Docker identifica que si se hicieron cambios en el código de la imagen.

- **Docker identifica donde hay cambios nuevos y donde se requiere cachear información.**

# DOCKER PUSH

¿Qué hago para compartir esta imagen con otra persona?
- Se sube a un registro, usaremos Dockerhub.

Use este comando para hacer Login de Dockerhub:

```
docker login
```

![[Pasted image 20250904093154.png]]

> [!NOTE]
> Antes de publicar la imagen, es importante tagearla correctamente.
> 

## Tagear una imagen

Primero vea el ID de la imagen

```
docker images | head
```

Comando para hacer Tags para la publicación de la imagen:

```
docker tag {ID} estvn/getting-started:v2
```

- **En los Tags pide el nombre del usuario, seguido del nombre de la imagen y el Tag con la versión de la imagen.**

- Cuando use el comando `docker images`, verá dos imágenes con el mismo ID, ambas son la misma imagen, pero con diferentes nombres.

## Hacer Docker Push

- Una vez tageada la imagen ya puede publicarla

Comando para publicar la imagen:

```
docker push estvn/getting-started:v2
```

Haciendo los tags:

![[Pasted image 20250904093922.png]]

Haciendo el push:

![[Pasted image 20250904094037.png]]

Ya está en Dockerhub:

![[Pasted image 20250904094126.png]]
















