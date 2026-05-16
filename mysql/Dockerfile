FROM mysql:8.0 

 

ENV MYSQL_ROOT_PASSWORD=concesionario1234

ENV MYSQL_DATABASE=concesionario

ENV MYSQL_USER=utilitario 

ENV MYSQL_PASSWORD=utilitario1234 

 

COPY concesionario.sql /docker-entrypoint-initdb.d/ 

 

EXPOSE 3306 