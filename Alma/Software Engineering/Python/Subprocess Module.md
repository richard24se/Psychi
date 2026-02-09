# Subprocess Module 🖥️

> Ejecutar comandos del sistema.

---

## Básico

```python
import subprocess


# Simple
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
print(result.returncode)


# Con shell (cuidado: security risk)
result = subprocess.run("ls -la | grep .py", shell=True, capture_output=True, text=True)
```

---

## Check Output

```python
# Lanza excepción si falla
try:
    output = subprocess.check_output(["git", "status"], text=True)
except subprocess.CalledProcessError as e:
    print(f"Error: {e.returncode}")
```

---

## Streaming Output

```python
# Leer output en tiempo real
process = subprocess.Popen(
    ["python", "long_script.py"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)

for line in process.stdout:
    print(f"OUT: {line.strip()}")

process.wait()
```

---

## Input/Output

```python
# Pasar input al proceso
result = subprocess.run(
    ["python", "-c", "print(input())"],
    input="Hello",
    capture_output=True,
    text=True
)
print(result.stdout)  # Hello
```

---

## Timeout

```python
try:
    result = subprocess.run(
        ["long_command"],
        timeout=30,
        capture_output=True
    )
except subprocess.TimeoutExpired:
    print("Command timed out")
```

---

## Security

```python
# ❌ VULNERABLE
user_input = "; rm -rf /"
subprocess.run(f"echo {user_input}", shell=True)

# ✅ SEGURO
subprocess.run(["echo", user_input])  # user_input es solo un arg
```

---

## Conceptos Relacionados

- [[File IO]] - Files
- [[Async Patterns]] - Async
- [[Docker Containerization]] - Containers
- [[Software Engineering]] - Índice

---

*"Run external commands safely."*
