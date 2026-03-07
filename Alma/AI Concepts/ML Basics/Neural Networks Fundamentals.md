# Neural Networks Fundamentals 🧠

> Redes neuronales: la base del deep learning.

---

## Estructura

```
Input Layer    Hidden Layers    Output Layer
  ○ ─────┐
  ○ ─────┼───── ○ ─────── ○ ─────── ○ (output)
  ○ ─────┤      ○ ─────── ○
  ○ ─────┘      ○
```

---

## Componentes

| Componente | Función |
|------------|---------|
| **Neuron** | Weighted sum + activation |
| **Weight** | Importancia de la conexión |
| **Bias** | Offset del neuron |
| **Activation** | Introduce no-linealidad |
| **Loss** | Error a minimizar |
| **Optimizer** | Ajusta weights (SGD, Adam) |

---

## Activaciones

| Función | Rango | Uso |
|---------|-------|-----|
| ReLU | [0, ∞) | Hidden layers (default) |
| Sigmoid | (0, 1) | Clasificación binaria |
| Softmax | (0, 1) sum=1 | Clasificación multi-clase |
| Tanh | (-1, 1) | Hidden layers |

---

## PyTorch Ejemplo

```python
import torch
import torch.nn as nn

class SimpleNet(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(input_size, hidden_size),
            nn.ReLU(),
            nn.Dropout(0.2),
            nn.Linear(hidden_size, hidden_size),
            nn.ReLU(),
            nn.Linear(hidden_size, output_size)
        )
    
    def forward(self, x):
        return self.layers(x)

model = SimpleNet(784, 128, 10)  # MNIST
```

---

## Conceptos Relacionados

- [[Supervised Learning]] - Entrenamiento
- [[Deep Learning Fundamentals]] - Deep learning
- [[Transformers Architecture]] - Transformers
- [[AI Concepts]] - Índice

---

*"A neural network is a universal function approximator."*
