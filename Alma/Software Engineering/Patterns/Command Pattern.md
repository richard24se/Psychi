# Command Pattern 📋

> Encapsular solicitudes como objetos.

---

## Estructura

```
┌─────────────────────────────────────────────────────────────────┐
│                     Command Pattern                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Client ─→ Invoker ─→ Command ─→ Receiver                       │
│              │         execute()    do_action()                 │
│              │         undo()                                   │
│           [history]                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Implementación

```python
from abc import ABC, abstractmethod
from typing import List


class Command(ABC):
    @abstractmethod
    def execute(self) -> None: ...
    
    @abstractmethod
    def undo(self) -> None: ...


class TextEditor:
    """Receiver."""
    
    def __init__(self):
        self.text = ""
    
    def insert(self, text: str):
        self.text += text
    
    def delete(self, n: int):
        self.text = self.text[:-n] if n <= len(self.text) else ""


class InsertCommand(Command):
    def __init__(self, editor: TextEditor, text: str):
        self.editor = editor
        self.text = text
    
    def execute(self):
        self.editor.insert(self.text)
    
    def undo(self):
        self.editor.delete(len(self.text))


class CommandHistory:
    """Invoker con historial."""
    
    def __init__(self):
        self.history: List[Command] = []
    
    def execute(self, command: Command):
        command.execute()
        self.history.append(command)
    
    def undo(self):
        if self.history:
            command = self.history.pop()
            command.undo()


# Uso
editor = TextEditor()
history = CommandHistory()

history.execute(InsertCommand(editor, "Hello "))
history.execute(InsertCommand(editor, "World"))
print(editor.text)  # "Hello World"

history.undo()
print(editor.text)  # "Hello "
```

---

## Conceptos Relacionados

- [[Strategy Pattern]] - Comportamiento
- [[Observer Pattern]] - Eventos
- [[Event Sourcing]] - Historial
- [[Software Engineering]] - Índice

---

*"Actions as first-class objects."*
