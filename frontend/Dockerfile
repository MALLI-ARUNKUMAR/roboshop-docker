FROM nginx:1.24
RUN rm -f /usr/share/nginx/html/* 
RUN rm -f /etc/nginx/nginx.conf
COPY static /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf

