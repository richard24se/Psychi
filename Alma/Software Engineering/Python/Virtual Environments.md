# Virtual Environments 🌍

> Aislar dependencias por proyecto.

---

## venv (Stdlib)

```bash
# Crear
python -m venv .venv

# Activar
# Windows
.venv\Scripts\activate
# Linux/Mac
source .venv/bin/activate

# Desactivar
deactivate

# Instalar dependencias
pip install -r requirements.txt
```

---

## uv (Ultrafast)

```bash
# Instalar
pip install uv

# Crear env y instalar
uv venv
uv pip install fastapi uvicorn

# Sync desde requirements
uv pip sync requirements.txt

# Compile requirements
uv pip compile requirements.in -o requirements.txt
```

---

## Conda

```bash
# Crear environment
conda create -n myproject python=3.11

# Activar
conda activate myproject

# Instalar
conda install numpy pandas

# Exportar
conda env export > environment.yml

# Recrear
conda env create -f environment.yml
```

---

## pyenv

```bash
# Instalar versión Python
pyenv install 3.11.5

# Usar en directorio
pyenv local 3.11.5

# Global
pyenv global 3.11.5
```

---

## requirements.txt

```text
# Pinned
fastapi==0.104.0
pydantic==2.4.2

# Range
uvicorn>=0.23.0,<0.24.0

# Development
pytest>=7.0.0 ; extra == "dev"
```

---

## Conceptos Relacionados

- [[Python Packaging]] - Packaging
- [[Docker Containerization]] - Containers
- [[Poetry]] - Dependency management
- [[Software Engineering]] - Índice

---

*"Isolate, don't pollute."*
