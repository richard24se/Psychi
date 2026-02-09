# Sistema Legal - Análisis de Contratos ⚖️

> Multi-agente para revisión de contratos y documentos legales.

---

## Overview del Sistema

![[Legal Assistant System.canvas]]

**Output:** Análisis de riesgos, compliance, y resumen ejecutivo para firma.

---

## Paso 1: Estructura

```
legal_assistant/
├── __init__.py
├── agent.py              # Coordinador
├── sub_agents/
│   ├── parser.py         # Extrae cláusulas
│   ├── risk.py           # Identifica riesgos
│   ├── compliance.py     # Verifica regulaciones
│   └── summarizer.py     # Resume para ejecutivos
├── tools/
│   ├── document.py       # Parsing de documentos
│   ├── legal_db.py       # Base de cláusulas estándar
│   └── regulations.py    # Regulaciones aplicables
└── models/
    └── schemas.py
```

---

## Paso 2: Modelos

```python
# models/schemas.py
"""Modelos para análisis legal."""
from pydantic import BaseModel, Field
from typing import Literal, Optional
from datetime import date


class Clause(BaseModel):
    """Cláusula del contrato."""
    id: str
    type: str  # payment, liability, termination, etc.
    text: str
    section: str
    is_standard: bool = True
    requires_review: bool = False


class RiskFlag(BaseModel):
    """Señal de riesgo identificada."""
    clause_id: str
    risk_type: str
    severity: Literal["low", "medium", "high", "critical"]
    description: str
    recommendation: str


class ComplianceCheck(BaseModel):
    """Resultado de verificación de compliance."""
    regulation: str
    jurisdiction: str
    compliant: bool
    issues: list[str]
    required_changes: list[str]


class ContractAnalysis(BaseModel):
    """Análisis completo del contrato."""
    document_id: str
    contract_type: str
    parties: list[str]
    effective_date: date
    expiration_date: Optional[date]
    total_clauses: int
    risk_flags: list[RiskFlag]
    compliance_status: Literal["compliant", "issues", "non_compliant"]
    recommendation: Literal["APPROVE", "REVIEW", "REJECT"]
    executive_summary: str
    key_terms: list[str]
    missing_clauses: list[str]
```

---

## Paso 3: Parser Agent

```python
# sub_agents/parser.py
"""Agente que parsea contratos."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def parse_contract(document_url: str) -> dict:
    """
    Parsea un contrato a cláusulas estructuradas.
    
    Args:
        document_url: URL o path del documento.
    
    Returns:
        dict: Contrato estructurado.
    """
    logger.info(f"Parseando contrato: {document_url}")
    
    # En producción: usar Document AI
    return {
        "document_id": "CONTRACT-001",
        "contract_type": "Service Agreement",
        "parties": ["Acme Corp", "Tech Solutions Inc"],
        "effective_date": "2024-01-01",
        "clauses": [
            {
                "id": "C1",
                "type": "payment",
                "section": "3.1",
                "text": "Payment shall be made within 30 days of invoice...",
                "is_standard": True
            },
            {
                "id": "C2",
                "type": "liability",
                "section": "5.2",
                "text": "Provider shall be liable for unlimited damages...",
                "is_standard": False,
                "requires_review": True
            },
            {
                "id": "C3",
                "type": "termination",
                "section": "8.1",
                "text": "Either party may terminate with 30 days notice...",
                "is_standard": True
            },
            {
                "id": "C4",
                "type": "confidentiality",
                "section": "6.1",
                "text": "All information shared shall remain confidential...",
                "is_standard": True
            }
        ]
    }


async def compare_to_standard(clause_text: str, clause_type: str) -> dict:
    """
    Compara cláusula con versiones estándar.
    
    Args:
        clause_text: Texto de la cláusula.
        clause_type: Tipo de cláusula.
    
    Returns:
        dict: Comparación con estándar.
    """
    logger.info(f"Comparando cláusula tipo: {clause_type}")
    
    return {
        "is_standard": "unlimited damages" not in clause_text.lower(),
        "deviations": ["Liability cap missing"] if "unlimited" in clause_text.lower() else [],
        "standard_text": "Provider liability shall be limited to the total contract value..."
    }


parse_contract_tool = FunctionTool(parse_contract)
compare_standard_tool = FunctionTool(compare_to_standard)

PARSER_INSTRUCTION = """
Eres un experto en parsing de contratos legales. Tu trabajo es:

1. PARSEAR el contrato usando parse_contract
2. IDENTIFICAR todas las cláusulas y su tipo
3. COMPARAR con estándares usando compare_to_standard
4. MARCAR cláusulas que requieren revisión

TIPOS de cláusulas a identificar:
- Payment terms
- Liability and indemnification
- Termination
- Confidentiality
- IP ownership
- Dispute resolution
- Warranties
- Force majeure

Responde con estructura del contrato y cláusulas marcadas.
"""

parser_agent = Agent(
    name="contract_parser",
    model="gemini-2.0-flash",
    description="Parsea y estructura contratos",
    instruction=PARSER_INSTRUCTION,
    tools=[parse_contract_tool, compare_standard_tool]
)
```

