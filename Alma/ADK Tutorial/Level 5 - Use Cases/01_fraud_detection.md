# Sistema de Detección de Fraudes Bancarios 🏦

> Multi-agente para análisis de transacciones en tiempo real.

---

## Overview del Sistema

![[Fraud Detection System.canvas]]

**Output:** `{ decision: APPROVE|REVIEW|BLOCK, risk_score, explanation }`

---

## Paso 1: Estructura del Proyecto

```
fraud_detection/
├── __init__.py
├── agent.py           # Agente principal
├── sub_agents/
│   ├── __init__.py
│   ├── analyzer.py    # Analiza transacción
│   ├── pattern.py     # Busca patrones
│   ├── risk.py        # Calcula score
│   └── explainer.py   # Explica decisión
├── tools/
│   ├── __init__.py
│   ├── transaction_tools.py
│   ├── customer_tools.py
│   └── history_tools.py
├── models/
│   ├── __init__.py
│   └── schemas.py
└── tests/
    └── test_fraud.py
```

---

## Paso 2: Modelos de Datos

```python
# models/schemas.py
"""Modelos de datos para el sistema de fraude."""
from pydantic import BaseModel, Field
from typing import Literal, Optional
from datetime import datetime
from enum import Enum


class TransactionType(str, Enum):
    """Tipos de transacción."""
    PURCHASE = "purchase"
    TRANSFER = "transfer"
    WITHDRAWAL = "withdrawal"
    PAYMENT = "payment"


class Transaction(BaseModel):
    """Transacción bancaria a analizar."""
    id: str = Field(description="ID único de transacción")
    customer_id: str = Field(description="ID del cliente")
    amount: float = Field(description="Monto de la transacción")
    currency: str = Field(default="USD")
    merchant: Optional[str] = Field(None, description="Comercio")
    merchant_category: Optional[str] = Field(None, description="Categoría MCC")
    location: Optional[str] = Field(None, description="Ciudad, País")
    timestamp: datetime = Field(default_factory=datetime.now)
    transaction_type: TransactionType = Field(default=TransactionType.PURCHASE)
    device_id: Optional[str] = Field(None, description="ID del dispositivo")
    ip_address: Optional[str] = Field(None, description="IP de origen")


class CustomerProfile(BaseModel):
    """Perfil del cliente para análisis."""
    customer_id: str
    name: str
    average_transaction: float
    max_transaction: float
    usual_locations: list[str]
    usual_merchants: list[str]
    account_age_days: int
    risk_level: Literal["low", "medium", "high"]
    previous_fraud_flags: int = 0


class FraudSignal(BaseModel):
    """Señal de fraude detectada."""
    signal_type: str
    severity: Literal["low", "medium", "high", "critical"]
    description: str
    confidence: float = Field(ge=0, le=1)


class FraudAnalysisResult(BaseModel):
    """Resultado del análisis de fraude."""
    transaction_id: str
    decision: Literal["APPROVE", "REVIEW", "BLOCK"]
    risk_score: float = Field(ge=0, le=100)
    signals: list[FraudSignal]
    explanation: str
    recommended_action: str
    processing_time_ms: int
```

---

## Paso 3: Tools para Obtener Datos

