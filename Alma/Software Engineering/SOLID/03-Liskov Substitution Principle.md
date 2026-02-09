# Liskov Substitution Principle (LSP) 🔄

> "Los objetos de una superclase deben poder ser reemplazados por objetos de sus subclases sin alterar el programa." - Barbara Liskov

---

## Contenido

1. [El Principio](#el-principio)
2. [Reglas de LSP](#reglas-de-lsp)
3. [Violaciones Comunes](#violaciones-comunes)
4. [Soluciones](#soluciones)

---

## El Principio

Si `S` es subtipo de `T`, entonces objetos de tipo `T` pueden ser reemplazados por objetos de tipo `S` sin romper el programa.

```
┌─────────────────────────────────────────────────────────────┐
│                        LSP                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   class Ave:                                                │
│       def volar(self): ...                                  │
│                                                             │
│   class Aguila(Ave):    ✅ Puede volar                      │
│   class Paloma(Ave):    ✅ Puede volar                      │
│   class Pinguino(Ave):  ❌ NO puede volar - viola LSP       │
│                                                             │
│   Si usamos Ave.volar() en nuestro código,                  │
│   Pinguino romperá el programa!                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Reglas de LSP

| Regla | Descripción |
|-------|-------------|
| **Precondiciones** | Subtipo no puede exigir MÁS que el padre |
| **Postcondiciones** | Subtipo no puede garantizar MENOS que el padre |
| **Invariantes** | Subtipo debe mantener invariantes del padre |
| **Historial** | Subtipo no puede modificar estado de formas inesperadas |

---

## Violaciones Comunes

### ❌ El Clásico: Rectángulo y Cuadrado

```python
# shapes.py
"""Ejemplo clásico de violación de LSP."""
import logging

logger = logging.getLogger(__name__)


class Rectangle:
    """Rectángulo con ancho y alto independientes."""
    
    def __init__(self, width: float, height: float):
        self._width = width
        self._height = height
    
    @property
    def width(self) -> float:
        return self._width
    
    @width.setter
    def width(self, value: float) -> None:
        self._width = value
    
    @property
    def height(self) -> float:
        return self._height
    
    @height.setter
    def height(self, value: float) -> None:
        self._height = value
    
    def area(self) -> float:
        """Calcula área del rectángulo."""
        return self._width * self._height


class Square(Rectangle):
    """
    Cuadrado - VIOLA LSP!
    
    Un cuadrado ES-UN rectángulo matemáticamente,
    pero NO en términos de comportamiento.
    """
    
    def __init__(self, side: float):
        super().__init__(side, side)
    
    @Rectangle.width.setter
    def width(self, value: float) -> None:
        # ❌ Cambia AMBOS - comportamiento inesperado!
        self._width = value
        self._height = value
    
    @Rectangle.height.setter
    def height(self, value: float) -> None:
        # ❌ Cambia AMBOS - comportamiento inesperado!
        self._width = value
        self._height = value


def resize_rectangle(rect: Rectangle) -> float:
    """
    Función que espera comportamiento de Rectangle.
    
    Args:
        rect: Un rectángulo.
    
    Returns:
        float: Área después de modificar.
    """
    rect.width = 5
    rect.height = 10
    # Esperamos: 5 * 10 = 50
    return rect.area()


# Test
rect = Rectangle(2, 3)
print(resize_rectangle(rect))  # 50 ✅

square = Square(4)
print(resize_rectangle(square))  # 100 ❌ (esperábamos 50!)
# height=10 sobrescribió width también!
```

---

## Soluciones

### ✅ Solución 1: Composición sobre Herencia

```python
# shapes_fixed.py
"""Shapes sin violación de LSP usando composición."""
from dataclasses import dataclass
from typing import Protocol
import logging

logger = logging.getLogger(__name__)


class Shape(Protocol):
    """Protocolo para formas geométricas."""
    
    def area(self) -> float:
        """Calcula el área."""
        ...


@dataclass(frozen=True)  # Inmutable
class Rectangle:
    """
    Rectángulo inmutable.
    
    Sin setters = sin comportamiento inesperado.
    """
    width: float
    height: float
    
    def area(self) -> float:
        """Calcula área."""
        return self.width * self.height
    
    def with_width(self, new_width: float) -> "Rectangle":
        """Crea nuevo rectángulo con diferente ancho."""
        return Rectangle(new_width, self.height)
    
    def with_height(self, new_height: float) -> "Rectangle":
        """Crea nuevo rectángulo con diferente alto."""
        return Rectangle(self.width, new_height)


@dataclass(frozen=True)
class Square:
    """
    Cuadrado - NO hereda de Rectangle.
    
    Tiene su propia implementación independiente.
    """
    side: float
    
    def area(self) -> float:
        """Calcula área."""
        return self.side ** 2
    
    def with_side(self, new_side: float) -> "Square":
        """Crea nuevo cuadrado con diferente lado."""
        return Square(new_side)


def calculate_total_area(shapes: list[Shape]) -> float:
    """
    Calcula área total de varias formas.
    
    ✅ Funciona con cualquier Shape - sin comportamiento inesperado.
    """
    return sum(shape.area() for shape in shapes)


# Uso
shapes = [
    Rectangle(5, 10),
    Square(7),
    Rectangle(3, 4),
]
print(calculate_total_area(shapes))  # 50 + 49 + 12 = 111
```

### ✅ Solución 2: Jerarquía Correcta

```python
# birds_fixed.py
"""Aves con jerarquía correcta que respeta LSP."""
from abc import ABC, abstractmethod
import logging

logger = logging.getLogger(__name__)


class Bird(ABC):
    """
    Ave base - solo comportamiento común a TODAS las aves.
    """
    
    @abstractmethod
    def eat(self) -> str:
        """Todas las aves comen."""
        pass
    
    @abstractmethod
    def make_sound(self) -> str:
        """Todas las aves hacen sonido."""
        pass


class FlyingBird(Bird):
    """
    Ave que puede volar.
    
    Subtipo de Bird que agrega capacidad de vuelo.
    """
    
    @abstractmethod
    def fly(self) -> str:
        """Esta ave puede volar."""
        pass


class SwimmingBird(Bird):
    """
    Ave que puede nadar.
    
    Subtipo de Bird que agrega capacidad de nadar.
    """
    
    @abstractmethod
    def swim(self) -> str:
        """Esta ave puede nadar."""
        pass


class Eagle(FlyingBird):
    """Águila - ave voladora."""
    
    def eat(self) -> str:
        return "Eagle eats prey"
    
    def make_sound(self) -> str:
        return "Screech!"
    
    def fly(self) -> str:
        logger.info("Eagle flying high")
        return "Eagle soaring at 10,000 feet"


class Penguin(SwimmingBird):
    """
    Pingüino - ave nadadora.
    
    ✅ NO hereda de FlyingBird, así que no viola LSP.
    """
    
    def eat(self) -> str:
        return "Penguin eats fish"
    
    def make_sound(self) -> str:
        return "Honk!"
    
    def swim(self) -> str:
        logger.info("Penguin swimming fast")
        return "Penguin diving deep"


class Duck(FlyingBird, SwimmingBird):
    """Pato - puede volar Y nadar (herencia múltiple)."""
    
    def eat(self) -> str:
        return "Duck eats plants and insects"
    
    def make_sound(self) -> str:
        return "Quack!"
    
    def fly(self) -> str:
        return "Duck flying in V formation"
    
    def swim(self) -> str:
        return "Duck paddling on pond"


# ✅ Funciones que usan el tipo correcto
def go_flying(birds: list[FlyingBird]) -> None:
    """Hace volar a aves voladoras."""
    for bird in birds:
        print(bird.fly())  # ✅ Garantizado que pueden volar


def go_swimming(birds: list[SwimmingBird]) -> None:
    """Hace nadar a aves nadadoras."""
    for bird in birds:
        print(bird.swim())  # ✅ Garantizado que pueden nadar


# Uso correcto
flying_birds = [Eagle(), Duck()]
swimming_birds = [Penguin(), Duck()]

go_flying(flying_birds)    # ✅ Funciona
go_swimming(swimming_birds)  # ✅ Funciona
```

---

## Test de LSP

Para verificar si cumples LSP, pregúntate:

1. ¿El subtipo puede hacer **todo** lo que el padre hace?
2. ¿El subtipo mantiene las **mismas garantías**?
3. ¿Puedo usar el subtipo en **cualquier lugar** que use el padre?
4. ¿El subtipo tiene **comportamiento inesperado**?

---

## Conceptos Relacionados

- [[02-Open Closed Principle]] - Principio anterior
- [[04-Interface Segregation Principle]] - Siguiente principio
- [[Strategy Pattern]] - Polimorfismo correcto
- [[Composition over Inheritance]] - Alternativa a herencia

---

*"If it looks like a duck and quacks like a duck but needs batteries, you have the wrong abstraction."*
