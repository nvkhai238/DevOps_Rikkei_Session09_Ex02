# 1. Base image with a slim Java 17 runtime (JRE only)
FROM eclipse-temurin:17-jre-alpine

# 2. Working directory inside the container
WORKDIR /app

# 3. Copy the jar built by Gradle into the container
COPY build/libs/payment-service-1.0.0.jar app.jar

# 4. Port used by the other microservices to reach this one
EXPOSE 8080

# 5. Start the Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
