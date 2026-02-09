# Chain of Thought (CoT) 🔗

> Razonamiento paso a paso para mejorar la precisión de LLMs.

---

## Contenido

1. [Concepto](#concepto)
2. [Tipos de CoT](#tipos-de-cot)
3. [Implementación](#implementación)
4. [Cuándo Usar CoT](#cuándo-usar-cot)

---

## Concepto

**Chain of Thought** hace que el LLM muestre su razonamiento paso a paso antes de dar una respuesta final.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Sin CoT vs Con CoT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  SIN COT:                                                        │
│  Q: Si tengo 23 manzanas y compro 17 más, ¿cuántas tengo?       │
│  A: 39  ❌ (Incorrecto, debería ser 40)                         │
│                                                                  │
│  CON COT:                                                        │
│  Q: Si tengo 23 manzanas y compro 17 más, ¿cuántas tengo?       │
│  A: Vamos paso a paso:                                           │
│     1. Manzanas iniciales: 23                                    │
│     2. Manzanas compradas: 17                                    │
│     3. Total: 23 + 17 = 40                                       │
│     Respuesta: 40 manzanas ✅                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tipos de CoT

### 1. Zero-Shot CoT

Simplemente agregar "pensemos paso a paso":

```python
# cot/zero_shot.py
"""Zero-shot Chain of Thought."""

def zero_shot_cot(question: str) -> str:
    """
    Genera prompt con zero-shot CoT.
    
    Args:
        question: Pregunta del usuario.
    
    Returns:
        str: Prompt con instrucción CoT.
    """
    return f"""
{question}

Pensemos paso a paso.
"""


# Ejemplo
question = """
Un tren sale de Madrid a las 9:00 AM a 120 km/h hacia Barcelona.
Otro tren sale de Barcelona a las 10:00 AM a 80 km/h hacia Madrid.
Si la distancia entre ciudades es 620 km, ¿a qué hora se cruzan?
"""

prompt = zero_shot_cot(question)
# El modelo razonará paso a paso automáticamente
```

### 2. Few-Shot CoT

Proporcionar ejemplos de razonamiento:

```python
# cot/few_shot.py
"""Few-shot Chain of Thought."""

FEW_SHOT_COT = """
Resuelve los siguientes problemas mostrando tu razonamiento.

Problema: Juan tiene 5 manzanas. María le da 3 más. Luego come 2. 
¿Cuántas manzanas tiene Juan?

Razonamiento:
1. Juan empieza con 5 manzanas
2. María le da 3 más: 5 + 3 = 8 manzanas
3. Juan come 2: 8 - 2 = 6 manzanas
Respuesta: Juan tiene 6 manzanas.

---

Problema: Una tienda tiene 100 productos. Vende el 30% el lunes y 
el 25% del resto el martes. ¿Cuántos quedan?

Razonamiento:
1. Productos iniciales: 100
2. Vendidos el lunes (30%): 100 × 0.30 = 30
3. Quedan después del lunes: 100 - 30 = 70
4. Vendidos el martes (25% de 70): 70 × 0.25 = 17.5 ≈ 18
5. Quedan después del martes: 70 - 18 = 52
Respuesta: Quedan 52 productos.

---

Problema: {question}

Razonamiento:
"""


def few_shot_cot(question: str) -> str:
    """Genera prompt con few-shot CoT."""
    return FEW_SHOT_COT.format(question=question)
```

### 3. Structured CoT

Forzar estructura específica:

```python
# cot/structured.py
"""Structured Chain of Thought."""

STRUCTURED_COT = """
Analiza el problema y responde usando exactamente este formato:

## Problema
{question}

## Datos Conocidos
- [Lista de datos del problema]

## Qué Necesito Encontrar
- [Lo que debo calcular/determinar]

## Pasos de Resolución
1. [Primer paso con cálculo]
2. [Segundo paso con cálculo]
3. [... continuar hasta resolver]

## Verificación
[Verifica que la respuesta tiene sentido]

## Respuesta Final
[Respuesta clara y concisa]
"""
```

---

## Implementación

### Self-Consistency con CoT

```python
# cot/self_consistency.py
"""Self-consistency: generar múltiples razonamientos y votar."""
from collections import Counter
from typing import List
import logging

logger = logging.getLogger(__name__)


class SelfConsistentCoT:
    """
    Genera múltiples cadenas de razonamiento y selecciona
    la respuesta más consistente.
    """
    
    def __init__(
        self,
        llm,
        n_samples: int = 5,
        temperature: float = 0.7
    ):
        self.llm = llm
        self.n_samples = n_samples
        self.temperature = temperature
    
    def solve(self, question: str) -> dict:
        """
        Resuelve problema con self-consistency.
        
        Args:
            question: Problema a resolver.
        
        Returns:
            dict: Respuesta y razonamientos.
        """
        prompt = f"{question}\n\nPensemos paso a paso."
        
        answers = []
        reasonings = []
        
        for i in range(self.n_samples):
            # Generar razonamiento
            response = self.llm.complete(
                prompt,
                temperature=self.temperature
            )
            
            # Extraer respuesta final
            answer = self._extract_answer(response)
            
            answers.append(answer)
            reasonings.append(response)
            logger.debug(f"Sample {i+1}: {answer}")
        
        # Votar por la respuesta más común
        counter = Counter(answers)
        best_answer, votes = counter.most_common(1)[0]
        
        # Encontrar el mejor razonamiento para esa respuesta
        best_reasoning = next(
            r for r, a in zip(reasonings, answers) 
            if a == best_answer
        )
        
        logger.info(f"Votes: {counter}")
        
        return {
            "answer": best_answer,
            "confidence": votes / self.n_samples,
            "reasoning": best_reasoning,
            "all_answers": answers
        }
    
    def _extract_answer(self, text: str) -> str:
        """Extrae la respuesta final del razonamiento."""
        # Buscar patrones comunes
        if "Respuesta:" in text:
            return text.split("Respuesta:")[-1].strip().split("\n")[0]
        if "respuesta es" in text.lower():
            return text.lower().split("respuesta es")[-1].strip().split("\n")[0]
        # Última línea como fallback
        return text.strip().split("\n")[-1]


# Uso
solver = SelfConsistentCoT(llm=my_llm, n_samples=5)
result = solver.solve("¿Cuánto es 17 × 23?")

print(f"Respuesta: {result['answer']}")
print(f"Confianza: {result['confidence']:.0%}")
```

### CoT para Código

```python
# cot/code_reasoning.py
"""CoT para debugging y análisis de código."""

CODE_COT_PROMPT = """
Analiza el siguiente código paso a paso.

```python
{code}
```

## Análisis Paso a Paso

### 1. ¿Qué hace el código?
[Describe el propósito general]

### 2. Flujo de Ejecución
[Describe cómo fluye la ejecución línea por línea]

### 3. Posibles Problemas
[Identifica bugs, edge cases, o mejoras]

### 4. Complejidad
- Tiempo: [O(?)]
- Espacio: [O(?)]

### 5. Conclusión
[Resumen y recomendaciones]
"""


def analyze_code_cot(code: str) -> str:
    """
    Analiza código usando CoT.
    
    Args:
        code: Código a analizar.
    
    Returns:
        str: Prompt formateado.
    """
    return CODE_COT_PROMPT.format(code=code)
```

---

## Cuándo Usar CoT

| Escenario | CoT Ayuda? | Por qué |
|-----------|------------|---------|
| **Matemáticas** | ✅ Mucho | Cálculos paso a paso |
| **Lógica/Puzzles** | ✅ Mucho | Razonamiento explícito |
| **Programación** | ✅ Bastante | Debugging, análisis |
| **Clasificación simple** | ❌ Poco | Overhead innecesario |
| **Generación creativa** | ❌ Poco | No es razonamiento |

---

## Variantes Avanzadas

```
┌─────────────────────────────────────────────────────────────────┐
│                    Árbol de Técnicas CoT                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                        Chain of Thought                          │
│                              │                                   │
│           ┌──────────────────┼──────────────────┐               │
│           │                  │                  │               │
│      Zero-Shot          Few-Shot          Structured            │
│           │                  │                  │               │
│           └────────┬─────────┴──────────────────┘               │
│                    │                                             │
│        ┌───────────┼───────────┐                                │
│        │           │           │                                │
│   Self-        Tree of    Skeleton                              │
│  Consistency   Thoughts    of Thought                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

- **[[Tree of Thoughts]]**: Explora múltiples caminos de razonamiento
- **Skeleton of Thought**: Primero estructura, luego detalla
- **Plan and Solve**: Planifica antes de resolver

---

## Conceptos Relacionados

- [[Prompt Engineering]] - Técnicas de prompting
- [[Tree of Thoughts]] - Búsqueda en árbol de razonamientos
- [[ReAct Pattern]] - CoT + acciones
- [[How LLMs Work]] - Por qué funciona CoT
- [[Self-Reflection Agents]] - Auto-evaluación del razonamiento
- [[Guide AI Concepts]] - Índice principal

---

## Recursos

- [Chain-of-Thought Paper](https://arxiv.org/abs/2201.11903)
- [Self-Consistency Paper](https://arxiv.org/abs/2203.11171)

---

*"Let's think step by step" - The magic words that unlocked reasoning in LLMs.*
