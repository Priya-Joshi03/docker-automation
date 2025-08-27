FROM  registry.access.redhat.com/ubi8/ubi
RUN yum install httpd -y
RUN echo "<h1> hello i am apache</h1>" > /var/www/html/index.html
EXPOSE 80
CMD ["usr/sbin/httpd", "-D" "FOREGROUND"]