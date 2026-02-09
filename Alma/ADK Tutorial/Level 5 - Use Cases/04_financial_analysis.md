# Sistema de Análisis Financiero 📈

> Multi-agente para análisis de mercados y trading.

---

## Overview del Sistema

![[Financial Analysis System.canvas]]

**Output:** Recomendación BUY/HOLD/SELL con target price y rationale.

---

## Paso 1: Estructura

```
financial_analysis/
├── __init__.py
├── agent.py              # Coordinador
├── sub_agents/
│   ├── collector.py      # Recolecta datos
│   ├── technical.py      # Análisis técnico
│   ├── fundamental.py    # Análisis fundamental
│   ├── risk.py           # Análisis de riesgo
│   └── reporter.py       # Genera reportes
├── tools/
│   ├── market_data.py    # APIs de mercado
│   ├── financials.py     # Estados financieros
│   └── news.py           # Noticias
└── models/
    └── schemas.py
```

---

## Paso 2: Modelos

```python
# models/schemas.py
"""Modelos para análisis financiero."""
from pydantic import BaseModel, Field
from typing import Literal
from datetime import datetime


class StockData(BaseModel):
    """Datos de una acción."""
    symbol: str
    price: float
    change_percent: float
    volume: int
    market_cap: float
    pe_ratio: float
    dividend_yield: float
    fifty_two_week_high: float
    fifty_two_week_low: float


class TechnicalIndicators(BaseModel):
    """Indicadores técnicos."""
    rsi: float = Field(ge=0, le=100)
    macd: float
    macd_signal: float
    sma_20: float
    sma_50: float
    sma_200: float
    bollinger_upper: float
    bollinger_lower: float


class FundamentalAnalysis(BaseModel):
    """Análisis fundamental."""
    symbol: str
    revenue_growth: float
    profit_margin: float
    debt_to_equity: float
    return_on_equity: float
    earnings_growth: float
    price_to_book: float
    free_cash_flow: float


class RiskMetrics(BaseModel):
    """Métricas de riesgo."""
    beta: float
    volatility: float
    sharpe_ratio: float
    max_drawdown: float
    value_at_risk: float


class AnalysisResult(BaseModel):
    """Resultado del análisis."""
    symbol: str
    recommendation: Literal["STRONG_BUY", "BUY", "HOLD", "SELL", "STRONG_SELL"]
    target_price: float
    current_price: float
    upside_percent: float
    confidence: float = Field(ge=0, le=1)
    time_horizon: str
    key_drivers: list[str]
    risks: list[str]
    summary: str
```

---

## Paso 3: Collector Agent

```python
# sub_agents/collector.py
"""Agente que recolecta datos de mercado."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def get_stock_data(symbol: str) -> dict:
    """
    Obtiene datos actuales de una acción.
    
    Args:
        symbol: Símbolo de la acción (ej: AAPL).
    
    Returns:
        dict: Datos de mercado.
    """
    logger.info(f"Obteniendo datos de: {symbol}")
    
    # En producción: usar Yahoo Finance, Alpha Vantage, etc.
    return {
        "symbol": symbol,
        "price": 178.50,
        "change_percent": 1.2,
        "volume": 52_000_000,
        "market_cap": 2_800_000_000_000,
        "pe_ratio": 28.5,
        "dividend_yield": 0.5,
        "fifty_two_week_high": 199.62,
        "fifty_two_week_low": 164.08
    }


async def get_news(symbol: str, limit: int = 5) -> list:
    """
    Obtiene noticias recientes sobre la acción.
    
    Args:
        symbol: Símbolo de la acción.
        limit: Cantidad de noticias.
    
    Returns:
        list: Noticias con sentimiento.
    """
    logger.info(f"Obteniendo noticias de: {symbol}")
    
    return [
        {
            "title": "Apple announces record Q4 earnings",
            "source": "Reuters",
            "sentiment": "positive",
            "date": "2024-01-25"
        },
        {
            "title": "New iPhone sales exceed expectations",
            "source": "Bloomberg",
            "sentiment": "positive",
            "date": "2024-01-24"
        }
    ][:limit]


get_stock_data_tool = FunctionTool(get_stock_data)
get_news_tool = FunctionTool(get_news)

COLLECTOR_INSTRUCTION = """
Eres un recolector de datos financieros. Tu trabajo es:

1. OBTENER datos de la acción usando get_stock_data
2. OBTENER noticias recientes usando get_news
3. RESUMIR el contexto actual del mercado

Provee un resumen estructurado con:
- Precio actual y cambio
- Valoración (PE, market cap)
- Sentimiento de noticias
- Posición vs 52-week range
"""

collector_agent = Agent(
    name="data_collector",
    model="gemini-2.0-flash",
    description="Recolecta datos de mercado",
    instruction=COLLECTOR_INSTRUCTION,
    tools=[get_stock_data_tool, get_news_tool]
)
```

---

## Paso 4: Technical Agent

