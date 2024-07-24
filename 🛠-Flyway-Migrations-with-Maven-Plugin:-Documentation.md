Welcome to the documentation for handling Flyway migrations in our project. This guide covers setting up Flyway with the Maven plugin, running migrations locally, using Docker for integration tests, and integrating with CI/CD pipelines. 

## 📚 Table of Contents

1. [Overview](#overview)
2. [Project Structure for Migrations](#project-structure-for-migrations)
3. [Style Guide](#style-guide)
4. [Troubleshooting](#troubleshooting)
5. [Setting Up Flyway with Maven](#setting-up-flyway-with-maven)
6. [Running Migrations Locally](#running-migrations-locally)
7. [Docker Integration for Integration Tests](#docker-integration-for-integration-tests)
8. [CI/CD Integration](#cicd-integration)

## 📝 Overview

Flyway is a database migration tool that allows you to version control your database schema changes. Using Flyway with Maven simplifies the migration process by integrating it directly into your build lifecycle.

## 📁 Project Structure for Migrations

The migration scripts are organized within a dedicated Maven project with the following configuration:

```xml
<modelVersion>4.0.0</modelVersion>
<artifactId>dal.migrations</artifactId>
<version>1.0-SNAPSHOT</version>
<name>dal.migrations</name>
```

### Directory Layout

In the project folder structure, you will find the migration scripts located at:

- **`twinkle/twinkle-app/twinkle.dal.migrations/`**: Contains the Maven project for migrations.

The scripts are organized into the following directories:

- **`src/main/resources/db/migrations/common/`**: Initial schema migration scripts.
- **`src/main/resources/db/migrations/main/`**: Scripts for changes to the initial schema.
- **`src/main/resources/db/migrations/tests/`**: Scripts for inserting predefined data for integration tests.

Future additions might include separate folders for:

- **Views**: `src/main/resources/db/migrations/views/`
- **Triggers**: `src/main/resources/db/migrations/triggers/`
- **Stored Procedures**: `src/main/resources/db/migrations/procedures/`
- **Indexes**: `src/main/resources/db/migrations/indexes/`

## 🖋️ Style Guide

1. **Migration Script Naming**

   - Use the format `V<version>__<description>.sql`, e.g., `V1__Initial_setup.sql`.
   - Descriptions should be concise and indicative of the change.

2. **SQL Best Practices**

   - Write clear, well-commented SQL statements.
   - Use transactions where appropriate to ensure atomicity.

3. **Documentation**

   - Keep migration documentation up to date.
   - Provide context and explanations for significant changes.

## 🛠️ Troubleshooting

- **Migration Errors:** Check Flyway logs for detailed error messages. Ensure database credentials and URLs are correct.
- **Docker Issues:** Verify Docker configurations and logs for any issues related to container startup and database connections.
- **CI/CD Failures:** Review CI/CD logs to identify problems related to build steps or database access.

For additional help, please consult the [Flyway Documentation](https://flywaydb.org/documentation/) or reach out to the project maintainers.

## ⚙️ Setting Up Flyway with Maven

1. **Add Flyway Maven Plugin Dependency**

   Add the Flyway Maven plugin to your `pom.xml`:

   ```xml
   <build>
       <plugins>
           <plugin>
               <groupId>org.flywaydb</groupId>
               <artifactId>flyway-maven-plugin</artifactId>
               <version>9.16.0</version> <!-- Use the latest stable version -->
               <configuration>
                   <url>${database.url}</url>
                   <user>${database.user}</user>
                   <password>${database.password}</password>
                   <schemas>
                       <schema>public</schema>
                   </schemas>
                   <cleanDisabled>false</cleanDisabled>
                   <locations>
                       <location>filesystem:src/main/resources/db/migrations/common</location>
                       <location>filesystem:src/main/resources/db/migrations/main</location>
                   </locations>
               </configuration>
           </plugin>
       </plugins>
   </build>
   ```

2. **Configure Flyway Properties**

   Configure Flyway properties such as `url`, `user`, and `password` in your `pom.xml` or `application.properties`:

   ```properties
   database.url=jdbc:mysql://localhost:3306/yourdb
   database.user=youruser
   database.password=yourpassword

   database.tests.url=jdbc:postgresql://127.0.0.1:5433/carrenttests
   database.tests.user=localtestuser
   database.tests.password=localtestpassword
   ```

3. **Create Migration Scripts**

   Place your migration scripts in the following directory structure:

   - `src/main/resources/db/migrations/common`: Initial migration scripts.
   - `src/main/resources/db/migrations/main`: Scripts for changes to the initial state.
   - `src/main/resources/db/migrations/tests`: Scripts for inserting predefined data for integration tests.

4. **Run Flyway Migrations**

   Execute Flyway migrations using the Maven command:

   ```bash
   mvn flyway:migrate
   ```

## 🖥️ Running Migrations Locally

1. **Database Setup**

   Ensure you have a local database instance running. Configure Flyway with your local database credentials in `pom.xml` or `application.properties`.

2. **Apply Migrations**

   Run the following Maven command to apply migrations locally:

   ```bash
   mvn flyway:migrate
   ```

3. **Verify Migration**

   Check the database schema to ensure the migrations have been applied correctly.

## 🐳 Docker Integration for Integration Tests

1. **Create Dockerfile**

   Define a `Dockerfile` to build your application and include Flyway migrations:

   ```dockerfile
   FROM openjdk:17-jdk-slim
   COPY target/your-app.jar /app.jar
   ENTRYPOINT ["java", "-jar", "/app.jar"]
   ```

2. **Set Up Docker Compose**

   Create a `docker-compose.yml` file to spin up your application and database:

   ```yaml
   version: '3.8'
   services:
     db:
       image: postgres:15
       environment:
         POSTGRES_USER: user
         POSTGRES_PASSWORD: password
         POSTGRES_DB: yourdb
       ports:
         - "5432:5432"
     app:
       build: .
       depends_on:
         - db
       environment:
         SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/yourdb
         SPRING_DATASOURCE_USERNAME: user
         SPRING_DATASOURCE_PASSWORD: password
   ```

3. **Run Integration Tests**

   Use the following command to start your Docker containers and run tests:

   ```bash
   docker-compose up --build
   ```

4. **Include Flyway Migration in Docker Entry**

   Ensure Flyway migrations are applied when your application starts by adding the `flyway:migrate` command to your Docker entrypoint or initialization scripts.

## 🚀 CI/CD Integration

1. **CI/CD Configuration**

   Update your CI/CD configuration (e.g., GitHub Actions, GitLab CI) to include Flyway migration steps. Here is an example for GitHub Actions:

   ```yaml
   name: CI

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest

       steps:
       - uses: actions/checkout@v3

       - name: Set up JDK 17
         uses: actions/setup-java@v3
         with:
           java-version: '17'

       - name: Build with Maven
         run: mvn clean install

       - name: Run Flyway Migrations
         run: mvn flyway:migrate

       - name: Run Tests
         run: mvn test
   ```

2. **Database Configuration**

   Ensure your CI environment has access to the database and that Flyway configurations are set correctly.