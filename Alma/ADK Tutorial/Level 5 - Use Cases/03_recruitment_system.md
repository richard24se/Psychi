# Sistema de Reclutamiento Inteligente 👥

> Screening automático de candidatos con IA.

---

## Overview del Sistema

![[Recruitment System.canvas]]

**Output:** Shortlist de candidatos + scheduling automático de entrevistas.

---

## Paso 1: Estructura del Proyecto

```
recruitment/
├── __init__.py
├── agent.py              # Coordinador
├── sub_agents/
│   ├── parser.py         # Extrae datos de CV
│   ├── matcher.py        # Match con requisitos
│   ├── scorer.py         # Ranking de candidatos
│   └── scheduler.py      # Agenda entrevistas
├── tools/
│   ├── cv_parser.py      # Parseo de documentos
│   ├── job_tools.py      # Requisitos del puesto
│   └── calendar_tools.py # Integración calendario
└── models/
    └── schemas.py
```

---

## Paso 2: Modelos

```python
# models/schemas.py
"""Modelos para el sistema de reclutamiento."""
from pydantic import BaseModel, Field
from typing import Literal, Optional
from datetime import datetime


class Candidate(BaseModel):
    """Datos estructurados del candidato."""
    id: str
    name: str
    email: str
    phone: Optional[str] = None
    location: str
    years_experience: int
    skills: list[str]
    education: list[dict]
    work_history: list[dict]
    languages: list[str]
    linkedin_url: Optional[str] = None


class JobRequirements(BaseModel):
    """Requisitos del puesto."""
    job_id: str
    title: str
    department: str
    required_skills: list[str]
    preferred_skills: list[str]
    min_experience: int
    education_level: str
    location: str
    remote_ok: bool = False
    salary_range: tuple[int, int]


class MatchResult(BaseModel):
    """Resultado del matching."""
    candidate_id: str
    job_id: str
    overall_score: float = Field(ge=0, le=100)
    skill_match: float = Field(ge=0, le=100)
    experience_match: float = Field(ge=0, le=100)
    education_match: float = Field(ge=0, le=100)
    missing_skills: list[str]
    strengths: list[str]
    recommendation: Literal["strong_yes", "yes", "maybe", "no"]
```

---

## Paso 3: Parser Agent

```python
# sub_agents/parser.py
"""Agente que parsea CVs."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def parse_cv_document(document_url: str) -> dict:
    """
    Parsea un CV de PDF/DOCX a datos estructurados.
    
    Args:
        document_url: URL o path del documento.
    
    Returns:
        dict: Datos extraídos del CV.
    """
    logger.info(f"Parseando CV: {document_url}")
    
    # En producción: usar Document AI o similar
    # Simulación
    return {
        "name": "María García",
        "email": "maria@example.com",
        "location": "Madrid, ES",
        "years_experience": 5,
        "skills": ["Python", "FastAPI", "PostgreSQL", "Docker", "AWS"],
        "education": [
            {"degree": "Computer Science", "institution": "UPM", "year": 2019}
        ],
        "work_history": [
            {
                "company": "Tech Corp",
                "title": "Backend Developer",
                "years": 3,
                "description": "Developed microservices..."
            }
        ],
        "languages": ["Spanish", "English"]
    }


parse_cv_tool = FunctionTool(parse_cv_document)

PARSER_INSTRUCTION = """
Eres un experto en parsear CVs. Tu trabajo es:

1. EXTRAER información del CV usando parse_cv_document
2. ESTRUCTURAR datos en formato consistente
3. IDENTIFICAR gaps o información faltante

Debes extraer:
- Datos de contacto (nombre, email, teléfono)
- Experiencia laboral (empresas, roles, duración)
- Skills técnicos y soft skills
- Educación
- Idiomas
- Certificaciones

Responde con JSON estructurado del candidato.
"""

parser_agent = Agent(
    name="cv_parser",
    model="gemini-2.0-flash",
    description="Extrae datos estructurados de CVs",
    instruction=PARSER_INSTRUCTION,
    tools=[parse_cv_tool]
)
```

---

## Paso 4: Matcher Agent

