# Stage 1: Build
FROM maven:3.9.6-eclipse-temurin-21-alpine AS builder

WORKDIR /app

# Copier pom.xml (fichier de config Maven)
COPY pom.xml .

# Télécharger les dépendances
RUN mvn dependency:resolve

# Copier le code source
COPY . .

# Compile et cree le package
RUN mvn package

# Stage 2: Run
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Copier le .jar depuis le stage builder
COPY --from=builder /app/target/worker-jar-with-dependencies.jar .

# Lancer l'application
CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]