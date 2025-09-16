
# Volúmenes

- Aportan una forma de persistir archivos más allá de lo que es un ciclo de vida de un contenedor de Docker.

- Podemos crear archivos o manipular archivos dentro del contenedor, y hacerlos persistir en el host.

- Podemos eliminar el contenedor y crear uno nuevo con los mismos archivos que tenía el contenedor anterior.

- Podemos compartir archivos entre contenedores con una conexión a un mismo volúmen.

```
-v, --volume

NOMBRE:RUTA:OPCIONES
```

**Comando para listar los volúmenes de Docker**

```
docker volume ls
```

**Comando para crear un volumen:**

```
docker volume create mi-volumen
```

Con este comando podrá ver la metadata del volumen cuando fué creado

```
docker volume inspect {nombre_volumen}
```

Comando para borrar volumen

```
docker volume rm {nombre-volumen}
```

# Redes

- BRIDGE
- HOST
- OVERLAY
- IPVLAN
- MACVLAN
- NONE

- **Estas redes están completamente separadas del HOST**
- Por eso publicamos un puerto del contenedor al mundo exterior.

- Indicamos la forma en que los contenedores se comunican.
- Pueden hacer que un Frontend haga peticiones HTTP a un Backend.

- Es una red que puede ser gestionada por el mismo Docker.
- Para ellos tenemos distintos tipos de Drivers o redes para usar dentro de Docker.

- **El tipo de red que se crea por defecto es BRIDGE**

**BRIDGE**

- Habilita un puente de comunicación entre los distintos contenedores que estemos gestionando.

**HOST**

- Con la administración de una red HOST quitamos el aislamiento de Red
- El contenedor no tiene su propia red, sino que compartirá todo el Namespace de la red con el HOST.

**OVERLAY**

- Es para unir o comunicar distintos demos de Docker 
- Si queremos distintos host con Docker, creamos una red OVERLAY  para poder comunicarnos entre esos Hosts

**IPVLAN y MACVLAN**

- Son para gestionar de la forma que queramos la IP de cada contenedor 
- Si necesitamos que la comunicación o la visualización de estos contenedores vaya por medio de direcciones MAC/Físicas, podemos hacerlo con un MACVLAN

**NONE**

- Inhabilitar el Networking de Docker

```
docker inspect getting-started:latest
```

```
docker network ls
```

```
docker network rm {ID | Nombre}
```

```
docker network create
```

```
docker network connect
```

```
docker network disconnect
```

- Los puertos de los contenedores están expuertos de forma interna si estos se comunican con redes.
- 







































