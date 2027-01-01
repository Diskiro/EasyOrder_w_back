# Etapa 1: Compilación de producción con Node + Vite
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ARG VITE_API_URL=https://api.useeasyorder.com/api
ENV VITE_API_URL=${VITE_API_URL}

RUN npm run build

# Etapa 2: Servidor estático seguro en Nginx (sin Node.js ni Vite en tiempo de ejecución)
FROM nginx:1.27-alpine

RUN rm -f /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
