FROM node:24.23.0
# WORKDIR create /app and move the inside the /app
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install 
ENV MONGO_URL="mongodb://mongodb:27017/users" \
    REDIS_URL="redis://redis:6379"
CMD ["node", "server.js"]
