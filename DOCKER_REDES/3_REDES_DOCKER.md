
- Para poder acceder a la aplicación que tenemos en un contenedor necesitamos acceso por red.

- La directiva EXPOSE vale conectar un puerto abierto en el contenedor con el exterior.
- Para acceder a ese puerto hay que mapearlo con -p  

```
sudo docker run -it -d -p 8000:80 imagen:latest
```

- Vamos a ver como Docker hace redes en otras circunstancias, que no sean las más básicas.

- **Docker nos ofrece drivers para configurar la red.**
- Cada contenedor tiene que estar conectada a un driver 

```
sudo docker network ls
```

![[Pasted image 20250906195658.png]]

- Estos son los Drivers de redes de Docker a los que tenemos acceso.

## Driver Bridge

- Este es el driver por defecto
- Se pueden conectar todos los contenedores que usen el mismo demonio de Docker.

- Si queremos que se comuniquen con el exterior podemos enrutarlo con IPtables o udar el Driver overlay.

## Driver host

- Ese el driver más peligroso e inseguro
- Borra el aislamiento entre el contenedor y la máquina donde corre el contenedor.

- **Usaremos la red del servidor.**
- El contenedor no va a tener IP porque usaremos la IP del servidor

- El mapeo de los puertos con -p no funciona porque usamos la IP del servidor

## Driver overlay 

- Se utiliza con Docker swarm
- **Docker swarm es capaz de unir varios servidores usando Docker**

- Docker swarm tiene similitudes con Kubernetes
- Tiene la capacidad de instalar y gestionar una imagen en varios servidores a la vez.

- Contenedores en diferentes servidores swarm podrán comunicarse entre sí, entre otros contenedores, o que se comunincan con otros contenedores standalone.

## Driver macvlan

- Nos permitirá asociar una dirección MAC a un contenedor haciéndonos creer que tiene una tarjeta física.

## Driver none

- Como se puede entender, dejará al contenedor sin red.


# Ejemplo


Crear una network bridge:

```
sudo docker network create --driver bridge alpine-net
```

Inspeccionar red creada

```
sudo docker network inspect alpine-net
```

- En el ejemplo que haremos vamos a arrancar tres imágenes. Dos estarán en alpine-net y otra estará en la red creada por defecto.

Levantar imagenes y agregarlas en alpine-net

```
docker run -dit --name alpine1 --network alpine-net getting-started ash
docker run -dit --name alpine2 --network alpine-net getting-started ash
```

Levantar una imagen fuera de alpine-net

```
docker run -dit --name alpine3 getting-started ash
```

La imagen sola de mira desde aqui

```
docker inspect bridge
```

# ¿Cómo conectamos un contenedor de otra red a nuestra red?


```
sudo docker network connect alpine-net alpine3
```

Ahora, si inspecccionados alpine-net, el contenedor alpine3 estará ahí, y también en la network bridge
El contenedor estará en dos redes.

```
sudo docker network inspect alpine-net
```

------------------------------------------

> [!NOTE]
> Naide crea un contenedor en docker y lo conecta a internet

- Docker por sí solo es un entorno monolítico.
- Si docker no se comunica con otros contenedores no es nada

- Para solucionarlo están los planificadores y coordinadores de contenedores como Kubernetes, OpenShift, ECS.

- 


















