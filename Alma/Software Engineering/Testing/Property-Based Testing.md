# Property-Based Testing 🎲

> Generar casos de prueba automáticamente.

---

## Hypothesis

```bash
pip install hypothesis
```

```python
from hypothesis import given, strategies as st
import pytest


@given(st.integers(), st.integers())
def test_addition_commutative(a, b):
    assert a + b == b + a


@given(st.lists(st.integers()))
def test_sort_idempotent(lst):
    assert sorted(sorted(lst)) == sorted(lst)


@given(st.text(min_size=1))
def test_string_reverse(s):
    assert s == s[::-1][::-1]
```

---

## Estrategias Complejas

```python
from hypothesis import given, strategies as st
from dataclasses import dataclass


@dataclass
class User:
    name: str
    age: int
    email: str


user_strategy = st.builds(
    User,
    name=st.text(min_size=1, max_size=50),
    age=st.integers(min_value=0, max_value=150),
    email=st.emails()
)


@given(user_strategy)
def test_user_validation(user: User):
    assert len(user.name) > 0
    assert 0 <= user.age <= 150
    assert "@" in user.email
```

---

## Con Settings

```python
from hypothesis import settings, given, strategies as st


@settings(max_examples=500, deadline=None)
@given(st.lists(st.integers()))
def test_thorough(lst):
    # Más ejemplos para encontrar edge cases
    assert sorted(lst) == sorted(sorted(lst))
```

---

## Conceptos Relacionados

- [[Pytest Advanced]] - Framework
- [[TDD - Test Driven Development]] - TDD
- [[Unit Testing Deep Dive]] - Unit tests
- [[Software Engineering]] - Índice

---

*"Don't write test cases, generate them."*
