FROM nginx:alpine
WORKDIR /usr/share/nginx/html
COPY index.html .
RUN chmod 644 index.html
EXPOSE 80
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]