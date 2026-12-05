# Build the JAR with Java 17 `mvnw clean verify` before building this image.
FROM eclipse-temurin:17-jre-jammy@sha256:fd8fcfc0a08450cb9989b780d5c2d4e62d10d94bb7a0624e41d5431dc09fbaf9
WORKDIR /opt/shg
RUN mkdir -p /var/lib/shg/evidence && chown 10001:10001 /var/lib/shg/evidence && chmod 0700 /var/lib/shg/evidence
COPY --chown=10001:10001 target/shg-backend-*.jar app.jar
COPY --chown=10001:10001 target/classes/org/shg/bootstrap/ContainerHealthProbe.class probe/org/shg/bootstrap/ContainerHealthProbe.class
USER 10001:10001
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=6s --start-period=60s --retries=4 CMD ["java", "-cp", "/opt/shg/probe", "org.shg.bootstrap.ContainerHealthProbe"]
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=65.0", "-XX:InitialRAMPercentage=15.0", "-Djava.io.tmpdir=/tmp", "-jar", "/opt/shg/app.jar"]