```python
# tools/transaction_tools.py
"""Herramientas para consultar datos de transacciones."""
from google.adk.tools import FunctionTool
from datetime import datetime, timedelta
import logging

logger = logging.getLogger(__name__)


async def get_customer_profile(customer_id: str) -> dict:
    """
    Obtiene el perfil del cliente.
    
    Args:
        customer_id: ID único del cliente.
    
    Returns:
        dict: Perfil con historial y comportamiento usual.
    """
    logger.info(f"Obteniendo perfil de cliente: {customer_id}")
    
    # En producción: consultar base de datos
    # Simulación para ejemplo
    profiles = {
        "C001": {
            "customer_id": "C001",
            "name": "Juan García",
            "average_transaction": 150.00,
            "max_transaction": 2000.00,
            "usual_locations": ["Madrid, ES", "Barcelona, ES"],
            "usual_merchants": ["Amazon", "Carrefour", "Zara"],
            "account_age_days": 1825,  # 5 años
            "risk_level": "low",
            "previous_fraud_flags": 0
        },
        "C002": {
            "customer_id": "C002",
            "name": "María López",
            "average_transaction": 500.00,
            "max_transaction": 5000.00,
            "usual_locations": ["NYC, US", "Miami, US"],
            "usual_merchants": ["Apple", "Best Buy"],
            "account_age_days": 90,  # 3 meses
            "risk_level": "medium",
            "previous_fraud_flags": 1
        }
    }
    
    profile = profiles.get(customer_id, {
        "customer_id": customer_id,
        "name": "Unknown",
        "average_transaction": 100.00,
        "max_transaction": 500.00,
        "usual_locations": [],
        "usual_merchants": [],
        "account_age_days": 0,
        "risk_level": "high",
        "previous_fraud_flags": 0
    })
    
    return profile


async def get_recent_transactions(customer_id: str, hours: int = 24) -> list:
    """
    Obtiene transacciones recientes del cliente.
    
    Args:
        customer_id: ID del cliente.
        hours: Ventana de tiempo en horas.
    
    Returns:
        list: Lista de transacciones recientes.
    """
    logger.info(f"Obteniendo transacciones recientes: {customer_id} ({hours}h)")
    
    # Simulación
    return [
        {
            "id": "TRX001",
            "amount": 50.00,
            "merchant": "Starbucks",
            "location": "Madrid, ES",
            "timestamp": (datetime.now() - timedelta(hours=2)).isoformat()
        },
        {
            "id": "TRX002",
            "amount": 120.00,
            "merchant": "El Corte Inglés",
            "location": "Madrid, ES",
            "timestamp": (datetime.now() - timedelta(hours=5)).isoformat()
        }
    ]


async def check_known_fraud_patterns(
    amount: float,
    merchant: str,
    location: str,
    device_id: str
) -> list:
    """
    Verifica contra patrones de fraude conocidos.
    
    Args:
        amount: Monto de la transacción.
        merchant: Nombre del comercio.
        location: Ubicación.
        device_id: ID del dispositivo.
    
    Returns:
        list: Patrones de fraude detectados.
    """
    logger.info(f"Verificando patrones de fraude: {merchant}, {location}")
    
    patterns_found = []
    
    # Reglas de ejemplo
    if amount > 5000:
        patterns_found.append({
            "pattern": "high_amount",
            "description": "Transacción de alto valor",
            "severity": "medium"
        })
    
    # Comercios en lista negra
    blacklisted = ["SuspiciousCasino.com", "PhishingMerchant"]
    if merchant in blacklisted:
        patterns_found.append({
            "pattern": "blacklisted_merchant",
            "description": f"Comercio en lista negra: {merchant}",
            "severity": "critical"
        })
    
    # Ubicaciones de alto riesgo
    high_risk_locations = ["Lagos, NG", "Unknown"]
    if location in high_risk_locations:
        patterns_found.append({
            "pattern": "high_risk_location",
            "description": f"Ubicación de alto riesgo: {location}",
            "severity": "high"
        })
    
    return patterns_found


async def get_device_trust_score(device_id: str) -> dict:
    """
    Obtiene el score de confianza del dispositivo.
    
    Args:
        device_id: ID único del dispositivo.
    
    Returns:
        dict: Score y metadata del dispositivo.
    """
    logger.info(f"Verificando dispositivo: {device_id}")
    
    # Simulación
    known_devices = {
        "DEV001": {"trust_score": 95, "known": True, "last_seen": "2024-01-15"},
        "DEV002": {"trust_score": 80, "known": True, "last_seen": "2024-01-10"},
    }
    
    return known_devices.get(device_id, {
        "trust_score": 30,
        "known": False,
        "last_seen": None
    })


# Crear FunctionTools para ADK
get_customer_profile_tool = FunctionTool(get_customer_profile)
get_recent_transactions_tool = FunctionTool(get_recent_transactions)
check_fraud_patterns_tool = FunctionTool(check_known_fraud_patterns)
get_device_trust_tool = FunctionTool(get_device_trust_score)
```

---

## Paso 4: Sub-Agentes Especializados

### 4.1 Analyzer Agent

