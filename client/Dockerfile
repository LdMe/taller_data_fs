# docker file para la app de React (Vite)

FROM node:22

# set working directory
WORKDIR /app

# copiar package.json (y package-lock.json si existe)
COPY package*.json ./

# instalar dependencias
RUN npm install

# copiar el código de la app
COPY . .

# expose port
EXPOSE 5173

# arrancar el servidor de desarrollo de Vite accesible desde fuera del contenedor
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
