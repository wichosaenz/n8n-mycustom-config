# Usar la imagen oficial de n8n como base
FROM n8nio/n8n:latest

# Cambiar al usuario root para tener permisos de instalación
USER root

# Instalar una suite completa de librerías útiles para n8n
RUN npm install cheerio axios moment-timezone lodash uuid zod xml2js papaparse xlsx crypto-js

# Volver al usuario 'node' (sin privilegios) por seguridad
USER node