```python
# sub_agents/analyzer.py
"""Agente que analiza la transacción inicial."""
from google.adk.agents import Agent
from tools.transaction_tools import (
    get_customer_profile_tool,
    get_recent_transactions_tool
)
import logging

logger = logging.getLogger(__name__)

ANALYZER_INSTRUCTION = """
Eres un analista de transacciones bancarias. Tu trabajo es:

1. OBTENER el perfil del cliente usando get_customer_profile
2. OBTENER transacciones recientes usando get_recent_transactions
3. ANALIZAR si la transacción actual es consistente con el comportamiento del cliente

DEBES verificar:
- ¿El monto es inusual para este cliente?
- ¿La ubicación es usual?
- ¿El comercio es conocido?
- ¿Hay muchas transacciones en poco tiempo?

Responde con un JSON:
{
    "amount_analysis": "normal|unusual|suspicious",
    "location_analysis": "known|new|suspicious", 
    "velocity_analysis": "normal|elevated|suspicious",
    "initial_risk": "low|medium|high",
    "notes": "explicación breve"
}
"""

analyzer_agent = Agent(
    name="transaction_analyzer",
    model="gemini-2.0-flash",
    description="Analiza transacciones contra el perfil del cliente",
    instruction=ANALYZER_INSTRUCTION,
    tools=[get_customer_profile_tool, get_recent_transactions_tool]
)
```

### 4.2 Pattern Agent

```python
# sub_agents/pattern.py
"""Agente que detecta patrones de fraude conocidos."""
from google.adk.agents import Agent
from tools.transaction_tools import check_fraud_patterns_tool, get_device_trust_tool
import logging

logger = logging.getLogger(__name__)

PATTERN_INSTRUCTION = """
Eres un detector de patrones de fraude. Tu trabajo es:

1. VERIFICAR la transacción contra patrones conocidos usando check_known_fraud_patterns
2. VERIFICAR el dispositivo usando get_device_trust_score
3. IDENTIFICAR señales de alerta (red flags)

Conoces estos patrones de fraude:
- Card testing: muchas transacciones pequeñas seguidas
- Account takeover: cambio de dispositivo + transacción alta
- Velocity abuse: demasiadas transacciones en poco tiempo
- Geographic impossible: transacciones en 2 países en minutos
- Merchant fraud: comercios en lista negra

Responde con JSON:
{
    "patterns_detected": ["pattern1", "pattern2"],
    "device_trust": "trusted|unknown|suspicious",
    "fraud_signals": [
        {"type": "...", "severity": "low|medium|high|critical", "confidence": 0.8}
    ],
    "pattern_risk": "none|low|medium|high|critical"
}
"""

pattern_agent = Agent(
    name="pattern_detector",
    model="gemini-2.0-flash",
    description="Detecta patrones de fraude conocidos",
    instruction=PATTERN_INSTRUCTION,
    tools=[check_fraud_patterns_tool, get_device_trust_tool]
)
```

### 4.3 Risk Agent

```python
# sub_agents/risk.py
"""Agente que calcula el score de riesgo final."""
from google.adk.agents import Agent
import logging

logger = logging.getLogger(__name__)

RISK_INSTRUCTION = """
Eres un calculador de riesgo de fraude. Tu trabajo es:

RECIBIR los análisis del analyzer_agent y pattern_agent, y:
1. CALCULAR un risk_score de 0 a 100
2. DECIDIR: APPROVE (0-30), REVIEW (31-70), BLOCK (71-100)

Fórmula de scoring:
- Base score según perfil de cliente: low=10, medium=25, high=40
- +20 si monto es inusual
- +30 si ubicación nueva
- +25 por cada patrón de fraude detectado
- -15 si dispositivo es conocido
- +50 si hay señales críticas

Responde con JSON:
{
    "risk_score": 0-100,
    "decision": "APPROVE|REVIEW|BLOCK",
    "score_breakdown": {
        "base": 10,
        "amount_factor": 0,
        "location_factor": 0,
        "pattern_factor": 0,
        "device_factor": 0,
        "critical_factor": 0
    },
    "confidence": 0.0-1.0
}
"""

risk_agent = Agent(
    name="risk_calculator",
    model="gemini-2.0-flash",
    description="Calcula score de riesgo y toma decisión",
    instruction=RISK_INSTRUCTION,
    tools=[]  # Solo razona, no necesita tools
)
```

### 4.4 Explainer Agent

