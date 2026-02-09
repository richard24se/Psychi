# Prompt Engineering 🎯

> El arte de comunicarse efectivamente con LLMs.

---

## Contenido

1. [Fundamentos](#fundamentos)
2. [Técnicas Básicas](#técnicas-básicas)
3. [Técnicas Avanzadas](#técnicas-avanzadas)
4. [Patrones de Prompts](#patrones-de-prompts)

---

## Fundamentos

**Prompt Engineering** es el proceso de diseñar inputs que guían al LLM hacia outputs deseados.

### Componentes de un Prompt

| Componente | Propósito | Ejemplo |
|------------|-----------|---------|
| **System** | Define rol y reglas | "Eres un experto en Python" |
| **Context** | Información de fondo | Documentación, ejemplos |
| **Instruction** | Qué hacer | "Escribe una función que..." |
| **Input** | Datos a procesar | El código a revisar |
| **Output Format** | Cómo responder | "Responde en JSON" |

---

## Técnicas Básicas

### 1. Zero-Shot

Pedir directamente sin ejemplos:

```python
# prompts/zero_shot.py
"""Ejemplo de zero-shot prompting."""

prompt = """
Clasifica el siguiente texto como POSITIVO, NEGATIVO o NEUTRAL.

Texto: "El producto llegó rápido pero la calidad es mediocre."

Clasificación:
"""

# Respuesta esperada: NEUTRAL o NEGATIVO
```

### 2. Few-Shot

Proporcionar ejemplos:

```python
# prompts/few_shot.py
"""Ejemplo de few-shot prompting."""

prompt = """
Clasifica el sentimiento de los siguientes textos.

Texto: "¡Me encanta este producto! Lo mejor que he comprado."
Sentimiento: POSITIVO

Texto: "Horrible experiencia. Nunca más compro aquí."
Sentimiento: NEGATIVO

Texto: "El producto está bien, cumple su función básica."
Sentimiento: NEUTRAL

Texto: "El producto llegó rápido pero la calidad es mediocre."
Sentimiento:
"""

# Respuesta: NEUTRAL (con contexto de ejemplos)
```

### 3. Role Prompting

Asignar un rol al modelo:

```python
# prompts/role.py
"""Ejemplo de role prompting."""

prompt = """
Eres un senior software engineer con 15 años de experiencia en Python.
Revisas código de manera constructiva, señalando problemas y 
sugiriendo mejoras con ejemplos concretos.

Revisa el siguiente código:

```python
def procesar(data):
    result = []
    for i in range(len(data)):
        if data[i] > 0:
            result.append(data[i] * 2)
    return result
```

Tu revisión:
"""
```

---

## Técnicas Avanzadas

### 4. Chain of Thought (CoT)

Pedir razonamiento paso a paso:

```python
# prompts/chain_of_thought.py
"""Chain of Thought prompting."""

# Sin CoT (puede fallar)
prompt_basic = """
Si tengo 3 manzanas y compro 2 bolsas con 6 manzanas cada una,
luego regalo la mitad de todas mis manzanas, ¿cuántas me quedan?
"""

# Con CoT (más preciso)
prompt_cot = """
Si tengo 3 manzanas y compro 2 bolsas con 6 manzanas cada una,
luego regalo la mitad de todas mis manzanas, ¿cuántas me quedan?

Resolvamos paso a paso:
1. Manzanas iniciales: 
2. Manzanas compradas:
3. Total antes de regalar:
4. Después de regalar la mitad:

Respuesta final:
"""
```

Ver: [[Chain of Thought]]

### 5. Self-Consistency

Generar múltiples respuestas y votar:

```python
# prompts/self_consistency.py
"""Self-consistency prompting."""
from collections import Counter
import logging

logger = logging.getLogger(__name__)


def self_consistent_answer(
    llm,
    prompt: str,
    n_samples: int = 5,
    temperature: float = 0.7
) -> str:
    """
    Genera múltiples respuestas y retorna la más común.
    
    Args:
        llm: Cliente del LLM.
        prompt: Prompt con CoT.
        n_samples: Número de muestras.
        temperature: Variación en respuestas.
    
    Returns:
        str: Respuesta más consistente.
    """
    answers = []
    
    for i in range(n_samples):
        response = llm.complete(prompt, temperature=temperature)
        # Extraer respuesta final
        answer = extract_final_answer(response)
        answers.append(answer)
        logger.debug(f"Sample {i+1}: {answer}")
    
    # Votar por la más común
    counter = Counter(answers)
    most_common = counter.most_common(1)[0][0]
    
    logger.info(f"Votes: {counter}")
    logger.info(f"Selected: {most_common}")
    
    return most_common
```

### 6. Structured Output

Forzar formato específico:

```python
# prompts/structured.py
"""Prompts para output estructurado."""

prompt_json = """
Analiza el siguiente error de Python y responde SOLO con JSON válido.

Error:
TypeError: unsupported operand type(s) for +: 'int' and 'str'

Responde con este formato exacto:
{
  "error_type": "string",
  "cause": "string",
  "fix": "string",
  "example_code": "string"
}
"""

# Con OpenAI JSON mode
response = client.chat.completions.create(
    model="gpt-4o",
    response_format={"type": "json_object"},
    messages=[{"role": "user", "content": prompt_json}]
)
```

---

## Patrones de Prompts

### Template System Prompt

```python
# prompts/templates.py
"""Templates reutilizables de prompts."""

EXPERT_TEMPLATE = """
Eres un experto en {domain} con {years} años de experiencia.
Tu objetivo es {goal}.

Reglas:
- {rule_1}
- {rule_2}
- {rule_3}

Formato de respuesta:
{output_format}
"""

CODE_REVIEWER = EXPERT_TEMPLATE.format(
    domain="desarrollo de software",
    years="15",
    goal="revisar código y sugerir mejoras",
    rule_1="Sé constructivo y educativo",
    rule_2="Proporciona ejemplos concretos",
    rule_3="Prioriza seguridad y mantenibilidad",
    output_format="""
## Resumen
[Evaluación general]

## Problemas Encontrados
1. [Problema]: [Sugerencia]

## Código Mejorado
```python
[código]
```
"""
)
```

### Prompt para Agentes

```python
# prompts/agent.py
"""Prompts para agentes con tools."""

REACT_PROMPT = """
Responde a la pregunta del usuario usando las herramientas disponibles.

Herramientas disponibles:
{tools_description}

Usa este formato:
Thought: [Tu razonamiento sobre qué hacer]
Action: [Nombre de la herramienta]
Action Input: [Input para la herramienta]
Observation: [Resultado de la herramienta]
... (repite Thought/Action/Observation si es necesario)
Thought: Tengo la respuesta final
Final Answer: [Tu respuesta al usuario]

Pregunta: {question}
"""
```

Ver: [[ReAct Pattern]]

---

## Tips y Best Practices

| Tip | Descripción |
|-----|-------------|
| **Sé específico** | "Resume en 3 puntos" > "Resume" |
| **Usa delimitadores** | ```código```, <datos>, ### Sección |
| **Define el output** | Especifica formato exacto |
| **Itera** | Refina el prompt basado en resultados |
| **Ejemplos de calidad** | Pocos ejemplos buenos > muchos malos |

---

## Conceptos Relacionados

- [[How LLMs Work]] - Cómo procesan los prompts
- [[Chain of Thought]] - Razonamiento paso a paso
- [[ReAct Pattern]] - Prompts para agentes
- [[Temperature and Sampling]] - Controlar creatividad
- [[Context Window Management]] - Optimizar el contexto
- [[AI Concepts]] - Índice principal

---

*"The prompt is the new programming language."*
