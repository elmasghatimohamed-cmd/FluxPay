# Stage 1: build the static files with Node
FROM node:24-alpine AS build
WORKDIR /app

# Dependencies are a separate layer, installed again only when the lock file changes
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
# Tests run in the CI pipeline before this image is built
RUN npm run build

# Stage 2: serve the static files with Nginx, running without root
FROM nginxinc/nginx-unprivileged:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 8080
