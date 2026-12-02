FROM eclipse-temurin:27-jdk AS builder

WORKDIR /SHIPCONS
COPY build.gradle .
COPY settings.gradle .
COPY gradle/wrapper/* gradle/wrapper
COPY gradlew .
COPY api-gateway/ api-gateway/

RUN chmod +x gradlew
RUN ./gradlew :api-gateway:clean :api-gateway:bootJar -x test --no-deamon --stacktrace

FROM eclipse-temurin:27-jdk-alpine
WORKDIR /SHIPCONS
COPY --from=builder /SHIPCONS/api-gateway/build/libs/*.jar api-gateway.jar
EXPOSE 8080