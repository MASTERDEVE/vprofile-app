# VProfile Web Application

VProfile is a Java Spring MVC web application packaged as a WAR and served by
Apache Tomcat. It provides account registration and profile management, with
integrations for MySQL, RabbitMQ, Memcached, and Elasticsearch.

## Technology

- Java 21 for the CI and container build/runtime
- Maven, WAR packaging
- Spring MVC, Spring Security, Spring Data JPA, and Hibernate
- Tomcat 10
- MySQL, RabbitMQ, Memcached, and Elasticsearch

The Maven compiler currently targets Java 17 bytecode. The application is built
and run with Java 21 in CI and in the Docker image.

## Prerequisites

For local builds and tests:

- JDK 17 or later
- Maven 3.9 or later

For a running application, provide reachable instances of the external services
configured in `src/main/resources/application.properties`:

- MySQL with the application database and schema
- RabbitMQ
- Memcached
- Elasticsearch

Update the service addresses and credentials in the application configuration
for your environment. Do not use development defaults or commit production
credentials.

## Build and test

From the repository root:

```shell
mvn --batch-mode clean verify
```

The build produces `target/vprofile-v2.war`. To build the Docker image locally:

```shell
docker build \
  --file Docker-files/app/multistage/Dockerfile \
  --tag vprofileapp:local \
  .
```

The image runs the WAR as the Tomcat root application on port 8080. Make sure
the container can resolve and connect to all required external services before
starting it.

## Continuous integration and delivery

The GitHub Actions workflow is `.github/workflows/ci.yml`.

- A push to a feature branch does not start the workflow.
- A pull request targeting `main` runs Maven build/tests, generates a
  Checkstyle report, runs the SonarQube scan using `sonar-project.properties`,
  and checks the SonarQube quality gate.
- A push to `main` builds the Docker image and pushes it to Amazon ECR with
  both the full commit SHA and `latest` tags.
- After the image push succeeds, the workflow updates `app.image` and `app.tag`
  in `helm/vprofile/values.yaml` in the separate Helm repository, then commits
  and pushes the change.

The Checkstyle step generates `target/checkstyle-result.xml`, which is included
in the SonarQube analysis. The quality-gate action fails the PR workflow when
the gate fails. To prevent merging in that case, configure `build-and-sonar`
as a required status check in the `main` branch protection rules.

### GitHub configuration

Configure these repository variables:

| Variable | Purpose |
| --- | --- |
| `AWS_REGION` | AWS region (use `us-east-1` for the configured ECR repository) |
| `ECR_REPOSITORY` | ECR repository name (`vprofileappimg`) |
| `HELM_REPO_NAME` | Separate Helm repository name (`vprofile-helm`) |
| `SONAR_HOST_URL` | URL of the self-hosted SonarQube server |

Configure these repository secrets:

| Secret | Purpose |
| --- | --- |
| `SONAR_TOKEN` | SonarQube analysis and quality-gate access |
| `AWS_ACCESS_KEY_ID` | AWS credentials for ECR |
| `AWS_SECRET_ACCESS_KEY` | AWS credentials for ECR |
| `HELM_REPO_USER` | GitHub owner/user for the Helm repository |
| `GITOPS_PAT` | Personal access token with permission to push to the Helm repository |

Ensure the SonarQube URL is reachable from GitHub-hosted runners and that the
AWS credentials can authenticate and push to the specified ECR repository.

## Repository layout

```text
Docker-files/app/multistage/Dockerfile   Multi-stage Maven/Tomcat image
sonar-project.properties                SonarQube project and report settings
src/main/java/                           Spring MVC application code
src/main/resources/                      Application configuration and resources
src/main/webapp/                         Spring XML configuration, JSPs, and assets
src/test/java/                           Unit and MVC tests
.github/workflows/ci.yml                 GitHub Actions CI/CD workflow
```