```python
# sub_agents/technical.py
"""Agente de análisis técnico."""
from google.adk.agents import Agent
from google.adk.tools import FunctionTool
import logging

logger = logging.getLogger(__name__)


async def get_technical_indicators(symbol: str) -> dict:
    """
    Calcula indicadores técnicos.
    
    Args:
        symbol: Símbolo de la acción.
    
    Returns:
        dict: Indicadores técnicos.
    """
    logger.info(f"Calculando indicadores técnicos: {symbol}")
    
    return {
        "rsi": 62.5,
        "macd": 2.34,
        "macd_signal": 1.89,
        "sma_20": 175.30,
        "sma_50": 172.15,
        "sma_200": 168.42,
        "bollinger_upper": 185.20,
        "bollinger_lower": 170.80,
        "trend": "bullish"
    }


get_indicators_tool = FunctionTool(get_technical_indicators)

TECHNICAL_INSTRUCTION = """
Eres un analista técnico. Tu trabajo es:

1. ANALIZAR indicadores técnicos
2. IDENTIFICAR tendencias y patrones
3. DETERMINAR niveles de soporte/resistencia
4. DAR señales técnicas

INDICADORES a evaluar:
- RSI: <30 sobreventa, >70 sobrecompra
- MACD: crossover signals
- Moving Averages: golden cross, death cross
- Bollinger Bands: squeeze, breakout

Responde con:
{
    "trend": "bullish|bearish|neutral",
    "strength": "strong|moderate|weak",
    "signals": ["signal1", "signal2"],
    "support": 170.0,
    "resistance": 185.0,
    "technical_score": 0-100
}
"""

technical_agent = Agent(
    name="technical_analyst",
    model="gemini-2.0-flash",
    description="Análisis técnico de acciones",
    instruction=TECHNICAL_INSTRUCTION,
    tools=[get_indicators_tool]
)
```

---

## Paso 5: Risk Agent

```python
# sub_agents/risk.py
"""Agente de análisis de riesgo."""
from google.adk.agents import Agent
import logging

logger = logging.getLogger(__name__)

RISK_INSTRUCTION = """
Eres un analista de riesgo. Tu trabajo es:

1. EVALUAR riesgos de la inversión
2. CALCULAR métricas de riesgo
3. RECOMENDAR tamaño de posición

MÉTRICAS a calcular:
- Beta: volatilidad vs mercado
- VaR: pérdida máxima esperada
- Sharpe Ratio: return ajustado por riesgo
- Max Drawdown: pérdida máxima histórica

FACTORES de riesgo:
- Riesgo de mercado
- Riesgo de liquidez
- Riesgo de empresa
- Riesgo regulatorio

Responde con:
{
    "risk_level": "low|medium|high",
    "beta": 1.2,
    "var_95": -5.2,
    "max_position_percent": 5,
    "key_risks": ["risk1", "risk2"],
    "hedging_suggestions": ["hedge1"]
}
"""

risk_agent = Agent(
    name="risk_analyst",
    model="gemini-2.0-flash",
    description="Análisis de riesgo",
    instruction=RISK_INSTRUCTION,
    tools=[]
)
```

---

## Paso 6: Orquestador

```python
# agent.py
"""Orquestador del sistema de análisis financiero."""
from google.adk.agents import Agent, ParallelAgent, SequentialAgent
from sub_agents.collector import collector_agent
from sub_agents.technical import technical_agent
from sub_agents.risk import risk_agent
import logging

logger = logging.getLogger(__name__)

COORDINATOR_INSTRUCTION = """
Eres un analista financiero senior. Tu trabajo es:

1. COORDINAR análisis de múltiples agentes
2. SINTETIZAR en una recomendación clara
3. GENERAR reporte ejecutivo

Tu recomendación final debe incluir:
- Rating: STRONG_BUY, BUY, HOLD, SELL, STRONG_SELL
- Target price con justificación
- Horizonte temporal
- Key drivers
- Principales riesgos
- Resumen ejecutivo
"""

# Análisis en paralelo
parallel_analysis = ParallelAgent(
    name="analysis_parallel",
    sub_agents=[technical_agent, risk_agent],
    description="Análisis técnico y de riesgo en paralelo"
)

# Pipeline completo
analysis_pipeline = SequentialAgent(
    name="analysis_pipeline",
    sub_agents=[collector_agent, parallel_analysis],
    description="Pipeline de análisis financiero"
)

financial_analyst = Agent(
    name="financial_analyst",
    model="gemini-2.0-flash",
    description="Sistema de análisis financiero",
    instruction=COORDINATOR_INSTRUCTION,
    sub_agents=[analysis_pipeline]
)
```

---

## Ejemplo

```python
async def analyze_stock(symbol: str) -> dict:
    """Analiza una acción."""
    runner = Runner(agent=financial_analyst, ...)
    
    result = await runner.run(
        prompt=f"Analiza {symbol} y dame tu recomendación"
    )
    
    return result
```

---

## Conceptos Relacionados

- [[03_recruitment_system]] - Caso anterior
- [[05_legal_assistant]] - Siguiente caso
- [[05_parallel_loop_agents]] - Parallel patterns
- [[Guide ADK]] - Índice

---

*"Data-driven investment decisions."*
