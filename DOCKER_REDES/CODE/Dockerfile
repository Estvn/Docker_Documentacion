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

