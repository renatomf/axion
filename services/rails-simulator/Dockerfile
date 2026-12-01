# syntax=docker/dockerfile:1
# Container image of the rails simulator. Build it from the repository root:
#   just image rails-simulator
#
# The same two stages as the core's image: `build` compiles the service with
# the full JDK; the final stage copies only the packaged application, split
# into layers, onto a minimal runtime image.
#
# Base images are pinned by digest; Dependabot bumps tag and digest together.

FROM eclipse-temurin:25-jdk-noble@sha256:4ddc1a8bdaf283421df5487411aff10b797ccf1e06a339041005114c8f489b5c AS build
WORKDIR /workspace
COPY . .
# Tests run in CI before an image is built, so this stage only packages the
# JAR. The cache mount keeps Gradle's downloads out of every image layer.
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon bootJar
# One directory per layer, ordered by how often it changes, so a change to
# the simulator's code ships only the last, small layer.
RUN java -Djarmode=tools -jar build/libs/axion-rails-simulator.jar \
    extract --layers --destination extracted

# Distroless, `nonroot` variant: the Java runtime only, running as user 65532.
FROM gcr.io/distroless/java25-debian13:nonroot@sha256:4618e7a1a1f5177222985347e1ffd503076f6be5837b89c8fd02800bd8551bde
WORKDIR /app
COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./
USER nonroot
EXPOSE 8090
ENTRYPOINT ["java", "-jar", "axion-rails-simulator.jar"]
