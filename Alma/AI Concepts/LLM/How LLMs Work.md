# How LLMs Work 🧠

> Entendiendo la arquitectura detrás de los modelos de lenguaje modernos.

---

## Contenido

1. [Arquitectura Transformer](#arquitectura-transformer)
2. [Tokenización](#tokenización)
3. [El Proceso de Generación](#el-proceso-de-generación)
4. [Entrenamiento](#entrenamiento)

---

## Arquitectura Transformer

Los LLMs modernos (GPT, Claude, Gemini) se basan en la arquitectura **Transformer** introducida en 2017.

### Componentes Principales

| Componente | Función |
|------------|---------|
| **Tokenizer** | Convierte texto a números |
| **Embedding Layer** | Convierte tokens a vectores |
| **Attention Mechanism** | Relaciona palabras entre sí |
| **Feed Forward** | Procesa cada posición |
| **Output Layer** | Predice siguiente token |

### Attention: La Clave

El mecanismo de **Self-Attention** permite que cada palabra "mire" a todas las demás:

```python
# attention.py
"""Implementación simplificada de Self-Attention."""
import numpy as np
import logging

logger = logging.getLogger(__name__)


def softmax(x: np.ndarray) -> np.ndarray:
    """Aplica softmax para normalizar scores."""
    exp_x = np.exp(x - np.max(x, axis=-1, keepdims=True))
    return exp_x / np.sum(exp_x, axis=-1, keepdims=True)


def self_attention(
    query: np.ndarray,
    key: np.ndarray,
    value: np.ndarray,
    mask: np.ndarray = None
) -> np.ndarray:
    """
    Calcula self-attention.
    
    Args:
        query: Matriz de queries (seq_len, d_k).
        key: Matriz de keys (seq_len, d_k).
        value: Matriz de values (seq_len, d_v).
        mask: Máscara opcional para atención causal.
    
    Returns:
        np.ndarray: Output de attention.
    
    Fórmula: Attention(Q, K, V) = softmax(QK^T / sqrt(d_k)) * V
    """
    d_k = query.shape[-1]
    
    # Calcular scores: QK^T
    scores = np.matmul(query, key.T) / np.sqrt(d_k)
    logger.debug(f"Attention scores shape: {scores.shape}")
    
    # Aplicar máscara causal (para generación)
    if mask is not None:
        scores = scores + (mask * -1e9)
    
    # Softmax para obtener pesos
    attention_weights = softmax(scores)
    
    # Multiplicar por values
    output = np.matmul(attention_weights, value)
    
    return output


# Ejemplo
seq_len, d_model = 5, 64

# Simular embeddings de 5 tokens
embeddings = np.random.randn(seq_len, d_model)

# En práctica, Q, K, V se proyectan de embeddings
Q = embeddings  # Simplificado
K = embeddings
V = embeddings

output = self_attention(Q, K, V)
print(f"Output shape: {output.shape}")  # (5, 64)
```

---

## Tokenización

Los LLMs no procesan texto directamente, sino **tokens**.

### Tipos de Tokenización

| Método | Ejemplo | Uso |
|--------|---------|-----|
| **Word** | "hello world" → ["hello", "world"] | Simple pero vocabulario grande |
| **Character** | "hello" → ["h","e","l","l","o"] | Vocabulario pequeño, secuencias largas |
| **Subword (BPE)** | "unhappiness" → ["un", "happi", "ness"] | Balance ideal, usado por GPT |
| **SentencePiece** | Similar a BPE | Usado por Gemini, LLaMA |

### Ejemplo con tiktoken

```python
# tokenization.py
"""Demostración de tokenización."""
import tiktoken
import logging

logger = logging.getLogger(__name__)


def demonstrate_tokenization():
    """Muestra cómo funciona la tokenización."""
    # Encoder de GPT-4
    enc = tiktoken.encoding_for_model("gpt-4")
    
    text = "Los LLMs son increíbles para programación."
    
    # Tokenizar
    tokens = enc.encode(text)
    logger.info(f"Texto: {text}")
    logger.info(f"Tokens: {tokens}")
    logger.info(f"Número de tokens: {len(tokens)}")
    
    # Ver cada token
    for token in tokens:
        decoded = enc.decode([token])
        print(f"  Token {token}: '{decoded}'")
    
    # Decodificar de vuelta
    decoded_text = enc.decode(tokens)
    assert decoded_text == text
    
    return tokens


# Uso
tokens = demonstrate_tokenization()
# Texto: Los LLMs son increíbles para programación.
# Tokens: [30831, 445, 11, 30392, 837, ...]
# Número de tokens: 9
```

---

## El Proceso de Generación

### Generación Autoregresiva

Los LLMs generan un token a la vez, usando los anteriores como contexto:

```
Input:  "El gato está en el"
Step 1: "El gato está en el" → [tejado] (0.7)
Step 2: "El gato está en el tejado" → [.] (0.9)
Step 3: "El gato está en el tejado." → [EOS]
```

```python
# generation.py
"""Simulación de generación de texto."""
import numpy as np
import logging
from typing import List

logger = logging.getLogger(__name__)


def generate_text(
    model,  # LLM
    prompt: str,
    max_tokens: int = 100,
    temperature: float = 0.7,
    top_p: float = 0.9
) -> str:
    """
    Genera texto de forma autoregresiva.
    
    Args:
        model: Modelo de lenguaje.
        prompt: Texto inicial.
        max_tokens: Máximo de tokens a generar.
        temperature: Control de creatividad (0-2).
        top_p: Nucleus sampling threshold.
    
    Returns:
        str: Texto generado.
    """
    tokens = tokenize(prompt)
    
    for _ in range(max_tokens):
        # 1. Obtener probabilidades del siguiente token
        logits = model.forward(tokens)
        
        # 2. Aplicar temperature (divide logits)
        logits = logits / temperature
        
        # 3. Convertir a probabilidades
        probs = softmax(logits)
        
        # 4. Aplicar top-p (nucleus sampling)
        sorted_probs = np.sort(probs)[::-1]
        cumsum = np.cumsum(sorted_probs)
        cutoff_idx = np.searchsorted(cumsum, top_p)
        
        # 5. Samplear siguiente token
        next_token = np.random.choice(
            len(probs),
            p=probs
        )
        
        # 6. Agregar al contexto
        tokens.append(next_token)
        
        # 7. Parar si es token de fin
        if next_token == EOS_TOKEN:
            break
    
    return detokenize(tokens)
```

### Parámetros de Generación

| Parámetro | Rango | Efecto |
|-----------|-------|--------|
| **Temperature** | 0-2 | 0=determinístico, 2=muy creativo |
| **Top-p** | 0-1 | Nucleus sampling, filtra tokens improbables |
| **Top-k** | 1-100 | Solo considera los k tokens más probables |
| **Max tokens** | 1-∞ | Límite de generación |

---

## Entrenamiento

### Fases del Entrenamiento

```
┌─────────────────────────────────────────────────────────────────┐
│                   LLM Training Pipeline                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. PRE-TRAINING (Semanas/Meses)                                │
│     ├── Dataset: Internet, libros, código                       │
│     ├── Objetivo: Predecir siguiente token                      │
│     └── Resultado: Modelo base (GPT-4 base)                     │
│                          │                                       │
│                          ▼                                       │
│  2. SUPERVISED FINE-TUNING (Días)                               │
│     ├── Dataset: Instrucciones + respuestas de humanos          │
│     ├── Objetivo: Seguir instrucciones                          │
│     └── Resultado: Modelo instructivo                           │
│                          │                                       │
│                          ▼                                       │
│  3. RLHF - Reinforcement Learning from Human Feedback           │
│     ├── Reward Model: Humanos rankean respuestas                │
│     ├── PPO: Optimiza para maximizar reward                     │
│     └── Resultado: Modelo alineado (ChatGPT)                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Conceptos Relacionados

- [[Prompt Engineering]] - Cómo comunicarse con LLMs
- [[Context Window Management]] - Manejar el límite de contexto
- [[Temperature and Sampling]] - Control de generación
- [[Fine-Tuning LLMs]] - Personalizar modelos
- [[Transformers Architecture]] - Arquitectura en detalle
- [[AI Concepts]] - Índice principal

---

## Recursos

- [Attention Is All You Need (Paper original)](https://arxiv.org/abs/1706.03762)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [Andrej Karpathy - Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY)

---

*"LLMs are just next-token predictors, but turns out next-token prediction is all you need."*
