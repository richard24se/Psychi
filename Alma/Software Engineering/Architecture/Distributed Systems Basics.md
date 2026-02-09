# Distributed Systems Basics 🌐

> Fundamentos de sistemas distribuidos.

---

## Características

```
┌─────────────────────────────────────────────────────────────────┐
│                    Distributed System                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Node 1 ←──network──→ Node 2 ←──network──→ Node 3              │
│                                                                  │
│  Challenges:                                                     │
│  • Network failures                                             │
│  • Partial failures                                             │
│  • Clock synchronization                                        │
│  • Consensus                                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Fallacies

Las 8 falacias de los sistemas distribuidos:

1. La red es confiable
2. La latencia es cero
3. El ancho de banda es infinito
4. La red es segura
5. La topología no cambia
6. Hay un administrador
7. El costo de transporte es cero
8. La red es homogénea

---

## Patterns

| Pattern | Propósito |
|---------|-----------|
| **Replication** | Disponibilidad |
| **Sharding** | Escalabilidad |
| **Consensus** | Consistencia |
| **Leader election** | Coordinación |
| **Circuit breaker** | Resiliencia |

---

## Conceptos Relacionados

- [[CAP Theorem]] - Trade-offs
- [[Microservices Patterns]] - Arquitectura
- [[Event-Driven Architecture]] - Comunicación
- [[Software Engineering]] - Índice

---

*"Distribution brings complexity."*
