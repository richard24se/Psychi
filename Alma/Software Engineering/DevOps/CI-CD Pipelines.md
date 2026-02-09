# CI/CD Pipelines 🔄

> Integración y despliegue continuo automatizado.

---

## Contenido

1. [Conceptos](#conceptos)
2. [GitHub Actions](#github-actions)
3. [GitLab CI](#gitlab-ci)
4. [Best Practices](#best-practices)

---

## Conceptos

```
┌─────────────────────────────────────────────────────────┐
│                   CI/CD Pipeline                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐  │
│  │ Push │ → │ Test │ → │ Lint │ → │Build │ → │Deploy│  │
│  └──────┘   └──────┘   └──────┘   └──────┘   └──────┘  │
│                                                          │
│  Continuous Integration    │    Continuous Delivery     │
│  ─────────────────────────────────────────────────────  │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov
      
      - name: Run tests
        run: pytest --cov=. --cov-report=xml
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost/test
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install ruff mypy
      - run: ruff check .
      - run: mypy .

  build:
    needs: [test, lint]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push myapp:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to production
        run: |
          # Deploy via kubectl, ssh, or cloud CLI
          echo "Deploying version ${{ github.sha }}"
```

---

## GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

variables:
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

test:
  stage: test
  image: python:3.11
  services:
    - postgres:15
  variables:
    DATABASE_URL: postgresql://postgres:postgres@postgres/test
    POSTGRES_PASSWORD: postgres
  script:
    - pip install -r requirements.txt pytest
    - pytest --cov
  coverage: '/TOTAL.*\s+(\d+%)/'

lint:
  stage: test
  image: python:3.11
  script:
    - pip install ruff
    - ruff check .

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $DOCKER_IMAGE .
    - docker push $DOCKER_IMAGE
  only:
    - main

deploy:
  stage: deploy
  script:
    - echo "Deploying $DOCKER_IMAGE"
  environment:
    name: production
  only:
    - main
  when: manual
```

---

## Best Practices

| Practice | Descripción |
|----------|-------------|
| **Fast feedback** | Tests en paralelo |
| **Cache dependencies** | Reducir tiempo de build |
| **Secrets management** | Nunca hardcodear |
| **Branch protection** | Requerir CI verde |
| **Rollback strategy** | Plan para revertir |
| **Staged deploys** | Staging antes de prod |

---

## Conceptos Relacionados

- [[Docker Containerization]] - Build de imágenes
- [[Kubernetes Basics]] - Orquestación
- [[Testing Best Practices]] - Tests automatizados
- [[Software Engineering]] - Índice principal

---

*"Automate everything that can be automated."*
