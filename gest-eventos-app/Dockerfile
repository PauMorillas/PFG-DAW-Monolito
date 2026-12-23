# --- Etapa 1: Compilación con Maven ---
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /build

# Copiamos primero wrapper y pom para aprovechar la caché de Docker
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN chmod +x ./mvnw && ./mvnw -B -q dependency:go-offline || true

# Copiamos el código fuente y empaquetamos el JAR
COPY src/ ./src/
RUN ./mvnw -B -DskipTests clean package

# --- Etapa 2: Ejecución ligera ---
FROM eclipse-temurin:21-jdk-jammy
WORKDIR /app
VOLUME /tmp

# Excluimos original-*.jar quedándonos con el JAR ejecutable de Spring Boot
COPY --from=builder /build/target/*.jar /app/app.jar
RUN rm -f /app/original-*.jar 2>/dev/null || true

EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
