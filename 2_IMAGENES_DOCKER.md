
# Docker

- **Docker va a correr un contenedor a partir de una imagen.**

La imagen tiene:

- SO -> Distribución de Linux 
- Software -> Web server, librerías, dependencias, Framweworks, etc.
- App -> Nuestro código.

# ¿Cómo generamos una imagen?

- **Las imágenes se generan usando un Dockerfile.**
- El Dockerfile es un archivo que tiene una serie de instrucciones que indican como crear una imagen.

- Luego corremos el comando **build**, y esto genera una imagen.
- Si queremos correr un contenedor basado en esa imagen ejecutamos el comando **run**



![[Pasted image 20250903085924.png]]

- Lo bueno que tiene Docker, esque la imagen que utilizamos puede ser creada por nosotros o creada por otras persona.
- Hay miles de imágenes públicas en Dockerhub, libres de uso para lo que quiera.
- Esa imagenes pueden ser descargables y pueden tener una aplicación incluída en ellas.

> [!NOTE] Imágenes públicas
> Podemos usar imágenes públicas de Docker, y podemos agregarle lo que le hace falta .

<p style='background-color:yellow'>
Si queremos hacer una imagenes e Wordpress para agregar nuestro proyecto, en lugar de bajar una imagen de Ubuntu, e instalarle el server Apache, dependencias, etc., lo que podemos hacer es bajar una imagen de Wordpress con todas las dependencias ya listas solo para agregar el código.
</p>

-----------------------------------------

# Ejemplo Corriendo una Imagen

Este comando descarga una imagen si no la encuentra en el directorio y la corre:

```
sudo docker run -e POSTGRES_PASSWORD=password postgres:latest
```

- Podemos tener un servicio de Postgres corriendo en nuestra máquina sin necesidad de tener el servicio de Postgres instalado en Local.
- Podemos usar una imagen de Docker para tener el servicio en nuestra máquina.

# Capas de Imágenes

> [!IMPORTANT] ¿Qué son las capas?
> Cada capa es un comando del Dockerfile, y cada capa termina conformando lo que se conoce como la imagen Docker.
> Esta es la razón por la que se pueden compartir capaz entre imágenes, quizás muchas imágenes tienen una imagen construída con exactamente el mismo comando del Dockerfile.

- **Las imágenes son un set de capas**
- Si descargamos dos imágenes de Postgres, la segunda imagen va a utilizar las capas ya descargadas por la primera imagen.

- **Las capas ya descargadas no las vuelve a descargar, solo las reutiliza de otra imagen instalada anteriormente que tiene las capas que necesita la nueva imagen.**

- La nueva imagen solo descarga las capas que no detecta descargadas en nuestra máquina.
- **Esto eficienta el tema del espacio.**

-----------------------

- Puede correr n imágenes de Postgres en su máquina, porque son 100% independientes uno del otro, y los archivos de un contenedor no se miran en otro contenedor.

- Ya no tenemos el problema de correr una versión de PHP que puede entrar en conflicto con otra versión de PHP.
- Podemos correr n versiones de PHP en un mismo entorno sin problemas gracias a los contenedores de Docker.












