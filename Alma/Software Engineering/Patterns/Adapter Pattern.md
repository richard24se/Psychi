# Adapter Pattern 🔌

> Compatibilizar interfaces incompatibles.

---

## Problema

```python
# Legacy XML service
class LegacyXMLService:
    def get_data_xml(self) -> str:
        return "<data><item>value</item></data>"


# New JSON API expects dict
def process_data(data: dict):
    return data["item"]


# ❌ Incompatible
legacy = LegacyXMLService()
# process_data(legacy.get_data_xml())  # Error!
```

---

## Solución

```python
import xml.etree.ElementTree as ET
from abc import ABC, abstractmethod


class DataProvider(ABC):
    @abstractmethod
    def get_data(self) -> dict: ...


class XMLToJSONAdapter(DataProvider):
    """Adapta XML a dict."""
    
    def __init__(self, legacy_service: LegacyXMLService):
        self.legacy = legacy_service
    
    def get_data(self) -> dict:
        xml_data = self.legacy.get_data_xml()
        root = ET.fromstring(xml_data)
        return self._xml_to_dict(root)
    
    def _xml_to_dict(self, element) -> dict:
        return {child.tag: child.text for child in element}


# Uso
adapter = XMLToJSONAdapter(LegacyXMLService())
data = adapter.get_data()  # {'item': 'value'}
process_data(data)  # ✓ Funciona
```

---

## Adapter de Función

```python
# Adaptar función sync a interface async
def sync_fetch(url: str) -> dict:
    return requests.get(url).json()


async def async_adapter(url: str) -> dict:
    loop = asyncio.get_event_loop()
    return await loop.run_in_executor(None, sync_fetch, url)
```

---

## Conceptos Relacionados

- [[Facade Pattern]] - Simplificar interfaces
- [[Decorator Pattern]] - Extender
- [[Hexagonal Architecture]] - Ports/Adapters
- [[Software Engineering]] - Índice

---

*"Convert one interface to another."*
