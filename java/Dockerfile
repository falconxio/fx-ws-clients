# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q -DskipTests package assembly:single

FROM eclipse-temurin:17-jre
COPY --from=build /src/target/*-jar-with-dependencies.jar /app/ws-client.jar
USER 10001
# Run FalconxWSClient or FalconxWSOrderClient via: docker run <image> -cp /app/ws-client.jar <MainClass>
ENTRYPOINT ["java"]
CMD ["-cp", "/app/ws-client.jar", "com.falconx.wsclient.FalconxWSClient"]