```python
# sub_agents/explainer.py
"""Agente que genera explicaciones para humanos."""
from google.adk.agents import Agent
import logging

logger = logging.getLogger(__name__)

EXPLAINER_INSTRUCTION = """
Eres un comunicador que explica decisiones de fraude. Tu trabajo es:

Dada la decisión y los análisis, generar:
1. Una EXPLICACIÓN clara para el analista de fraude
2. Una EXPLICACIÓN simple para el cliente (si se rechaza)
3. ACCIONES RECOMENDADAS

La explicación para el analista debe incluir:
- Por qué se tomó la decisión
- Qué señales fueron determinantes
- Nivel de confianza en la decisión

Responde con JSON:
{
    "analyst_explanation": "Explicación técnica detallada...",
    "customer_explanation": "Explicación simple y amigable...",
    "recommended_actions": [
        "Verificar identidad por SMS",
        "Contactar al cliente"
    ],
    "escalation_needed": true|false
}
"""

explainer_agent = Agent(
    name="decision_explainer",
    model="gemini-2.0-flash",
    description="Explica decisiones de fraude de forma clara",
    instruction=EXPLAINER_INSTRUCTION,
    tools=[]
)
```

---

## Paso 5: Orquestador Principal

```python
# agent.py
"""Agente principal que orquesta el sistema de detección de fraudes."""
from google.adk.agents import Agent, SequentialAgent, ParallelAgent
from sub_agents.analyzer import analyzer_agent
from sub_agents.pattern import pattern_agent
from sub_agents.risk import risk_agent
from sub_agents.explainer import explainer_agent
import logging

logger = logging.getLogger(__name__)

COORDINATOR_INSTRUCTION = """
Eres el coordinador del sistema de detección de fraudes bancarios.

Cuando recibas una transacción para analizar:

1. EXTRAE los datos de la transacción del mensaje del usuario
2. DELEGA análisis a analyzer_agent y pattern_agent en PARALELO
3. ENVÍA los resultados a risk_agent para calcular score
4. ENVÍA la decisión a explainer_agent para generar explicación

FORMATO DE TRANSACCIÓN esperado:
{
    "transaction_id": "TRX123",
    "customer_id": "C001",
    "amount": 1500.00,
    "merchant": "Amazon",
    "location": "Madrid, ES",
    "device_id": "DEV001"
}

Tu respuesta FINAL debe ser estructurada:
{
    "transaction_id": "...",
    "decision": "APPROVE|REVIEW|BLOCK",
    "risk_score": 0-100,
    "explanation": "...",
    "processing_time_ms": 250
}
"""

# Agentes de análisis en paralelo
parallel_analysis = ParallelAgent(
    name="parallel_analysis",
    sub_agents=[analyzer_agent, pattern_agent],
    description="Ejecuta análisis de perfil y patrones en paralelo"
)

# Pipeline completo
fraud_detection_pipeline = SequentialAgent(
    name="fraud_detection_pipeline",
    sub_agents=[
        parallel_analysis,  # Análisis paralelo
        risk_agent,         # Cálculo de riesgo
        explainer_agent     # Explicación
    ],
    description="Pipeline completo de detección de fraudes"
)

# Agente coordinador principal
fraud_detection_agent = Agent(
    name="fraud_detection_coordinator",
    model="gemini-2.0-flash",
    description="Sistema de detección de fraudes bancarios en tiempo real",
    instruction=COORDINATOR_INSTRUCTION,
    sub_agents=[fraud_detection_pipeline]
)
```

---

## Paso 6: Ejecutar el Sistema

