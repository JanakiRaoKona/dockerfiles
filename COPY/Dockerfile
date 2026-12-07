FROM almalinux 
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
COPY qi/ /usr/share/nginx/html/
CMD ["nginx", "-g", "daemon off;"]