# Deep Learning Fundamentals 🧠

> Fundamentos de Deep Learning: neural networks, training, architectures.

---

## Neural Network

```python
import torch
import torch.nn as nn

class SimpleNet(nn.Module):
    def __init__(self, input_dim, hidden_dim, output_dim):
        super().__init__()
        self.layers = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, output_dim),
        )
    
    def forward(self, x):
        return self.layers(x)

model = SimpleNet(784, 256, 10)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
criterion = nn.CrossEntropyLoss()
```

---

## Architectures

| Architecture | Uso |
|-------------|-----|
| CNN | Images, spatial data |
| RNN/LSTM | Sequential data |
| Transformer | NLP, everything now |
| GAN | Generation |
| Autoencoder | Compression, anomaly detection |
| Diffusion | Image/video generation |

---

## Conceptos Relacionados

- [[NLP with Transformers]] - Transformers
- [[Computer Vision Basics]] - CNN
- [[ML Model Serving]] - Serving

---

*"Deep learning: learning representations from data."*
