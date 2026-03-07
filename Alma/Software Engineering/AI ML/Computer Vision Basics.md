# Computer Vision Basics 👁️

> Visión por computadora: detección, clasificación, y segmentación.

---

## PyTorch Classification

```python
import torch
import torchvision.transforms as transforms
from torchvision import models

model = models.resnet50(weights=models.ResNet50_Weights.DEFAULT)
model.eval()

transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]),
])

with torch.no_grad():
    output = model(transform(image).unsqueeze(0))
    prediction = output.argmax(dim=1)
```

---

## YOLO Object Detection

```python
from ultralytics import YOLO

model = YOLO('yolov8n.pt')
results = model('image.jpg')

for result in results:
    for box in result.boxes:
        print(f"Class: {result.names[int(box.cls)]}, Confidence: {box.conf:.2f}")
```

---

## Tasks

| Task | Descripción | Modelo |
|------|-------------|--------|
| Classification | Qué hay en la imagen | ResNet, EfficientNet |
| Detection | Dónde están los objetos | YOLO, DETR |
| Segmentation | Pixel-level classification | Mask R-CNN, SAM |
| OCR | Text recognition | Tesseract, PaddleOCR |

---

## Conceptos Relacionados

- [[ML Model Serving]] - Serving
- [[MLOps Pipeline]] - MLOps
- [[LLM Fundamentals]] - AI

---

*"Teaching machines to see."*
