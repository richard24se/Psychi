# Reinforcement Learning 🎮

> Aprendizaje por refuerzo: aprender por ensayo y error.

---

## Concepto

```
┌─────────┐  Action   ┌─────────────┐
│  Agent  │ ────────→ │ Environment │
│         │ ←──────── │             │
└─────────┘  Reward   └─────────────┘
             + State
```

---

## Componentes

| Componente | Descripción | Ejemplo |
|------------|-------------|---------|
| **Agent** | Toma decisiones | Modelo AI |
| **Environment** | Mundo donde actúa | Juego, simulación |
| **State** | Situación actual | Posición en tablero |
| **Action** | Decisión del agente | Mover pieza |
| **Reward** | Señal de feedback | +1 ganar, -1 perder |
| **Policy** | Estrategia del agente | π(s) → a |

---

## Algoritmos

| Algoritmo | Tipo | Uso |
|-----------|------|-----|
| Q-Learning | Model-free | Tabular, simple |
| DQN | Deep RL | Atari games |
| PPO | Policy gradient | Robotics, LLM tuning |
| A3C | Actor-Critic | Multi-threaded |
| RLHF | Human feedback | LLM alignment |

---

## RLHF para LLMs

```
1. Pre-train LLM (supervised)
2. Collect human preferences (comparisons)
3. Train reward model
4. Fine-tune LLM with PPO using reward model
```

> [!IMPORTANT]
> RLHF es lo que hace que ChatGPT sea útil y seguro. Sin RLHF, los LLMs solo completan texto.

---

## Conceptos Relacionados

- [[Supervised Learning]] - Aprendizaje supervisado
- [[Fine-Tuning Basics]] - Fine-tuning LLMs
- [[AI Ethics and Responsible AI]] - AI responsable
- [[AI Concepts]] - Índice

---

*"The agent learns by maximizing cumulative reward."*
