FROM node:24.23.0
# WORKDIR create /app and move the inside the /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install 
CMD ["node", "server.js"]