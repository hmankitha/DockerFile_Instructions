FROM almalinux:8
RUN yum install nginx -y
RUN rm -rf /usr/share/nginx/html/index.html
EXPOSE 80/tcp
COPY index.html /usr/share/nginx/html/
ADD https://raw.githubusercontent.com/ankitha-username/13_Roboshop_app_tf/main/infra.jpg /tmp/
ADD sample-1.tar /tmp/

# Set environment variables with your name
ENV AUTHOR="Ankitha" \
    INSTRUCTION="Dockerfile Example" \
    OS="Almalinux"

# Run Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]

## Notes:
## - COPY is used to copy local files/directories into the image.
## - ADD can copy local files, download from internet (must be raw URLs), and untar automatically.
## - Local files (index.html, sample-1.tar) must be in the same directory as this Dockerfile.
## - To verify ENV variables, login to container and run: env
