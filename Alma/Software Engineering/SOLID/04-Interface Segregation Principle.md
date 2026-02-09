# Interface Segregation Principle (ISP) 🧩

> "Los clientes no deberían depender de interfaces que no usan." - Robert C. Martin

---

## Contenido

1. [El Principio](#el-principio)
2. [El Problema](#el-problema)
3. [La Solución](#la-solución)
4. [Cuándo Dividir Interfaces](#cuándo-dividir-interfaces)

---

## El Principio

**ISP** dice que es mejor tener muchas interfaces pequeñas y específicas que una grande y general.

```
┌─────────────────────────────────────────────────────────────┐
│                   VIOLANDO ISP                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   interface Worker {                                        │
│       work()                                                │
│       eat()        ← Robot no come                          │
│       sleep()      ← Robot no duerme                        │
│   }                                                         │
│                                                             │
│   Robot debe implementar métodos que NO NECESITA            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

                          vs

┌─────────────────────────────────────────────────────────────┐
│                   APLICANDO ISP                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   interface Workable { work() }                             │
│   interface Eatable  { eat() }                              │
│   interface Sleepable { sleep() }                           │
│                                                             │
│   Human implements Workable, Eatable, Sleepable             │
│   Robot implements Workable   ← Solo lo que necesita        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## El Problema

### ❌ Fat Interface

```python
# printer.py
"""Interface gorda que viola ISP."""
from abc import ABC, abstractmethod
import logging

logger = logging.getLogger(__name__)


class MultiFunctionDevice(ABC):
    """
    Dispositivo multifunción - Interface FAT.
    
    ❌ Fuerza a implementar TODO aunque no se necesite.
    """
    
    @abstractmethod
    def print_document(self, doc: str) -> None:
        """Imprime documento."""
        pass
    
    @abstractmethod
    def scan_document(self) -> str:
        """Escanea documento."""
        pass
    
    @abstractmethod
    def fax_document(self, doc: str, number: str) -> None:
        """Envía fax."""
        pass
    
    @abstractmethod
    def copy_document(self) -> None:
        """Copia documento."""
        pass
    
    @abstractmethod
    def staple_document(self) -> None:
        """Engrapa documento."""
        pass


class ModernPrinter(MultiFunctionDevice):
    """Impresora moderna - implementa todo."""
    
    def print_document(self, doc: str) -> None:
        logger.info(f"Printing: {doc}")
    
    def scan_document(self) -> str:
        logger.info("Scanning...")
        return "scanned_content"
    
    def fax_document(self, doc: str, number: str) -> None:
        logger.info(f"Faxing to {number}")
    
    def copy_document(self) -> None:
        logger.info("Copying...")
    
    def staple_document(self) -> None:
        logger.info("Stapling...")


class SimplePrinter(MultiFunctionDevice):
    """
    Impresora simple - FORZADA a implementar métodos inútiles.
    
    ❌ Solo imprime, pero debe implementar scan, fax, etc.
    """
    
    def print_document(self, doc: str) -> None:
        logger.info(f"Simple print: {doc}")
    
    def scan_document(self) -> str:
        # ❌ No puede escanear, pero debe implementar
        raise NotImplementedError("This printer cannot scan")
    
    def fax_document(self, doc: str, number: str) -> None:
        # ❌ No puede enviar fax
        raise NotImplementedError("This printer cannot fax")
    
    def copy_document(self) -> None:
        # ❌ No puede copiar
        raise NotImplementedError("This printer cannot copy")
    
    def staple_document(self) -> None:
        # ❌ No puede engrapar
        raise NotImplementedError("This printer cannot staple")
```

---

## La Solución

### ✅ Interfaces Segregadas

```python
# printer_interfaces.py
"""Interfaces segregadas que cumplen ISP."""
from typing import Protocol
import logging

logger = logging.getLogger(__name__)


# Interfaces pequeñas y específicas
class Printable(Protocol):
    """Interface para impresión."""
    
    def print_document(self, doc: str) -> None:
        """Imprime documento."""
        ...


class Scannable(Protocol):
    """Interface para escaneo."""
    
    def scan_document(self) -> str:
        """Escanea documento."""
        ...


class Faxable(Protocol):
    """Interface para fax."""
    
    def fax_document(self, doc: str, number: str) -> None:
        """Envía fax."""
        ...


class Copyable(Protocol):
    """Interface para copia."""
    
    def copy_document(self) -> None:
        """Copia documento."""
        ...


class Stapleable(Protocol):
    """Interface para engrapado."""
    
    def staple_document(self) -> None:
        """Engrapa documento."""
        ...
```

```python
# printers.py
"""Implementaciones que usan solo interfaces necesarias."""
import logging

logger = logging.getLogger(__name__)


class SimplePrinter:
    """
    Impresora simple.
    
    ✅ Solo implementa Printable - lo que realmente hace.
    """
    
    def print_document(self, doc: str) -> None:
        """Imprime documento."""
        logger.info(f"Simple printing: {doc}")


class AdvancedPrinter:
    """
    Impresora con escáner.
    
    ✅ Implementa Printable y Scannable.
    """
    
    def print_document(self, doc: str) -> None:
        """Imprime documento."""
        logger.info(f"Advanced printing: {doc}")
    
    def scan_document(self) -> str:
        """Escanea documento."""
        logger.info("Scanning with advanced scanner")
        return "high_quality_scan"


class AllInOnePrinter:
    """
    Impresora todo-en-uno.
    
    ✅ Implementa TODAS las interfaces porque realmente hace todo.
    """
    
    def print_document(self, doc: str) -> None:
        logger.info(f"All-in-one printing: {doc}")
    
    def scan_document(self) -> str:
        logger.info("Scanning...")
        return "scanned_doc"
    
    def fax_document(self, doc: str, number: str) -> None:
        logger.info(f"Faxing to {number}")
    
    def copy_document(self) -> None:
        content = self.scan_document()
        self.print_document(content)
        logger.info("Copy complete")
    
    def staple_document(self) -> None:
        logger.info("Stapling pages")
```

```python
# services.py
"""Servicios que dependen solo de interfaces específicas."""
import logging
from printer_interfaces import Printable, Scannable

logger = logging.getLogger(__name__)


class PrintService:
    """
    Servicio de impresión.
    
    ✅ Solo depende de Printable - no le importa si escanea.
    """
    
    def __init__(self, printer: Printable):
        self.printer = printer
    
    def print_report(self, report: str) -> None:
        """Imprime un reporte."""
        logger.info("Preparing report for printing")
        self.printer.print_document(report)


class ArchiveService:
    """
    Servicio de archivo.
    
    ✅ Solo depende de Scannable - no le importa si imprime.
    """
    
    def __init__(self, scanner: Scannable):
        self.scanner = scanner
    
    def archive_document(self) -> str:
        """Archiva documento escaneado."""
        logger.info("Archiving document")
        content = self.scanner.scan_document()
        # Guardar en archivo...
        return content


# Uso - cada servicio recibe solo lo que necesita
simple = SimplePrinter()
advanced = AdvancedPrinter()
all_in_one = AllInOnePrinter()

# ✅ PrintService acepta cualquiera que pueda imprimir
print_service = PrintService(simple)
print_service = PrintService(advanced)
print_service = PrintService(all_in_one)

# ✅ ArchiveService solo acepta los que pueden escanear
archive_service = ArchiveService(advanced)
archive_service = ArchiveService(all_in_one)
# archive_service = ArchiveService(simple)  # ❌ Type error!
```

---

## Cuándo Dividir Interfaces

| Señal | Acción |
|-------|--------|
| Métodos que lanzan `NotImplementedError` | Dividir interface |
| Métodos que retornan `None` o valores dummy | Dividir interface |
| Clientes que solo usan algunos métodos | Crear interface específica |
| Interface con más de 5-7 métodos | Evaluar segregación |

---

## Beneficios

1. **Bajo acoplamiento**: Clientes dependen solo de lo necesario
2. **Flexibilidad**: Fácil crear implementaciones parciales
3. **Claridad**: Interfaces describen comportamientos específicos
4. **Testabilidad**: Mocks más pequeños y simples

---

## Conceptos Relacionados

- [[03-Liskov Substitution Principle]] - Principio anterior
- [[05-Dependency Inversion Principle]] - Siguiente principio
- [[01-Single Responsibility Principle]] - Responsabilidad única
- [[Adapter Pattern]] - Adaptar interfaces incompatibles

---

*"Many client-specific interfaces are better than one general-purpose interface."*
