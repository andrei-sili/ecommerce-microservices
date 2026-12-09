# syntax=docker/dockerfile:1

# --- Build stage ---
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /workspace

# Cache dependencies first (layer reuse when only sources change).
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw -B -q dependency:go-offline

COPY src/ src/
RUN ./mvnw -B -q clean package -DskipTests

# --- Runtime stage ---
FROM eclipse-temurin:21-jre AS runtime
WORKDIR /app

# CVE-2026-136270 (HIGH): glibc does not sanitize the OUTPUT_CHARSET environment variable,
# fixed in 2.43-2ubuntu2.8. Upgraded in place rather than by moving to a newer base tag: as
# of 2026-12-09 eclipse-temurin:21-jre still resolves to a digest carrying 2.43-2ubuntu2.7,
# while the Ubuntu security pocket (already in the base's sources) carries the fix.
# Scoped to the four packages the scan names (all built from the glibc source package)
# instead of a blanket `apt-get upgrade`, to keep the layer small. The version assertion
# turns a silently skipped upgrade into a failed build instead of a red scan later.
# Removal condition: delete this block once the base image ships glibc >= 2.43-2ubuntu2.8.
RUN apt-get update \
    && apt-get install -y --no-install-recommends --only-upgrade \
        libc6 \
        libc-bin \
        locales \
        libc-gconv-modules-extra \
    && rm -rf /var/lib/apt/lists/* \
    && for pkg in libc6 libc-bin locales libc-gconv-modules-extra; do \
           dpkg --compare-versions "$(dpkg-query -W -f='${Version}' "$pkg")" ge 2.43-2ubuntu2.8 \
           || { echo "FATAL: $pkg is older than 2.43-2ubuntu2.8 (CVE-2026-136270)" >&2; exit 1; }; \
       done

# Run as a non-root user.
RUN groupadd --system app && useradd --system --gid app --home /app app

COPY --from=build /workspace/target/user-service-*.jar app.jar
RUN chown -R app:app /app
USER app

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
