FROM nexus3.onap.org:10001/eclipse-temurin:17.0.21.1_2-jre-noble

WORKDIR /app
ADD usecase-ui-*-linux64.tar.gz ./
RUN install -m 0644 server.xml web.xml uuiServer.jks tomcat/conf/ \
    && install -d tomcat/conf/Catalina/localhost \
    && install -d -o 65534 -g 65534 tomcat/logs tomcat/temp tomcat/work

USER 65534:65534
EXPOSE 8080 8443
CMD ["/app/tomcat/bin/catalina.sh", "run"]
