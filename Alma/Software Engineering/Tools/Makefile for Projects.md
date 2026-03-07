# Makefile for Projects 🛠️

> Automatización de tareas con Makefile.

---

## Python Project

```makefile
.PHONY: help install test lint format run docker clean

help:  ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-15s\033[0m %s\n", $$1, $$2}'

install:  ## Install dependencies
	pip install -r requirements.txt
	pip install -r requirements-dev.txt

test:  ## Run tests
	pytest tests/ -v --cov=src --cov-report=term-missing

lint:  ## Run linters
	ruff check src/ tests/
	mypy src/

format:  ## Format code
	ruff format src/ tests/

run:  ## Run application
	uvicorn src.main:app --reload --port 8000

docker:  ## Build Docker image
	docker build -t myapp:latest .

clean:  ## Clean artifacts
	find . -type d -name __pycache__ -exec rm -rf {} +
	find . -type f -name "*.pyc" -delete
	rm -rf .pytest_cache .coverage htmlcov
```

---

## Conceptos Relacionados

- [[Linux Essential Commands]] - Linux
- [[Docker Multi-Stage Builds]] - Docker
- [[GitHub Actions]] - CI/CD

---

*"Makefile: one command to rule them all."*
