# simple-java-maven-app

A simple Java Maven application (`com.mycompany.app:my-app`) that prints `"Hello World!"`, includes JUnit unit tests, and provides a Jenkins Declarative Pipeline for building, testing, and delivering an executable JAR.

## Prerequisites

Enforced by `maven-enforcer-plugin` in [`pom.xml`](pom.xml):

- **Java**: 21 or higher
- **Apache Maven**: 3.9.9 or higher

## Project Structure

```text
.
├── .github/
│   └── dependabot.yml                          # Weekly Dependabot checks for Maven dependencies
├── jenkins/
│   ├── Jenkinsfile                             # Declarative pipeline (Build, Test, Deliver)
│   └── scripts/
│       └── deliver.sh                          # Installs JAR to local repo and executes it
├── src/
│   ├── main/java/com/mycompany/app/
│   │   └── App.java                            # Main application class (prints "Hello World!")
│   └── test/java/com/mycompany/app/
│       └── AppTest.java                        # JUnit Jupiter unit tests
├── LICENSE.txt
├── pom.xml                                     # Maven build & executable JAR configuration
└── README.md
```

## Build, Test, and Run

### Build the executable JAR

```bash
mvn -B -DskipTests clean package
```

### Run unit tests

```bash
mvn test
```

The unit tests in [`AppTest.java`](src/test/java/com/mycompany/app/AppTest.java) verify `App` instantiation (`testAppConstructor`) and that `getMessage()` returns `"Hello World!"` (`testAppMessage`).

### Run the application

Using the packaged JAR:

```bash
java -jar target/my-app-1.0-SNAPSHOT.jar
```

Or directly from compiled classes:

```bash
java -cp target/classes com.mycompany.app.App
```

Expected output:

```text
Hello World!
```

## CI/CD (Jenkins Pipeline)

The [`jenkins/Jenkinsfile`](jenkins/Jenkinsfile) defines a three-stage pipeline (running on a `!windows` agent):

1. **Build**: Runs `mvn -B -DskipTests clean package`.
2. **Test**: Runs `mvn test` and archives JUnit test reports from `target/surefire-reports/*.xml`.
3. **Deliver**: Executes [`jenkins/scripts/deliver.sh`](jenkins/scripts/deliver.sh), which installs the artifact into the local Maven repository, extracts the project name and version from `pom.xml`, and runs the generated JAR.

## License

See [`LICENSE.txt`](LICENSE.txt) for license details.
