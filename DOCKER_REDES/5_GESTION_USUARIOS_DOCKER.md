
Dockerfile con asignación de usuario administrador

```
FROM ubuntu

RUN useradd NombreUser

USER NombreUser
```

Crear usuario en un grupo y quitarle provilegios

```
....

# Crear usuario y grupo no root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Cambiar la propiedad de los archivos de la app
RUN chown -R appuser:appgroup /app

# Cambiar el usuario
USER appuser

EXPOSE 3000
....
```
