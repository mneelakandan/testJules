# Simple Java Project (Works with Heroku)

This is a demo Java web application designed to demonstrate integration with [Buddy CI/CD](https://buddy.works) and deployment to [Heroku](https://www.heroku.com). It uses a simple Java Servlet and is served by Jetty Runner.

## Prerequisites

Before you begin, ensure you have the following installed:
* [Java Development Kit (JDK)](https://www.oracle.com/java/technologies/downloads/) 11 or higher
* [Apache Maven](https://maven.apache.org/download.cgi) 3.x

## Getting Started

### Build the Project

To compile the code and package the application into a WAR file, run:

```bash
mvn clean package
```

This command will also download the `jetty-runner.jar` into the `target/dependency` directory as configured in the `pom.xml`.

### Run Tests

To execute the unit tests, use:

```bash
mvn test
```

### Run Locally

You can run the application locally using the `jetty-runner`:

```bash
java -jar target/dependency/jetty-runner.jar --port 8080 target/*.war
```

Once started, the application will be available at `http://localhost:8080`.

## Deployment

### Heroku

This project is ready for deployment to Heroku. It includes a `Procfile` that tells Heroku how to start the application:

```
web: java $JAVA_OPTS -jar target/dependency/jetty-runner.jar --port $PORT target/*.war
```

### Buddy CI/CD

This project is a perfect starting point for setting up a delivery pipeline in Buddy. You can automate your builds, tests, and deployments with ease.

## Project Structure

* `src/main/java`: Contains the Java source code (Servlets).
* `src/main/webapp`: Contains web resources and `web.xml` configuration.
* `src/test/java`: Contains unit tests.
* `pom.xml`: Maven configuration file.
* `Procfile`: Process file for Heroku deployment.