```python
# main.py
"""Script principal para ejecutar el sistema."""
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from agent import fraud_detection_agent
import asyncio
import json
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


async def analyze_transaction(transaction: dict) -> dict:
    """
    Analiza una transacción.
    
    Args:
        transaction: Datos de la transacción.
    
    Returns:
        dict: Resultado del análisis.
    """
    session_service = InMemorySessionService()
    runner = Runner(
        agent=fraud_detection_agent,
        app_name="fraud_detection",
        session_service=session_service
    )
    
    # Crear sesión
    session = await session_service.create_session(
        app_name="fraud_detection",
        user_id="fraud_system"
    )
    
    # Enviar transacción para análisis
    prompt = f"""
Analiza esta transacción por posible fraude:

{json.dumps(transaction, indent=2)}

Ejecuta el análisis completo y dame la decisión.
"""
    
    result = None
    async for event in runner.run(
        user_id="fraud_system",
        session_id=session.id,
        new_message=prompt
    ):
        if event.is_final_response():
            result = event.content
    
    return result


async def main():
    """Ejemplo de uso."""
    # Transacción normal
    normal_transaction = {
        "transaction_id": "TRX001",
        "customer_id": "C001",
        "amount": 150.00,
        "merchant": "Amazon",
        "location": "Madrid, ES",
        "device_id": "DEV001"
    }
    
    logger.info("Analizando transacción normal...")
    result = await analyze_transaction(normal_transaction)
    print(f"\nResultado: {result}\n")
    
    # Transacción sospechosa
    suspicious_transaction = {
        "transaction_id": "TRX002",
        "customer_id": "C001",
        "amount": 5000.00,  # Alto para este cliente
        "merchant": "Casino Online",
        "location": "Lagos, NG",  # Nueva ubicación
        "device_id": "UNKNOWN001"  # Dispositivo desconocido
    }
    
    logger.info("Analizando transacción sospechosa...")
    result = await analyze_transaction(suspicious_transaction)
    print(f"\nResultado: {result}\n")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Paso 7: Tests

```python
# tests/test_fraud.py
"""Tests para el sistema de detección de fraudes."""
import pytest
from models.schemas import Transaction, TransactionType
from tools.transaction_tools import (
    get_customer_profile,
    get_recent_transactions,
    check_known_fraud_patterns
)


class TestTransactionTools:
    """Tests para las herramientas de transacciones."""
    
    @pytest.mark.asyncio
    async def test_get_customer_profile_known(self):
        """Test perfil de cliente conocido."""
        profile = await get_customer_profile("C001")
        
        assert profile["customer_id"] == "C001"
        assert profile["risk_level"] == "low"
        assert len(profile["usual_locations"]) > 0
    
    @pytest.mark.asyncio
    async def test_get_customer_profile_unknown(self):
        """Test perfil de cliente desconocido."""
        profile = await get_customer_profile("UNKNOWN")
        
        assert profile["risk_level"] == "high"
        assert profile["account_age_days"] == 0
    
    @pytest.mark.asyncio
    async def test_fraud_patterns_clean(self):
        """Test transacción sin patrones de fraude."""
        patterns = await check_known_fraud_patterns(
            amount=100.00,
            merchant="Amazon",
            location="Madrid, ES",
            device_id="DEV001"
        )
        
        assert len(patterns) == 0
    
    @pytest.mark.asyncio
    async def test_fraud_patterns_high_amount(self):
        """Test detección de monto alto."""
        patterns = await check_known_fraud_patterns(
            amount=10000.00,
            merchant="Amazon",
            location="Madrid, ES",
            device_id="DEV001"
        )
        
        assert len(patterns) >= 1
        assert any(p["pattern"] == "high_amount" for p in patterns)


class TestSchemas:
    """Tests para los modelos de datos."""
    
    def test_transaction_valid(self):
        """Test creación de transacción válida."""
        tx = Transaction(
            id="TRX001",
            customer_id="C001",
            amount=100.00,
            merchant="Amazon",
            location="Madrid, ES"
        )
        
        assert tx.id == "TRX001"
        assert tx.transaction_type == TransactionType.PURCHASE
    
    def test_transaction_negative_amount(self):
        """Test que monto negativo falla."""
        # Agregar validación en schema si es necesario
        pass
```

---

## Métricas y Monitoreo

```python
# monitoring.py
"""Métricas del sistema de fraude."""
from prometheus_client import Counter, Histogram, Gauge


# Métricas
FRAUD_DECISIONS = Counter(
    "fraud_decisions_total",
    "Total de decisiones de fraude",
    ["decision"]  # APPROVE, REVIEW, BLOCK
)

FRAUD_PROCESSING_TIME = Histogram(
    "fraud_processing_seconds",
    "Tiempo de procesamiento de fraude",
    buckets=[0.1, 0.25, 0.5, 1.0, 2.5, 5.0]
)

RISK_SCORE_DISTRIBUTION = Histogram(
    "fraud_risk_score",
    "Distribución de risk scores",
    buckets=[10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
)

ACTIVE_FRAUD_REVIEWS = Gauge(
    "fraud_reviews_active",
    "Transacciones en revisión manual activa"
)
```

---

## Conceptos Relacionados

- [[02_customer_service]] - Siguiente caso de uso
- [[01_multi_agent_systems]] - Multi-agent patterns
- [[04_security]] - Security best practices
- [[Guide ADK]] - Índice del tutorial

---

*"Protect customers by detecting fraud in milliseconds."*
