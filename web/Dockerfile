FROM node:22-alpine AS build
WORKDIR /build
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY . .
RUN npx ng build

# The unprivileged image runs nginx as a non-root user and listens on 8080.
FROM nginxinc/nginx-unprivileged:stable-alpine
# The image fills in TRUSTED_PROXY in templates when it starts, and by default trusts no proxy
# outside the container. The filter keeps nginx's own $variables as they are.
ENV TRUSTED_PROXY=127.0.0.1 NGINX_ENVSUBST_FILTER=^TRUSTED_PROXY$
COPY nginx.conf /etc/nginx/templates/default.conf.template
COPY --from=build /build/dist/web/browser /usr/share/nginx/html
EXPOSE 8080
