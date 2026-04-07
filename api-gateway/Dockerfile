FROM maven:3.9.9-eclipse-temurin-21 AS builder

WORKDIR /app

copy pom.xml .

RUN mvn dependency:go-offline -B

COPY src ./src

RUN mvn clean package

FROM openjdk:21-ea-2-jdk AS runner

WORKDIR /app

COPY --from=builder ./app/target/api-gateway-0.0.1-SNAPSHOT.jar ./app.jar

COPY src/main/resources/application.yml /app/application.yml

EXPOSE 4004

ENTRYPOINT ["java", "-jar", "app.jar"]