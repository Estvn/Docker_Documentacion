
Código del docker-compose.yaml

```
version: "3.9"

services:
  web:
    build: .
    ports:
      - "8000:8000"

  db:
    image: postgres:latest
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "8001:5432"

```

Código del Dockerfile

```
# Usar Alpine Linux como base
FROM alpine:latest

# Instalar Nginx
RUN apk add --no-cache nginx

# Crear carpeta para logs y contenido
RUN mkdir -p /run/nginx

# Copiar una página HTML de ejemplo
RUN echo "<h1>Hola desde Alpine + Nginx 🚀</h1>" > /var/lib/nginx/html/index.html

# Exponer el puerto 8000 dentro del contenedor
EXPOSE 8000

# Ejecutar Nginx en primer plano
CMD ["nginx", "-g", "daemon off;"]

```

Ejecute el docker-compose.yaml:

```
docker compose up -d --build
```

> [!NOTE] Red de Docker-Compose
> docker-compose genera por defecto una red llamada **compose_feault** o **code_default**
> ```
> sudo docker network ls
> ```

![[Pasted image 20250911092441.png]]

















