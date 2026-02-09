# Google GenAI SDK 🔷

> SDK oficial de Google para interactuar con Gemini y otros modelos de IA.

---

## Contenido

1. [Instalación](#instalación)
2. [Configuración](#configuración)
3. [Generación de Texto](#generación-de-texto)
4. [Chat Conversacional](#chat-conversacional)
5. [Function Calling](#function-calling)
6. [Vision y Multimodal](#vision-y-multimodal)
7. [Streaming](#streaming)
8. [Embeddings](#embeddings)

---

## Instalación

```bash
pip install google-generativeai
```

---

## Configuración

```python
# config.py
"""Configuración del SDK de Google GenAI."""
import os
import logging
import google.generativeai as genai

logger = logging.getLogger(__name__)


def configure_genai():
    """
    Configura el SDK con API key.
    
    La API key se obtiene de:
    https://aistudio.google.com/apikey
    """
    api_key = os.getenv("GOOGLE_API_KEY")
    
    if not api_key:
        raise ValueError("GOOGLE_API_KEY environment variable not set")
    
    genai.configure(api_key=api_key)
    logger.info("Google GenAI SDK configured successfully")


# Listar modelos disponibles
def list_models():
    """Lista modelos disponibles."""
    for model in genai.list_models():
        if "generateContent" in model.supported_generation_methods:
            print(f"- {model.name}")


# Modelos principales:
# - gemini-1.5-pro     (mejor razonamiento)
# - gemini-1.5-flash   (rápido y económico)
# - gemini-2.0-flash   (más reciente)
```

---

## Generación de Texto

### Básico

```python
# text_generation.py
"""Generación de texto con Gemini."""
import google.generativeai as genai
import logging

logger = logging.getLogger(__name__)


def generate_text(prompt: str, model_name: str = "gemini-1.5-flash") -> str:
    """
    Genera texto con Gemini.
    
    Args:
        prompt: El prompt para el modelo.
        model_name: Nombre del modelo a usar.
    
    Returns:
        str: Texto generado.
    """
    model = genai.GenerativeModel(model_name)
    
    response = model.generate_content(prompt)
    
    logger.info(f"Generated {len(response.text)} characters")
    return response.text


# Uso
response = generate_text("Explica qué es FastAPI en 3 líneas")
print(response)
```

### Con Configuración Avanzada

```python
# advanced_generation.py
"""Generación con parámetros avanzados."""
import google.generativeai as genai
from google.generativeai.types import GenerationConfig, HarmCategory, HarmBlockThreshold
import logging

logger = logging.getLogger(__name__)


def generate_with_config(
    prompt: str,
    temperature: float = 0.7,
    max_tokens: int = 1024,
    top_p: float = 0.9,
    top_k: int = 40
) -> str:
    """
    Genera texto con configuración personalizada.
    
    Args:
        prompt: Prompt para el modelo.
        temperature: Control de creatividad (0-2).
        max_tokens: Máximo de tokens a generar.
        top_p: Nucleus sampling.
        top_k: Top-k sampling.
    
    Returns:
        str: Texto generado.
    """
    model = genai.GenerativeModel("gemini-1.5-pro")
    
    generation_config = GenerationConfig(
        temperature=temperature,
        max_output_tokens=max_tokens,
        top_p=top_p,
        top_k=top_k,
        # Otros parámetros
        candidate_count=1,
        stop_sequences=["END", "---"]
    )
    
    # Configurar safety settings
    safety_settings = {
        HarmCategory.HARM_CATEGORY_HARASSMENT: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE,
        HarmCategory.HARM_CATEGORY_HATE_SPEECH: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE,
        HarmCategory.HARM_CATEGORY_SEXUALLY_EXPLICIT: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE,
        HarmCategory.HARM_CATEGORY_DANGEROUS_CONTENT: HarmBlockThreshold.BLOCK_MEDIUM_AND_ABOVE,
    }
    
    response = model.generate_content(
        prompt,
        generation_config=generation_config,
        safety_settings=safety_settings
    )
    
    # Verificar si fue bloqueado
    if response.prompt_feedback.block_reason:
        logger.warning(f"Prompt blocked: {response.prompt_feedback.block_reason}")
        return None
    
    return response.text


# Uso creativo (alta temperature)
creative_response = generate_with_config(
    "Escribe un haiku sobre programación",
    temperature=1.5
)

# Uso preciso (baja temperature)
precise_response = generate_with_config(
    "Explica el teorema de Pitágoras",
    temperature=0.1
)
```

---

## Chat Conversacional

```python
# chat.py
"""Chat conversacional con historial."""
import google.generativeai as genai
import logging
from typing import Optional

logger = logging.getLogger(__name__)


class GeminiChat:
    """
    Chat conversacional con Gemini.
    
    Mantiene historial de conversación automáticamente.
    """
    
    def __init__(
        self,
        model_name: str = "gemini-1.5-flash",
        system_instruction: Optional[str] = None
    ):
        """
        Inicializa el chat.
        
        Args:
            model_name: Modelo a usar.
            system_instruction: Instrucción de sistema opcional.
        """
        self.model = genai.GenerativeModel(
            model_name,
            system_instruction=system_instruction
        )
        self.chat = self.model.start_chat(history=[])
        logger.info(f"Chat initialized with {model_name}")
    
    def send_message(self, message: str) -> str:
        """
        Envía mensaje y obtiene respuesta.
        
        Args:
            message: Mensaje del usuario.
        
        Returns:
            str: Respuesta del modelo.
        """
        response = self.chat.send_message(message)
        logger.debug(f"User: {message[:50]}...")
        logger.debug(f"Model: {response.text[:50]}...")
        return response.text
    
    def get_history(self) -> list:
        """Retorna el historial de conversación."""
        return [
            {"role": msg.role, "content": msg.parts[0].text}
            for msg in self.chat.history
        ]
    
    def clear_history(self):
        """Limpia el historial."""
        self.chat = self.model.start_chat(history=[])
        logger.info("Chat history cleared")


# Uso
chat = GeminiChat(
    system_instruction="Eres un experto en Python. Responde de forma concisa."
)

response1 = chat.send_message("¿Qué es un decorator?")
print(response1)

response2 = chat.send_message("Dame un ejemplo")  # Tiene contexto anterior
print(response2)

# Ver historial
for msg in chat.get_history():
    print(f"{msg['role']}: {msg['content'][:100]}...")
```

---

## Function Calling

```python
# function_calling.py
"""Function calling con Gemini."""
import google.generativeai as genai
from typing import Callable
import logging

logger = logging.getLogger(__name__)


# Definir funciones como herramientas
def get_weather(city: str, units: str = "celsius") -> dict:
    """
    Obtiene el clima de una ciudad.
    
    Args:
        city: Nombre de la ciudad.
        units: Unidades (celsius o fahrenheit).
    
    Returns:
        dict: Información del clima.
    """
    # Simular API call
    logger.info(f"Getting weather for {city}")
    return {
        "city": city,
        "temperature": 22,
        "units": units,
        "condition": "Soleado",
        "humidity": 45
    }


def search_database(query: str, limit: int = 10) -> list:
    """
    Busca en la base de datos.
    
    Args:
        query: Término de búsqueda.
        limit: Máximo de resultados.
    
    Returns:
        list: Resultados encontrados.
    """
    logger.info(f"Searching: {query} (limit: {limit})")
    return [
        {"id": 1, "title": f"Resultado para '{query}'"},
        {"id": 2, "title": f"Otro resultado para '{query}'"}
    ]


def calculate(expression: str) -> float:
    """
    Calcula una expresión matemática.
    
    Args:
        expression: Expresión a evaluar.
    
    Returns:
        float: Resultado del cálculo.
    """
    # ⚠️ En producción, usar evaluador seguro
    result = eval(expression)
    logger.info(f"Calculated: {expression} = {result}")
    return result


# Crear modelo con herramientas
model = genai.GenerativeModel(
    model_name="gemini-1.5-pro",
    tools=[get_weather, search_database, calculate]
)


def chat_with_tools(message: str) -> str:
    """
    Chat que puede usar herramientas automáticamente.
    
    Args:
        message: Mensaje del usuario.
    
    Returns:
        str: Respuesta final.
    """
    # enable_automatic_function_calling ejecuta las funciones automáticamente
    chat = model.start_chat(enable_automatic_function_calling=True)
    
    response = chat.send_message(message)
    
    return response.text


# Uso
response = chat_with_tools("¿Cuál es el clima en Madrid y cuánto es 25 * 32?")
print(response)
# El modelo llamará get_weather y calculate automáticamente
```

---

## Vision y Multimodal

```python
# vision.py
"""Capacidades multimodales de Gemini."""
import google.generativeai as genai
from pathlib import Path
import logging
from PIL import Image

logger = logging.getLogger(__name__)


def analyze_image(image_path: str, prompt: str = "Describe esta imagen") -> str:
    """
    Analiza una imagen con Gemini.
    
    Args:
        image_path: Ruta a la imagen.
        prompt: Instrucción para el análisis.
    
    Returns:
        str: Descripción de la imagen.
    """
    model = genai.GenerativeModel("gemini-1.5-flash")
    
    # Cargar imagen
    image = Image.open(image_path)
    
    response = model.generate_content([prompt, image])
    
    logger.info(f"Analyzed image: {image_path}")
    return response.text


def analyze_multiple_images(image_paths: list, prompt: str) -> str:
    """
    Analiza múltiples imágenes juntas.
    
    Args:
        image_paths: Lista de rutas a imágenes.
        prompt: Instrucción para el análisis.
    
    Returns:
        str: Análisis combinado.
    """
    model = genai.GenerativeModel("gemini-1.5-pro")
    
    content = [prompt]
    for path in image_paths:
        content.append(Image.open(path))
    
    response = model.generate_content(content)
    
    return response.text


def analyze_video(video_path: str, prompt: str = "Describe este video") -> str:
    """
    Analiza un video con Gemini.
    
    Args:
        video_path: Ruta al video.
        prompt: Instrucción para el análisis.
    
    Returns:
        str: Descripción del video.
    """
    model = genai.GenerativeModel("gemini-1.5-pro")
    
    # Subir video
    video_file = genai.upload_file(video_path)
    logger.info(f"Uploaded video: {video_file.name}")
    
    # Esperar procesamiento
    import time
    while video_file.state.name == "PROCESSING":
        time.sleep(2)
        video_file = genai.get_file(video_file.name)
    
    if video_file.state.name == "FAILED":
        raise ValueError("Video processing failed")
    
    response = model.generate_content([prompt, video_file])
    
    return response.text


# Uso
description = analyze_image(
    "screenshot.png",
    "Analiza este código y encuentra bugs"
)
print(description)
```

---

## Streaming

```python
# streaming.py
"""Streaming de respuestas."""
import google.generativeai as genai
import logging

logger = logging.getLogger(__name__)


def stream_response(prompt: str):
    """
    Genera respuesta en streaming.
    
    Args:
        prompt: Prompt para el modelo.
    
    Yields:
        str: Chunks de la respuesta.
    """
    model = genai.GenerativeModel("gemini-1.5-flash")
    
    response = model.generate_content(prompt, stream=True)
    
    for chunk in response:
        if chunk.text:
            yield chunk.text


# Uso
print("Respuesta: ", end="", flush=True)
for chunk in stream_response("Escribe una historia corta sobre un robot"):
    print(chunk, end="", flush=True)
print()


# Streaming con chat
def stream_chat():
    """Chat con streaming."""
    model = genai.GenerativeModel("gemini-1.5-flash")
    chat = model.start_chat()
    
    response = chat.send_message("Explica machine learning", stream=True)
    
    full_response = ""
    for chunk in response:
        print(chunk.text, end="", flush=True)
        full_response += chunk.text
    
    return full_response
```

---

## Embeddings

```python
# embeddings.py
"""Generación de embeddings con Gemini."""
import google.generativeai as genai
import numpy as np
import logging
from typing import List

logger = logging.getLogger(__name__)


def get_embedding(text: str, task_type: str = "retrieval_document") -> List[float]:
    """
    Genera embedding para un texto.
    
    Args:
        text: Texto a vectorizar.
        task_type: Tipo de tarea:
            - retrieval_document: Para documentos a indexar
            - retrieval_query: Para queries de búsqueda
            - semantic_similarity: Para comparar textos
            - classification: Para clasificación
            - clustering: Para clustering
    
    Returns:
        List[float]: Vector de embedding.
    """
    result = genai.embed_content(
        model="models/text-embedding-004",
        content=text,
        task_type=task_type
    )
    
    logger.debug(f"Generated embedding with {len(result['embedding'])} dimensions")
    return result["embedding"]


def get_embeddings_batch(texts: List[str], task_type: str = "retrieval_document") -> List[List[float]]:
    """
    Genera embeddings para múltiples textos.
    
    Args:
        texts: Lista de textos.
        task_type: Tipo de tarea.
    
    Returns:
        List[List[float]]: Lista de embeddings.
    """
    result = genai.embed_content(
        model="models/text-embedding-004",
        content=texts,
        task_type=task_type
    )
    
    return result["embedding"]


def cosine_similarity(vec1: List[float], vec2: List[float]) -> float:
    """
    Calcula similitud coseno entre dos vectores.
    
    Args:
        vec1: Primer vector.
        vec2: Segundo vector.
    
    Returns:
        float: Similitud (0-1).
    """
    a = np.array(vec1)
    b = np.array(vec2)
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))


# Uso para búsqueda semántica
documents = [
    "Python es un lenguaje de programación versátil",
    "FastAPI es un framework web moderno y rápido",
    "Machine Learning automatiza el análisis de datos",
    "Docker containeriza aplicaciones"
]

# Indexar documentos
doc_embeddings = get_embeddings_batch(documents, "retrieval_document")

# Buscar
query = "¿Cómo crear APIs rápidas?"
query_embedding = get_embedding(query, "retrieval_query")

# Encontrar documento más similar
similarities = [
    cosine_similarity(query_embedding, doc_emb)
    for doc_emb in doc_embeddings
]

best_match_idx = np.argmax(similarities)
print(f"Mejor match: {documents[best_match_idx]}")
print(f"Similitud: {similarities[best_match_idx]:.3f}")
```

---

## Conceptos Relacionados

- [[Azure OpenAI SDK]] - Alternativa de Microsoft
- [[How LLMs Work]] - Cómo funcionan los modelos
- [[Prompt Engineering]] - Técnicas de prompting
- [[RAG - Retrieval Augmented Generation]] - Usando embeddings para RAG
- [[Tool Use Patterns]] - Function calling patterns
- [[AI Concepts]] - Índice principal

---

*"Build with Gemini - Google's most capable AI model."*