```python
# sub_agents/matcher.py
"""Agente que hace matching candidato-puesto."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def get_job_requirements(job_id: str) -> dict:
    """
    Obtiene los requisitos del puesto.
    
    Args:
        job_id: ID del puesto.
    
    Returns:
        dict: Requisitos detallados.
    """
    logger.info(f"Obteniendo requisitos: {job_id}")
    
    # Simulación
    return {
        "job_id": job_id,
        "title": "Senior Backend Developer",
        "required_skills": ["Python", "FastAPI", "PostgreSQL"],
        "preferred_skills": ["Docker", "Kubernetes", "AWS"],
        "min_experience": 4,
        "education_level": "Bachelor's",
        "location": "Madrid, ES",
        "remote_ok": True,
        "salary_range": [60000, 80000]
    }


get_job_requirements_tool = FunctionTool(get_job_requirements)

MATCHER_INSTRUCTION = """
Eres un matcher de candidatos. Tu trabajo es:

1. OBTENER requisitos del puesto usando get_job_requirements
2. COMPARAR skills del candidato vs requisitos
3. CALCULAR match scores por categoría
4. IDENTIFICAR gaps y fortalezas

Scoring:
- Skill match: % de required_skills que tiene
- Preferred bonus: +5% por cada preferred_skill
- Experience: cumple/excede requisito mínimo
- Education: cumple requisito

Responde con:
{
    "overall_score": 0-100,
    "skill_match": 0-100,
    "experience_match": 0-100,
    "missing_skills": ["skill1", "skill2"],
    "strengths": ["fortaleza1", "fortaleza2"],
    "recommendation": "strong_yes|yes|maybe|no"
}
"""

matcher_agent = Agent(
    name="job_matcher",
    model="gemini-2.0-flash",
    description="Calcula match entre candidato y puesto",
    instruction=MATCHER_INSTRUCTION,
    tools=[get_job_requirements_tool]
)
```

---

## Paso 5: Orquestador

```python
# agent.py
"""Orquestador del sistema de reclutamiento."""
from google.adk.agents import Agent, SequentialAgent
from sub_agents.parser import parser_agent
from sub_agents.matcher import matcher_agent
import logging

logger = logging.getLogger(__name__)

COORDINATOR_INSTRUCTION = """
Eres el coordinador del sistema de reclutamiento. Tu trabajo es:

1. RECIBIR CVs de candidatos
2. DELEGAR parseo a parser_agent
3. DELEGAR matching a matcher_agent
4. GENERAR recomendación final

FLUJO:
CV → Parse → Match → Score → Recommend

Tu respuesta final debe incluir:
- Resumen del candidato
- Score de match
- Recomendación (contratar/rechazar/más entrevistas)
- Siguientes pasos sugeridos
"""

recruitment_pipeline = SequentialAgent(
    name="recruitment_pipeline",
    sub_agents=[parser_agent, matcher_agent],
    description="Pipeline de reclutamiento"
)

recruitment_agent = Agent(
    name="recruitment_coordinator",
    model="gemini-2.0-flash",
    description="Sistema de reclutamiento inteligente",
    instruction=COORDINATOR_INSTRUCTION,
    sub_agents=[recruitment_pipeline]
)
```

---

## Ejemplo de Ejecución

```python
# main.py
"""Demo del sistema de reclutamiento."""
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from agent import recruitment_agent
import asyncio


async def process_candidate(cv_url: str, job_id: str) -> dict:
    """Procesa un candidato para un puesto."""
    session_service = InMemorySessionService()
    runner = Runner(
        agent=recruitment_agent,
        app_name="recruitment",
        session_service=session_service
    )
    
    session = await session_service.create_session(
        app_name="recruitment",
        user_id="hr_system"
    )
    
    prompt = f"""
Evalúa este candidato para el puesto {job_id}:
CV: {cv_url}

Analiza el match y dame tu recomendación.
"""
    
    result = None
    async for event in runner.run(
        user_id="hr_system",
        session_id=session.id,
        new_message=prompt
    ):
        if event.is_final_response():
            result = event.content
    
    return result


async def main():
    result = await process_candidate(
        cv_url="https://example.com/maria_garcia_cv.pdf",
        job_id="JOB-001"
    )
    print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Métricas

```python
CANDIDATES_PROCESSED = Counter("recruitment_candidates_total", "Candidatos procesados")
MATCH_SCORES = Histogram("recruitment_match_score", "Distribución de scores")
TIME_TO_HIRE = Histogram("recruitment_time_to_hire_days", "Tiempo de contratación")
```

---

## Conceptos Relacionados

- [[02_customer_service]] - Caso anterior
- [[04_financial_analysis]] - Siguiente caso
- [[03_workflow_agents]] - Workflow patterns
- [[Guide ADK]] - Índice

---

*"Find the right talent with AI-powered screening."*
