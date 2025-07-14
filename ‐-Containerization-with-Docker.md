Doker
``` java script
// Full Microservices Project with Auth, Employee, and Project Services
// Supports NGINX (HTTPS), Docker Compose with Multiple Environment Files

// ----------------------------
// 📁 Folder Structure
// ----------------------------
.
├── docker-compose.yml
├── docker-compose.override.yml
├── nginx
│   ├── nginx.conf
│   ├── Dockerfile
│   └── ssl
│       └── dev
│           ├── server.cert
│           └── server.key
├── auth-service
│   ├── Dockerfile
│   ├── package.json
│   ├── .env.development
│   ├── .env.qa
│   ├── .env.production
│   ├── tsconfig.json
│   └── src/
│       ├── config/db.ts
│       ├── routes/auth.routes.ts
│       ├── controllers/auth.controller.ts
│       ├── middlewares/auth.middleware.ts
│       └── server.ts
├── employee-service
│   ├── Dockerfile
│   ├── package.json
│   ├── .env.development
│   ├── .env.qa
│   ├── .env.production
│   ├── tsconfig.json
│   └── src/
│       ├── config/db.ts
│       ├── routes/employee.routes.ts
│       ├── controllers/employee.controller.ts
│       └── server.ts
├── project-service
│   ├── Dockerfile
│   ├── package.json
│   ├── .env.development
│   ├── .env.qa
│   ├── .env.production
│   ├── tsconfig.json
│   └── src/
│       ├── config/db.ts
│       ├── routes/project.routes.ts
│       ├── controllers/project.controller.ts
│       └── server.ts

// ----------------------------
// 🐳 Dockerfile (Node.js Services)
// ----------------------------
# Use this in auth-service, employee-service, and project-service
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 5000 # Change this to 5001/5002 for other services
CMD ["npm", "run", "start"]

// ----------------------------
// 🐳 nginx/Dockerfile
// ----------------------------
FROM nginx:alpine

ARG ENV_MODE=dev
ENV ENV_MODE=${ENV_MODE}

RUN mkdir -p /etc/nginx/ssl/${ENV_MODE}
COPY ssl/${ENV_MODE}/server.crt /etc/nginx/ssl/${ENV_MODE}/server.crt
COPY ssl/${ENV_MODE}/server.key /etc/nginx/ssl/${ENV_MODE}/server.key
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]

// ----------------------------
// 🐳 docker-compose.yml (ENV aware)
// ----------------------------
version: '3.8'

services:
  nginx:
    build:
      context: ./nginx
      args:
        ENV_MODE: dev
    container_name: nginx_proxy
    ports:
      - "443:443"
      - "80:80"
    depends_on:
      - auth-service
      - employee-service
      - project-service
    networks:
      - backend

  auth-service:
    build:
      context: ./auth-service
    container_name: auth_service
    env_file:
      - ./auth-service/.env.${ENV}
    networks:
      - backend

  employee-service:
    build:
      context: ./employee-service
    container_name: employee_service
    env_file:
      - ./employee-service/.env.${ENV}
    networks:
      - backend

  project-service:
    build:
      context: ./project-service
    container_name: project_service
    env_file:
      - ./project-service/.env.${ENV}
    networks:
      - backend

networks:
  backend:

// ----------------------------
// 🐳 docker-compose.override.yml (for development)
// ----------------------------
version: '3.8'

services:
  auth-service:
    volumes:
      - ./auth-service:/app
    ports:
      - "5000:5000"

  employee-service:
    volumes:
      - ./employee-service:/app
    ports:
      - "5001:5001"

  project-service:
    volumes:
      - ./project-service:/app
    ports:
      - "5002:5002"

// ----------------------------
// 🌐 nginx/nginx.conf (HTTPS enabled)
// ----------------------------
events {}

http {
  upstream employee {
    server employee-service:5001;
  }

  upstream project {
    server project-service:5002;
  }

  upstream auth {
    server auth-service:5000;
  }

  server {
    listen 80;
    return 301 https://$host$request_uri;
  }

  server {
    listen 443 ssl;
    ssl_certificate /etc/nginx/ssl/dev/server.cert;
    ssl_certificate_key /etc/nginx/ssl/dev/server.key;

    location /employee/ {
      proxy_pass http://employee/;
    }

    location /project/ {
      proxy_pass http://project/;
    }

    location /auth/ {
      proxy_pass http://auth/;
    }
  }
}

// ----------------------------
// ▶ Run the Application
// ----------------------------
# Run with specific ENV (dev/qa/production)
# 👇 Use 'ENV' prefix to pass desired environment

ENV=development docker compose -f docker-compose.yml -f docker-compose.override.yml up --build

ENV=qa docker compose -f docker-compose.yml up --build

ENV=production docker compose -f docker-compose.yml up --build
``` 
