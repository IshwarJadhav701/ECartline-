# Stage 1: Build executable JAR with Maven & JDK 17
FROM maven:3.9.6-eclipse-temurin-17 AS build

WORKDIR /app

# Cache Maven dependencies before copying source code
COPY pom.xml .
RUN mvn -B -ntp dependency:go-offline || true

# Copy source and build production JAR
COPY src ./src
RUN mvn -B -ntp clean package -DskipTests

# Stage 2: Minimal Java 17 JRE runtime
FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

# Run as non-root user for container security
RUN groupadd --system appgroup && useradd --system --gid appgroup appuser

COPY --from=build /app/target/ecartline-backend-*.jar /app/app.jar
RUN chown appuser:appgroup /app/app.jar

USER appuser

EXPOSE 3000

ENTRYPOINT ["sh", "-c", "exec java ${JAVA_OPTS:--XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError} -Djava.security.egd=file:/dev/./urandom -Dserver.port=${PORT:-3000} -jar /app/app.jar"]
