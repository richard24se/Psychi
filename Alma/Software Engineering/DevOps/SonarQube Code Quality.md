# SonarQube Code Quality 🔍

> Análisis estático de código con SonarQube.

---

## Setup con Docker

```yaml
services:
  sonarqube:
    image: sonarqube:community
    ports:
      - "9000:9000"
    environment:
      - SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
    volumes:
      - sonar_data:/opt/sonarqube/data
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: sonar
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
```

---

## sonar-project.properties

```properties
sonar.projectKey=myapp
sonar.projectName=My Application
sonar.sources=src
sonar.tests=tests
sonar.python.coverage.reportPaths=coverage.xml
sonar.python.xunit.reportPath=test-results.xml
sonar.exclusions=**/migrations/**,**/static/**
```

---

## CI Integration

```bash
# Scanner CLI
sonar-scanner \
  -Dsonar.host.url=http://sonar.example.com \
  -Dsonar.login=$SONAR_TOKEN

# Python con pytest
pytest --cov=src --cov-report=xml:coverage.xml --junitxml=test-results.xml
sonar-scanner
```

---

## Quality Gates

| Métrica | Threshold |
|---------|-----------|
| Coverage | ≥ 80% |
| Duplications | ≤ 3% |
| Bugs | 0 nuevos |
| Vulnerabilities | 0 nuevas |
| Code Smells | ≤ 10 nuevos |
| Technical Debt | ≤ 30 min |

---

## Conceptos Relacionados

- [[Jenkins Pipelines]] - CI
- [[Django Testing]] - Tests
- [[Flask Testing]] - Tests
- [[Go Testing]] - Testing Go

---

*"Quality is not an act, it is a habit."*
