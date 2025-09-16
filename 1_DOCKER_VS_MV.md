
# ¿Qué es Docker?

- Siempre el mismo entorno
- Sandbox
- Fácil de mover: siempre funciona

- https://www.docker.com/
- https://docs.docker.com/engine/install/ubuntu/
- https://docs.docker.com/desktop/setup/install/linux/ubuntu/

- La idea de Docker es que te permite correr la aplicación, siempre en un mismo entorno.
- Todas las dependencias de la aplicación estarán dentro de un contenedor.
- Vamos a poder mover ese contenedor entre una máquina y otra, y esas dependencias siempre estarán dentro.

- **Nos aseguramos que todo sea una especie de Sandbox.**
- Vamos a poder mover la aplicación a cualquier otro servidor.

## Diferencia entre Docker y una VM

### VM

- La VM corre la aplicación junto con su sistema operativo y su propio kernel.
- Para correr otra aplicación, se levanta otra máquina virtual junto con su sistema operativo y su propio kernel.

- Todo esto corre sobre un hipervisor y una infraestructura que puede ser un servidor físico.

![[Pasted image 20250903083829.png]]

### Docker

- La idea de Docker esque sacar una de esas capas de la ecuación, y vamos simplemente a correr nuestra aplicación, junto con los archivos que necesita esa aplicación para correr, incluída la distribución de Linux.

- El kernel sobre el que corre cada uno de los contenedores está compartido por el Host.
- El host me da el Kernel para poder correr mis aplicaciones.

- **Un contenedor de Linux solo puede correr en un servidor que tenga el Kernel de Linux.**

![[Pasted image 20250903083846.png]]

**¿Cómo corremos contenedores Linux en una máquina con Windows o con MAC?**

- Docker Desktop crea una pequeña VM con el kernel de Linux que nos permite correr los contenedores con distribuciones de Linux.

- Correr un contenedor de Linux en una Windows o MAC no es 100% lo mismo que correrlo en un servidor solo con Linux.

> [!WARNING]
> Existe la posibilidad que el contenedor tenga una dependencia con la versión del Kernel.





















































