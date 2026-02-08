# 02 - Testing de Grafos

## Tests Efectivos para LangGraph

Testing es crucial para agentes confiables.

## Código Completo y Ejecutable

```python
"""
Testing de Grafos LangGraph
===========================
Patrones de testing para agentes.

Ejecutar con: python -m pytest test_graphs.py -v
"""

from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, START, END
import operator
import pytest


# === SISTEMA BAJO TEST ===

class CalculatorState(TypedDict):
    expression: str
    result: float | None
    error: str | None
    steps: Annotated[list[str], operator.add]


def parse_expression(state: CalculatorState) -> dict:
    """Parsea la expresión."""
    try:
        # Solo permitir caracteres seguros
        expr = state["expression"]
        if not all(c in "0123456789+-*/(). " for c in expr):
            raise ValueError("Caracteres inválidos")
        return {"steps": [f"Parseado: {expr}"]}
    except Exception as e:
        return {"error": str(e), "steps": ["Error en parsing"]}


def calculate(state: CalculatorState) -> dict:
    """Realiza el cálculo."""
    if state.get("error"):
        return {}
    
    try:
        result = eval(state["expression"])  # ⚠️ Solo para demo
        return {
            "result": float(result),
            "steps": [f"Calculado: {result}"]
        }
    except Exception as e:
        return {"error": str(e), "steps": ["Error en cálculo"]}


def build_calculator():
    graph = StateGraph(CalculatorState)
    graph.add_node("parse", parse_expression)
    graph.add_node("calculate", calculate)
    graph.add_edge(START, "parse")
    graph.add_edge("parse", "calculate")
    graph.add_edge("calculate", END)
    return graph.compile()


# === TESTS ===

class TestCalculatorGraph:
    """Tests para el grafo calculadora."""
    
    @pytest.fixture
    def calculator(self):
        """Fixture que crea el grafo."""
        return build_calculator()
    
    def test_simple_addition(self, calculator):
        """Test: suma simple."""
        result = calculator.invoke({
            "expression": "2 + 2",
            "result": None,
            "error": None,
            "steps": []
        })
        
        assert result["result"] == 4.0
        assert result["error"] is None
        assert len(result["steps"]) == 2
    
    def test_complex_expression(self, calculator):
        """Test: expresión compleja."""
        result = calculator.invoke({
            "expression": "(10 + 5) * 2",
            "result": None,
            "error": None,
            "steps": []
        })
        
        assert result["result"] == 30.0
    
    def test_invalid_characters(self, calculator):
        """Test: caracteres inválidos."""
        result = calculator.invoke({
            "expression": "2 + x",
            "result": None,
            "error": None,
            "steps": []
        })
        
        assert result["error"] == "Caracteres inválidos"
        assert result["result"] is None
    
    def test_division_by_zero(self, calculator):
        """Test: división por cero."""
        result = calculator.invoke({
            "expression": "10 / 0",
            "result": None,
            "error": None,
            "steps": []
        })
        
        assert "error" in result
        assert result["result"] is None


# === TEST DE NODOS INDIVIDUALES ===

class TestIndividualNodes:
    """Tests para nodos específicos."""
    
    def test_parse_valid_expression(self):
        """Test: parsing válido."""
        state = {
            "expression": "5 + 5",
            "result": None,
            "error": None,
            "steps": []
        }
        result = parse_expression(state)
        
        assert "Parseado" in result["steps"][0]
        assert "error" not in result or result.get("error") is None
    
    def test_calculate_with_error_state(self):
        """Test: calculate no procesa si hay error."""
        state = {
            "expression": "invalid",
            "result": None,
            "error": "Error previo",
            "steps": []
        }
        result = calculate(state)
        
        assert result == {}  # No hace nada


# === TEST DE FLUJO COMPLETO ===

class TestEndToEnd:
    """Tests end-to-end."""
    
    def test_full_flow_success(self):
        """Test: flujo completo exitoso."""
        calc = build_calculator()
        
        test_cases = [
            ("1 + 1", 2.0),
            ("10 - 5", 5.0),
            ("3 * 4", 12.0),
            ("20 / 4", 5.0),
        ]
        
        for expr, expected in test_cases:
            result = calc.invoke({
                "expression": expr,
                "result": None,
                "error": None,
                "steps": []
            })
            
            assert result["result"] == expected, f"Failed for {expr}"


# === EJECUTAR TESTS MANUALMENTE ===

if __name__ == "__main__":
    print("=== Ejecutando Tests Manualmente ===\n")
    
    calc = build_calculator()
    
    # Test básico
    result = calc.invoke({
        "expression": "2 + 2",
        "result": None,
        "error": None,
        "steps": []
    })
    
    print(f"Test 2+2: {'✅ PASS' if result['result'] == 4.0 else '❌ FAIL'}")
    
    # Test error
    result = calc.invoke({
        "expression": "2 + x",
        "result": None,
        "error": None,
        "steps": []
    })
    
    print(f"Test invalid: {'✅ PASS' if result['error'] else '❌ FAIL'}")
    
    print("\nPara tests completos ejecuta: pytest -v")
```

## Patrones de Testing

### 1. Unit Tests (Nodos)
Testea nodos individuales como funciones.

### 2. Integration Tests (Grafo)
Testea el flujo completo del grafo.

### 3. Snapshot Tests
Compara outputs contra snapshots guardados.

---

[← Anterior](01_api_fastapi.md) | [Siguiente: 03 - Logging →](03_logging.md)
