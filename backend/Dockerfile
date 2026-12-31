# Stage 1: build the jar with Maven and a full JDK
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

# Dependencies are a separate layer, downloaded again only when pom.xml changes
COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
# Tests run in the CI pipeline before this image is built
RUN mvn -B package -DskipTests

# Stage 2: run the jar with only a Java runtime
FROM eclipse-temurin:21-jre
WORKDIR /app

RUN useradd --system --no-create-home fluxpay
COPY --from=build /app/target/fluxpay-api.jar app.jar

USER fluxpay
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
