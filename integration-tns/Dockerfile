# ----- Stage 1: build -----
FROM eclipse-temurin:21-jdk-jammy AS build

WORKDIR /workspace

# Copy Maven wrapper and parent POM first (better layer caching)
COPY pom.xml ./
COPY common-core/pom.xml   common-core/pom.xml
COPY common-database/pom.xml common-database/pom.xml
COPY integration-tns/pom.xml integration-tns/pom.xml

# Download dependencies (cached unless a POM changes)
RUN apt-get update && apt-get install -y maven && rm -rf /var/lib/apt/lists/* \
    && mvn dependency:go-offline -B -q || true

# Copy source code
COPY common-core/src   common-core/src
COPY common-database/src common-database/src
COPY integration-tns/src integration-tns/src

# Build the fat JAR (skip tests — they run in CI, not in the image build)
RUN mvn -pl integration-tns -am clean package -DskipTests -B -q

# ----- Stage 2: runtime -----
FROM eclipse-temurin:21-jre-jammy

# Non-root user for security
RUN groupadd --system appgroup && useradd --system --gid appgroup appuser

WORKDIR /app

COPY --from=build /workspace/integration-tns/target/integration-tns-*.jar app.jar

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "app.jar"]

