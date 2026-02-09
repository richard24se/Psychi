# Template Method Pattern 📋

> Definir esqueleto de algoritmo, delegar pasos a subclases.

---

## Estructura

```python
from abc import ABC, abstractmethod


class DataExporter(ABC):
    """Template method para exportación de datos."""
    
    def export(self, data: list):
        """Algoritmo template - pasos fijos."""
        validated = self.validate(data)
        transformed = self.transform(validated)
        formatted = self.format(transformed)
        return self.output(formatted)
    
    def validate(self, data: list) -> list:
        """Paso común - puede sobrescribirse."""
        return [d for d in data if d is not None]
    
    @abstractmethod
    def transform(self, data: list) -> list:
        """Paso obligatorio para subclases."""
        pass
    
    @abstractmethod
    def format(self, data: list) -> str:
        """Paso obligatorio para subclases."""
        pass
    
    def output(self, formatted: str) -> str:
        """Paso común."""
        return formatted


class CSVExporter(DataExporter):
    def transform(self, data):
        return [self._to_row(d) for d in data]
    
    def format(self, data):
        return "\n".join(",".join(row) for row in data)
    
    def _to_row(self, item):
        return [str(v) for v in item.values()]


class JSONExporter(DataExporter):
    def transform(self, data):
        return data
    
    def format(self, data):
        return json.dumps(data, indent=2)


# Uso
csv_export = CSVExporter().export(data)
json_export = JSONExporter().export(data)
```

---

## Hook Methods

```python
class ProcessPipeline(ABC):
    def run(self):
        self.before_run()  # Hook
        self._execute()
        self.after_run()   # Hook
    
    def before_run(self):
        pass  # Override opcional
    
    def after_run(self):
        pass


class MyPipeline(ProcessPipeline):
    def before_run(self):
        logger.info("Starting...")
```

---

## Conceptos Relacionados

- [[Strategy Pattern]] - Similar
- [[Factory Pattern]] - Creation
- [[Command Pattern]] - Actions
- [[Software Engineering]] - Índice

---

*"Same skeleton, different flesh."*
