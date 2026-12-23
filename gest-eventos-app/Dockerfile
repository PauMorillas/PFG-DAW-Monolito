FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
COPY gest-eventos-app/ ./gest-eventos-app/

RUN chmod +x ./mvnw
RUN ./mvnw -f gest-eventos-app/pom.xml -DskipTests package

FROM eclipse-temurin:21-jdk-jammy
WORKDIR /app
VOLUME /tmp

COPY --from=builder /workspace/gest-eventos-app/target/*.jar /app/app.jar

EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
