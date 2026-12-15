FROM node:24-alpine AS build-stage

WORKDIR /app
COPY package*.json ./
COPY . .
RUN npm ci
RUN npm run build

# nginx as uid 101 on port 8080. The digest pins the content of the tag.
FROM nginx/nginx-unprivileged:stable-alpine-slim@sha256:2f4941bde3c236817a85477f838e0a327cca4f221a20d01bcd49d5b34153636f AS production-stage

# The alpine base lags the package repository of Alpine: take every fixed package.
# entrypoint.sh needs bash and writes /app/env.js at start: uid 101 owns /app.
USER root
RUN apk upgrade --no-cache \
    && apk add --no-cache bash \
    && mkdir /app \
    && chown 101:101 /app
USER 101

COPY nginx.conf /etc/nginx/nginx.conf
COPY --chown=101:101 --from=build-stage /app/dist/spa /app
COPY entrypoint.sh /app/entrypoint.sh
EXPOSE 8080
ENTRYPOINT ["/app/entrypoint.sh"]
