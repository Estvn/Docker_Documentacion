# Imagen padre de nuestra imagen
# https://hub.docker.com/_/node
# FROM node:24-alpine3.21
FROM node:lts-alpine3.22 

# Directorio donde estará nuestro proyecto
WORKDIR /app 

# Copiar los archivos de mi proyecto dentro de /app de la imagen
COPY . .

COPY package*.json ./

# Haga las instalaciones que detecte necesarias para mi proyecto
RUN npm install

# El proyecto se mira desde este puerto del contenedor
EXPOSE 3001

# Quiero que se ejecute este comando
CMD ["node", "/app/src/index.js"]
