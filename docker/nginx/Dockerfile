FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY app/index.html .

COPY docker/nginx/nginx.conf /etc/nginx/conf.d/nginx.conf

EXPOSE 80