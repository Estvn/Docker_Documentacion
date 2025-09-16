
- La seguridad es siempre lo primero y lo más importante
- Docker no es la aplicación más segura del mundo
- Todas las imagenes que arrancamos en un mismo servidor tiene el mismo SO

- En todos los SO existen las System Call
- Son las conexiones que hacemos del modo usuario al modo protegido.
- **En los SO de Linux existen alrededor de 330 System Calls diferentes**

- Cada una de ellas puede tener un bug que de capacidad al atacante a realizar que acciones que no queremos que se ejecuten.
- Al atacar un contenedor se pueden atacar todos los contenedores del sevidor.

- La API de Docker apunta a un archivo **docker.sock**
- Este archivo puede ser botado, y tomar control del sistema de forma maliciosa

- **A través de una imagen podemos montar el sistema de archivos raíz de nuestro servidor**

- Otros de los problemas esque nuestras imágenes no están actualizadas.
- Una imagen es estática y nunca se actualiza hasta que lo hagamos nosotros.

# ¿Qué podemos hacer para mejorar la seguridad en Docker?

- Hay que actualizar los contenedores
- Actualizar el demonio de Docker
- Limitar la cantidad de CPU y memoria de los contenedores

- No arrancar imágenes en modo privilegiado (--privileged)
- Usar siempre usuarios no root

- Solo usar imágenes de origen confiable

# Limitar Hardware en Contenedores

Limitar la cantidad de memoria de un contenedor

```
sudo docker run -it --memory="1g" {nombre_imagen}
```

Cantidad de memoria con la que queremos que arranque nuestra imagen

```
sudo docker run -it --memory="1g" --memory-reservation="400m" {nombre_imagen}
```

> [!NOTE]
> En Linux, SWAP (intercambio) ==es un área del disco duro o un archivo utilizado como memoria virtual para extender la memoria física (RAM) del sistema==.

Limitar la swap 

```
sudo docker run -it --swap="1g" imagen
```

Limitar la CPU

```
sudo docker run -it --cpu="1.0" imagen
```

Limitar a menos de una CPU

```
sudo docker run -it --cpu-shares="700" imagen
```


























