FROM php:8.5.1RC2-apache
RUN apt update && apt install -y mariadb-client && docker-php-ext-install mysqli && docker-php-ext-enable mysqli
COPY ./bookmedik /var/www/html
EXPOSE 80
ENV DB_USER bookmedik
ENV DB_PASS BMK_2026
ENV DB_NAME bookmedik
ENV DB_HOST mysqlbmk
COPY script.sh /usr/local/bin/script.sh
COPY ./schema.sql /opt
RUN chmod +x /usr/local/bin/script.sh
CMD /usr/local/bin/script.sh