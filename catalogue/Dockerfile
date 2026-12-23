FROM node:24.23.0-alpine3.24 AS builder
# WORKDIR create /app and move the inside the /app
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install 

FROM node:24.23.0-alpine3.24
WORKDIR /app
EXPOSE 8080
COPY --from=builder /app /app
CMD ["node", "server.js"]
