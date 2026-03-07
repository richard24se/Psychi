# Transformers Architecture 🤖

> La arquitectura que revolucionó la AI: Attention Is All You Need.

---

## Componentes

```
Input → Tokenization → Embedding + Positional Encoding
    → [Encoder: Self-Attention + FFN] × N
    → [Decoder: Masked Attention + Cross-Attention + FFN] × N
    → Output Logits → Softmax → Token
```

---

## Self-Attention

```
Q (Query), K (Key), V (Value)

Attention(Q,K,V) = softmax(QK^T / √d_k) · V
```

| Concepto | Función |
|----------|---------|
| **Query** | "¿Qué estoy buscando?" |
| **Key** | "¿Qué tengo?" |
| **Value** | "¿Qué devuelvo?" |
| **Multi-Head** | Múltiples perspectives en paralelo |

---

## Variantes

| Modelo | Tipo | Uso |
|--------|------|-----|
| **BERT** | Encoder-only | Clasificación, NER, embeddings |
| **GPT** | Decoder-only | Generación de texto |
| **T5** | Encoder-Decoder | Traducción, resumen |
| **Vision Transformer** | Encoder | Visión por computadora |

---

## Evolución

```
2017: Transformer (Vaswani et al.)
2018: BERT, GPT-1
2019: GPT-2, T5
2020: GPT-3 (175B params)
2022: ChatGPT (GPT-3.5 + RLHF)
2023: GPT-4, Gemini, Claude
2024: GPT-4o, Gemini 2.0, Claude 3.5
```

---

## Conceptos Relacionados

- [[Neural Networks Fundamentals]] - Base
- [[How LLMs Work]] - LLMs
- [[NLP with Transformers]] - NLP práctico
- [[AI Concepts]] - Índice

---

*"Attention is all you need — and it changed everything."*
