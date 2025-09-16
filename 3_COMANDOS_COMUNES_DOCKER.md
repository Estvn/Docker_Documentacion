
# DOCKER RUN 

- Nos permite correr una imagen que se convierte en un contenedor 

```
sudo docker run -e POSTGRES_PASSWORD=password postgres:latest
```

# DOCKER PULL

- Descarga una imagen, pero no la va a correr.

```
sudo docker pull ubuntu
```

![[Pasted image 20250903095644.png]]

- Este comando es útil para reescribir la version latest de una imagen, porque quizás usted instaló la version latest de hace 5 meses, su máquina no actualizará esto y seguirá pensando que esa es la versión latest.

- El comando `docker pull` es útil para actualizar las imágenes.

# DOCKER IMAGES

- Es un comando que permite ver las imágenes pulleadas en nuestra máquina

```
docker images | head 
```

- Cada imagen tiene un ID único, y el tag propio de las imágenes.

# DOCKER PS

 - Nos va a mostrar los contenedores que están corriendo

```
sudo docker ps
```

**Este muestra los contenedores que corrieron hace un tiempo:**

```
docker run ps -a
```

> [!NOTE]
> Docker tiene un garbage collector que limpia los contedores que se corriendo hace tiempo.

En este ejemplo bajé un contenedor de Postgres, y con `docker ps -a` veo hace cuando se bajó (14 segundos):

![[Pasted image 20250903101203.png]]

# DOCKER START

- **Este comando revive contenedores que ya habían sido bajados**

- La idea de los contenedores es que sean descartables, es decir, que no guardes datos dentro del contenedor, ya que en cualquier momento puede bajarse.

- Y si vamos a correr un contenedor, va a correr a partir de una imagen, y no será corrido a partir de otro contenedor.

Para revivir un contenedor junto con su información use este comando 

```
sudo docker start {id_contenedor}
```

- Puede obtener el ID del contenedor viendo la lista de contenedores con `docker ps -a`

# DOCKER LOGS

- Si usted revivió un contenedor, verá que no se muestran los Logs, porque se reinicio como un proceso Backgroud.
- Hay un comando para ver los Logs de los contenedores 

Comando para ver Logs de contenedor:

```
sudo docker logs {id | name}
```

- Puede ver los logs de un contenedor indicando su ID o el nombre que le acompaña

**Este comando muestra y da seguimiento a los Logs:**

```
docker logs -f {id | name}
```

- Se queda monitoreando los Logs

# DOCKER EXEC

- Ejecuta un comando dentro de un contenedor que ya está corriendo.

En este ejemplo estamos habilitando una terminal del contenedor en nuestra terminal principal:

```
sudo docker exec -it {ID | name} sh
```

- it -> emula una terminal con sesión interactiva
- sh -> shell

![[Pasted image 20250903105114.png]]

- **Una vez accedidos a la terminal del contenedor, podemos ejecutar cualquier comando de BASH conocido.**

# DOCKER STOP

- Detiene el contenedor.
- Es como ejecuta `ctrl + C` pero en comando de docker para matar el contenedor.

```
sudo docker stop {ID | NAME}
```

> [!NOTE]
> En un mismo comando puede matar varios contenedores usando los IDs

```
docker stop 904f0cd9cd8f 2469f43c8383 
```

# DOCKER RUN -D

- **-d** hace que el contenedor de Docker corra como un proceso Background

```
docker run -d {nombre_imagen}
```

- Normalmente, sin -d muestra los Logs en tiempo real
- Para ver los Logs hace `docker logs {id | name}` ó `docker logs -f {id | name}`
 
**Ejemplo:**

```
docker run -d -e POSTGRES_PASSWORD=password postgres:9.6
```

```
docker ps
```

- O también podemos usar el ID que nos entrega el comando `docker run -d`

```
docker logs -f {id | name}
```









