---

## Paso 4: Risk Agent

```python
# sub_agents/risk.py
"""Agente de análisis de riesgos legales."""
from google.adk.agents import Agent
import logging

logger = logging.getLogger(__name__)

RISK_INSTRUCTION = """
Eres un abogado especialista en riesgos contractuales. Tu trabajo es:

1. ANALIZAR cada cláusula por riesgos potenciales
2. CLASIFICAR severidad de riesgos
3. RECOMENDAR cambios o mitigaciones

RIESGOS COMUNES a buscar:
- Liability ilimitada → CRITICAL
- Penalidades desproporcionadas → HIGH
- Terms de pago muy largos → MEDIUM
- Cláusulas de exclusividad → HIGH
- IP assignment sin compensación → CRITICAL
- Terminación unilateral sin causa → HIGH
- Jurisdicción desfavorable → MEDIUM
- Ausencia de cap de daños → HIGH

Para cada riesgo identificado:
{
    "clause_id": "C2",
    "risk_type": "unlimited_liability",
    "severity": "critical",
    "description": "La cláusula expone a la empresa a responsabilidad ilimitada",
    "recommendation": "Agregar cap de responsabilidad al valor del contrato"
}
"""

risk_agent = Agent(
    name="risk_analyst",
    model="gemini-2.0-flash",
    description="Analiza riesgos en contratos",
    instruction=RISK_INSTRUCTION,
    tools=[]
)
```

---

## Paso 5: Compliance Agent

```python
# sub_agents/compliance.py
"""Agente de verificación de compliance."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def check_regulation(
    contract_type: str,
    jurisdiction: str,
    clauses: list
) -> dict:
    """
    Verifica compliance con regulaciones.
    
    Args:
        contract_type: Tipo de contrato.
        jurisdiction: Jurisdicción aplicable.
        clauses: Lista de cláusulas.
    
    Returns:
        dict: Estado de compliance.
    """
    logger.info(f"Verificando compliance: {contract_type} en {jurisdiction}")
    
    # Simulación de verificación
    return {
        "gdpr": {
            "applicable": True,
            "compliant": True,
            "issues": []
        },
        "data_protection": {
            "applicable": True,
            "compliant": False,
            "issues": ["Falta cláusula de Data Processing Agreement"]
        }
    }


check_regulation_tool = FunctionTool(check_regulation)

COMPLIANCE_INSTRUCTION = """
Eres un especialista en compliance legal. Tu trabajo es:

1. DETERMINAR regulaciones aplicables según jurisdicción
2. VERIFICAR compliance con cada regulación
3. IDENTIFICAR cláusulas faltantes requeridas por ley

REGULACIONES a verificar:
- GDPR (EU data protection)
- CCPA (California privacy)
- SOX (financial reporting)
- HIPAA (healthcare data)
- PCI-DSS (payment cards)
- Export controls
- Anti-corruption (FCPA, UK Bribery Act)

Para cada regulación:
{
    "regulation": "GDPR",
    "applicable": true,
    "compliant": false,
    "issues": ["Missing DPA", "No data breach notification clause"],
    "required_changes": ["Add Article 28 DPA as Annex"]
}
"""

compliance_agent = Agent(
    name="compliance_agent",
    model="gemini-2.0-flash",
    description="Verifica compliance regulatorio",
    instruction=COMPLIANCE_INSTRUCTION,
    tools=[check_regulation_tool]
)
```

