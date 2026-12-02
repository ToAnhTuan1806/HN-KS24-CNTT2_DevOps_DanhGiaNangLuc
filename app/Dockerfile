# Giai đoạn 1: Build ứng dụng với Gradle và JDK 17
FROM gradle:8.10-jdk17-alpine AS build
WORKDIR /src

COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai đoạn 2: Chạy ứng dụng chỉ với JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=build --chown=shop:shop /src/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