---

## Paso 6: Summarizer Agent

```python
# sub_agents/summarizer.py
"""Agente que genera resúmenes ejecutivos."""
from google.adk.agents import Agent
import logging

logger = logging.getLogger(__name__)

SUMMARIZER_INSTRUCTION = """
Eres un abogado senior que prepara resúmenes para ejecutivos. Tu trabajo es:

1. SINTETIZAR el análisis de riesgos y compliance
2. GENERAR resumen ejecutivo claro y conciso
3. RECOMENDAR acción: APPROVE, REVIEW, REJECT

Tu resumen debe incluir:

# Resumen Ejecutivo

**Contrato:** [tipo] entre [partes]
**Fecha:** [efectiva] - [expiración]
**Valor:** [si aplica]

## Recomendación: [APPROVE/REVIEW/REJECT]

## Puntos Clave
- Punto 1
- Punto 2

## Riesgos Identificados
| Riesgo | Severidad | Recomendación |
|--------|-----------|---------------|
| ... | ... | ... |

## Compliance
- ✅ GDPR: Compliant
- ⚠️ Data Protection: Requiere DPA

## Próximos Pasos
1. [Acción requerida]
2. [Acción requerida]
"""

summarizer_agent = Agent(
    name="summarizer",
    model="gemini-2.0-flash",
    description="Genera resúmenes ejecutivos de contratos",
    instruction=SUMMARIZER_INSTRUCTION,
    tools=[]
)
```

---

## Paso 7: Orquestador

```python
# agent.py
"""Orquestador del asistente legal."""
from google.adk.agents import Agent, SequentialAgent, ParallelAgent
from sub_agents.parser import parser_agent
from sub_agents.risk import risk_agent
from sub_agents.compliance import compliance_agent
from sub_agents.summarizer import summarizer_agent
import logging

logger = logging.getLogger(__name__)

# Análisis en paralelo después del parsing
parallel_analysis = ParallelAgent(
    name="legal_analysis",
    sub_agents=[risk_agent, compliance_agent],
    description="Análisis de riesgo y compliance en paralelo"
)

# Pipeline completo
legal_pipeline = SequentialAgent(
    name="legal_pipeline",
    sub_agents=[parser_agent, parallel_analysis, summarizer_agent],
    description="Pipeline completo de análisis legal"
)

COORDINATOR_INSTRUCTION = """
Eres el coordinador del equipo legal. Recibes contratos y:

1. DELEGA el parsing al parser_agent
2. COORDINA análisis paralelo de riesgos y compliance
3. GENERA resumen ejecutivo final

Tu respuesta final debe ser un informe completo y accionable
para que el equipo legal tome una decisión de firma.
"""

legal_assistant = Agent(
    name="legal_assistant",
    model="gemini-2.0-flash",
    description="Asistente de análisis de contratos",
    instruction=COORDINATOR_INSTRUCTION,
    sub_agents=[legal_pipeline]
)
```

---

## Ejemplo

```python
async def analyze_contract(document_url: str) -> str:
    """Analiza un contrato."""
    runner = Runner(agent=legal_assistant, ...)
    
    result = await runner.run(
        prompt=f"""
Analiza este contrato y dame tu recomendación:
Documento: {document_url}

Incluye:
- Resumen ejecutivo
- Riesgos identificados
- Estado de compliance
- Recomendación final
"""
    )
    
    return result
```

---

## Conceptos Relacionados

- [[04_financial_analysis]] - Caso anterior
- [[01_fraud_detection]] - Multi-agent patterns
- [[03_custom_agents]] - Custom agents
- [[Guide ADK]] - Índice

---

*"Review contracts in minutes, not days."*
