# Guía de Modelamiento de Datos para Búsqueda Semántica 🔍

Guía completa para construir sistemas de recuperación semántica con RAG.

---

## Contenido

1. [Arquitectura de Datos para RAG](#arquitectura-de-datos-para-rag)
2. [Proceso de Ingestión](#proceso-de-ingestión)
3. [Estrategias de Chunking Avanzado](#estrategias-de-chunking-avanzado)
4. [Modelos de Embedding](#modelos-de-embedding)
5. [Vector Databases en Profundidad](#vector-databases-en-profundidad)
6. [Optimización de Retrieval](#optimización-de-retrieval)
7. [Casos Prácticos](#casos-prácticos)

---

# Arquitectura de Datos para RAG

## Pipeline Completo

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PIPELINE RAG ENTERPRISE                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  1. FUENTES DE DATOS                                                     │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐            │
│  │  PDFs   │ │  Docs   │ │  APIs   │ │  DBs    │ │ Web     │            │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘            │
│       └──────────┬┴──────────┬┴──────────┬┴──────────┘                  │
│                  ▼                                                       │
│  2. PROCESAMIENTO                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Extracción → Limpieza → Chunking → Metadata → Embedding        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                  │                                                       │
│                  ▼                                                       │
│  3. ALMACENAMIENTO                                                       │
│  ┌──────────────────────────┐     ┌─────────────────────────────┐       │
│  │   Vector Database        │     │   Document Store            │       │
│  │   (embeddings + IDs)     │◄───►│   (full text + metadata)    │       │
│  └──────────────────────────┘     └─────────────────────────────┘       │
│                  │                                                       │
│                  ▼                                                       │
│  4. CONSULTA                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Query → Embedding → Vector Search → Rerank → Context → LLM    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## Modelo de Datos

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Dict, Optional
from uuid import UUID, uuid4


@dataclass
class Document:
    """
    Documento fuente original.
    
    Representa el archivo/contenido original antes de procesar.
    """
    id: UUID = field(default_factory=uuid4)
    source: str = ""           # URL, filepath, etc.
    source_type: str = ""      # pdf, web, api, etc.
    content: str = ""          # Texto completo
    metadata: Dict = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.utcnow)


@dataclass
class Chunk:
    """
    Fragmento de documento procesado.
    
    Un documento se divide en múltiples chunks para indexación.
    """
    id: UUID = field(default_factory=uuid4)
    document_id: UUID = None   # Referencia al documento padre
    content: str = ""          # Texto del chunk
    embedding: List[float] = field(default_factory=list)
    
    # Metadata para retrieval
    chunk_index: int = 0       # Posición en el documento
    start_char: int = 0        # Offset de inicio
    end_char: int = 0          # Offset de fin
    
    # Metadata enriquecida
    metadata: Dict = field(default_factory=dict)
    # Ejemplo: {"section": "intro", "page": 1, "heading": "Overview"}


@dataclass
class RetrievalResult:
    """
    Resultado de una búsqueda semántica.
    """
    chunk: Chunk
    score: float               # Similitud (0-1)
    rank: int                  # Posición en resultados
```

---

# Proceso de Ingestión

## Extracción de Texto

```python
# extractors.py
"""Extractores de texto para diferentes formatos."""
import logging
from abc import ABC, abstractmethod
from pathlib import Path
from typing import Optional

import fitz  # PyMuPDF
from docx import Document as DocxDocument
import requests
from bs4 import BeautifulSoup

logger = logging.getLogger(__name__)


class TextExtractor(ABC):
    """Interface para extractores de texto."""
    
    @abstractmethod
    def extract(self, source: str) -> str:
        """Extrae texto de la fuente."""
        pass


class PDFExtractor(TextExtractor):
    """Extractor de texto para PDFs."""
    
    def extract(self, filepath: str) -> str:
        """
        Extrae texto de un PDF.
        
        Args:
            filepath: Ruta al archivo PDF.
        
        Returns:
            str: Texto extraído.
        """
        logger.info(f"Extracting PDF: {filepath}")
        text = ""
        
        with fitz.open(filepath) as doc:
            for page_num, page in enumerate(doc):
                page_text = page.get_text()
                text += f"\n\n--- Página {page_num + 1} ---\n\n{page_text}"
        
        logger.info(f"Extracted {len(text)} characters from PDF")
        return text


class WebExtractor(TextExtractor):
    """Extractor de texto para páginas web."""
    
    def extract(self, url: str) -> str:
        """
        Extrae texto de una URL.
        
        Args:
            url: URL de la página web.
        
        Returns:
            str: Texto extraído.
        """
        logger.info(f"Extracting web content: {url}")
        
        response = requests.get(url, timeout=10)
        soup = BeautifulSoup(response.content, 'html.parser')
        
        # Remover scripts, styles, etc.
        for element in soup(['script', 'style', 'nav', 'footer']):
            element.decompose()
        
        text = soup.get_text(separator='\n', strip=True)
        logger.info(f"Extracted {len(text)} characters from web")
        return text


class DocxExtractor(TextExtractor):
    """Extractor de texto para Word."""
    
    def extract(self, filepath: str) -> str:
        """Extrae texto de un DOCX."""
        logger.info(f"Extracting DOCX: {filepath}")
        
        doc = DocxDocument(filepath)
        paragraphs = [p.text for p in doc.paragraphs]
        text = "\n\n".join(paragraphs)
        
        logger.info(f"Extracted {len(text)} characters from DOCX")
        return text


# Factory
def get_extractor(source: str) -> TextExtractor:
    """Retorna el extractor apropiado según la fuente."""
    if source.startswith("http"):
        return WebExtractor()
    
    ext = Path(source).suffix.lower()
    extractors = {
        ".pdf": PDFExtractor,
        ".docx": DocxExtractor,
    }
    
    extractor_class = extractors.get(ext)
    if not extractor_class:
        raise ValueError(f"No extractor for: {ext}")
    
    return extractor_class()
```

## Limpieza de Texto

```python
# cleaners.py
"""Limpieza y normalización de texto."""
import re
import unicodedata
import logging

logger = logging.getLogger(__name__)


class TextCleaner:
    """Limpiador de texto para preparar chunking."""
    
    def clean(self, text: str) -> str:
        """
        Limpia y normaliza texto.
        
        Args:
            text: Texto a limpiar.
        
        Returns:
            str: Texto limpio.
        """
        # Normalizar unicode
        text = unicodedata.normalize("NFKC", text)
        
        # Remover caracteres de control
        text = re.sub(r'[\x00-\x08\x0b\x0c\x0e-\x1f\x7f-\x9f]', '', text)
        
        # Normalizar espacios en blanco
        text = re.sub(r'[ \t]+', ' ', text)
        
        # Normalizar saltos de línea
        text = re.sub(r'\n{3,}', '\n\n', text)
        
        # Remover líneas vacías al inicio/fin
        text = text.strip()
        
        logger.debug(f"Cleaned text: {len(text)} chars")
        return text
    
    def clean_for_embedding(self, text: str) -> str:
        """
        Limpieza adicional para embeddings.
        
        Args:
            text: Texto a limpiar.
        
        Returns:
            str: Texto optimizado para embedding.
        """
        text = self.clean(text)
        
        # Remover URLs (no aportan semánticamente)
        text = re.sub(r'https?://\S+', '[URL]', text)
        
        # Remover emails
        text = re.sub(r'\S+@\S+\.\S+', '[EMAIL]', text)
        
        # Remover números de teléfono
        text = re.sub(r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b', '[PHONE]', text)
        
        return text
```

---

# Estrategias de Chunking Avanzado

## Comparación de Estrategias

| Estrategia | Ventajas | Desventajas | Uso Ideal |
|------------|----------|-------------|-----------|
| **Fixed** | Simple, predecible | Corta en medio de ideas | Logs, datos tabulares |
| **Sentence** | Mantiene oraciones | Chunks muy pequeños | Textos cortos |
| **Paragraph** | Mantiene contexto | Tamaño variable | Artículos, docs |
| **Recursive** | Flexible | Más complejo | General purpose |
| **Semantic** | Mejor coherencia | Lento, costoso | Alta precisión |
| **Agentic** | Adapta al contenido | Muy costoso | Docs complejos |

## Implementación de Chunker Híbrido

```python
# chunkers.py
"""Estrategias avanzadas de chunking."""
import logging
import re
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import List, Optional, Tuple

import nltk
from sentence_transformers import SentenceTransformer
import numpy as np

nltk.download('punkt', quiet=True)
logger = logging.getLogger(__name__)


@dataclass
class ChunkConfig:
    """Configuración para chunking."""
    max_chunk_size: int = 512        # Tokens/caracteres máximos
    min_chunk_size: int = 100        # Mínimo para evitar chunks pequeños
    overlap: int = 50                # Overlap entre chunks
    respect_sentence_boundary: bool = True


class BaseChunker(ABC):
    """Base para estrategias de chunking."""
    
    def __init__(self, config: ChunkConfig = None):
        self.config = config or ChunkConfig()
    
    @abstractmethod
    def chunk(self, text: str) -> List[str]:
        """Divide texto en chunks."""
        pass


class RecursiveChunker(BaseChunker):
    """
    Chunker recursivo que intenta múltiples separadores.
    
    Similar a LangChain's RecursiveCharacterTextSplitter.
    """
    
    SEPARATORS = [
        "\n\n\n",      # Secciones grandes
        "\n\n",        # Párrafos
        "\n",          # Líneas
        ". ",          # Oraciones
        ", ",          # Cláusulas
        " ",           # Palabras
    ]
    
    def chunk(self, text: str) -> List[str]:
        """
        Divide texto recursivamente.
        
        Args:
            text: Texto a dividir.
        
        Returns:
            List[str]: Lista de chunks.
        """
        return self._split_text(text, self.SEPARATORS)
    
    def _split_text(self, text: str, separators: List[str]) -> List[str]:
        """Divide recursivamente con lista de separadores."""
        if len(text) <= self.config.max_chunk_size:
            return [text] if len(text) >= self.config.min_chunk_size else []
        
        chunks = []
        
        for separator in separators:
            if separator not in text:
                continue
            
            parts = text.split(separator)
            current_chunk = ""
            
            for part in parts:
                test_chunk = current_chunk + separator + part if current_chunk else part
                
                if len(test_chunk) <= self.config.max_chunk_size:
                    current_chunk = test_chunk
                else:
                    if current_chunk:
                        chunks.append(current_chunk.strip())
                    
                    # Si la parte es muy grande, recurrir con siguientes separadores
                    if len(part) > self.config.max_chunk_size:
                        remaining_separators = separators[separators.index(separator)+1:]
                        if remaining_separators:
                            sub_chunks = self._split_text(part, remaining_separators)
                            chunks.extend(sub_chunks)
                        else:
                            # Fallback: cortar forzosamente
                            chunks.extend(self._force_split(part))
                        current_chunk = ""
                    else:
                        current_chunk = part
            
            if current_chunk:
                chunks.append(current_chunk.strip())
            
            return [c for c in chunks if len(c) >= self.config.min_chunk_size]
        
        # Ningún separador funcionó
        return self._force_split(text)
    
    def _force_split(self, text: str) -> List[str]:
        """Divide forzosamente por tamaño."""
        chunks = []
        for i in range(0, len(text), self.config.max_chunk_size - self.config.overlap):
            chunk = text[i:i + self.config.max_chunk_size]
            if len(chunk) >= self.config.min_chunk_size:
                chunks.append(chunk)
        return chunks


class SemanticChunker(BaseChunker):
    """
    Chunker que agrupa por similitud semántica.
    
    Usa embeddings para detectar cambios de tema.
    """
    
    def __init__(
        self,
        config: ChunkConfig = None,
        model_name: str = "all-MiniLM-L6-v2",
        similarity_threshold: float = 0.5
    ):
        super().__init__(config)
        self.model = SentenceTransformer(model_name)
        self.threshold = similarity_threshold
        logger.info(f"SemanticChunker initialized with threshold={similarity_threshold}")
    
    def chunk(self, text: str) -> List[str]:
        """
        Divide texto por similitud semántica.
        
        Args:
            text: Texto a dividir.
        
        Returns:
            List[str]: Chunks semánticamente coherentes.
        """
        # Dividir en oraciones primero
        sentences = nltk.sent_tokenize(text)
        if len(sentences) <= 1:
            return [text]
        
        # Crear embeddings de todas las oraciones
        embeddings = self.model.encode(sentences)
        
        # Detectar puntos de corte por cambio de tema
        chunks = []
        current_chunk = [sentences[0]]
        
        for i in range(1, len(sentences)):
            # Calcular similitud con oración anterior
            sim = self._cosine_similarity(embeddings[i], embeddings[i-1])
            
            if sim < self.threshold:
                # Cambio de tema detectado
                chunk_text = " ".join(current_chunk)
                
                # Verificar tamaño
                if len(chunk_text) >= self.config.min_chunk_size:
                    chunks.append(chunk_text)
                    current_chunk = [sentences[i]]
                else:
                    current_chunk.append(sentences[i])
            else:
                current_chunk.append(sentences[i])
                
                # Verificar si excede máximo
                if len(" ".join(current_chunk)) > self.config.max_chunk_size:
                    # Guardar todo menos última oración
                    chunk_text = " ".join(current_chunk[:-1])
                    chunks.append(chunk_text)
                    current_chunk = [sentences[i]]
        
        # Agregar último chunk
        if current_chunk:
            chunk_text = " ".join(current_chunk)
            if len(chunk_text) >= self.config.min_chunk_size:
                chunks.append(chunk_text)
        
        logger.info(f"Created {len(chunks)} semantic chunks")
        return chunks
    
    def _cosine_similarity(self, v1: np.ndarray, v2: np.ndarray) -> float:
        """Calcula similitud coseno."""
        return np.dot(v1, v2) / (np.linalg.norm(v1) * np.linalg.norm(v2))


class HierarchicalChunker(BaseChunker):
    """
    Chunker jerárquico: mantiene chunks padre e hijo.
    
    Útil para búsquedas multi-nivel.
    """
    
    def chunk(self, text: str) -> List[dict]:
        """
        Crea chunks jerárquicos.
        
        Returns:
            List[dict]: Chunks con info de jerarquía.
        """
        # Nivel 1: Secciones grandes
        sections = re.split(r'\n#{1,2}\s', text)
        
        results = []
        for section_idx, section in enumerate(sections):
            # Parent chunk (resumen de sección)
            parent_id = f"section_{section_idx}"
            
            # Child chunks (párrafos dentro de sección)
            paragraphs = section.split('\n\n')
            
            for para_idx, paragraph in enumerate(paragraphs):
                if len(paragraph.strip()) < self.config.min_chunk_size:
                    continue
                
                results.append({
                    "id": f"{parent_id}_p{para_idx}",
                    "parent_id": parent_id,
                    "content": paragraph.strip(),
                    "level": 1,  # 0=section, 1=paragraph
                    "section_index": section_idx,
                    "paragraph_index": para_idx,
                })
        
        return results
```

---

# Modelos de Embedding

## Comparación de Modelos

| Modelo | Dims | Velocidad | Calidad | Costo |
|--------|------|-----------|---------|-------|
| **all-MiniLM-L6-v2** | 384 | ⚡⚡⚡ | ⭐⭐ | Gratis |
| **all-mpnet-base-v2** | 768 | ⚡⚡ | ⭐⭐⭐ | Gratis |
| **text-embedding-3-small** | 1536 | ⚡⚡ | ⭐⭐⭐ | $0.02/1M tokens |
| **text-embedding-3-large** | 3072 | ⚡ | ⭐⭐⭐⭐ | $0.13/1M tokens |
| **text-embedding-004** (Google) | 768 | ⚡⚡ | ⭐⭐⭐ | $0.025/1M chars |

## Embedding Service

```python
# embeddings.py
"""Servicio de embeddings multi-proveedor."""
import logging
from abc import ABC, abstractmethod
from typing import List
import numpy as np

logger = logging.getLogger(__name__)


class EmbeddingService(ABC):
    """Interface para servicios de embedding."""
    
    @abstractmethod
    def embed(self, texts: List[str]) -> List[List[float]]:
        """Crea embeddings para lista de textos."""
        pass
    
    @property
    @abstractmethod
    def dimensions(self) -> int:
        """Dimensiones del vector."""
        pass


class LocalEmbeddings(EmbeddingService):
    """Embeddings locales con Sentence Transformers."""
    
    def __init__(self, model_name: str = "all-MiniLM-L6-v2"):
        from sentence_transformers import SentenceTransformer
        self.model = SentenceTransformer(model_name)
        self._dims = self.model.get_sentence_embedding_dimension()
        logger.info(f"LocalEmbeddings: {model_name} ({self._dims} dims)")
    
    @property
    def dimensions(self) -> int:
        return self._dims
    
    def embed(self, texts: List[str]) -> List[List[float]]:
        """Crea embeddings localmente."""
        embeddings = self.model.encode(texts, show_progress_bar=False)
        return embeddings.tolist()


class OpenAIEmbeddings(EmbeddingService):
    """Embeddings de OpenAI."""
    
    def __init__(self, model: str = "text-embedding-3-small"):
        from openai import OpenAI
        self.client = OpenAI()
        self.model = model
        self._dims = 1536 if "small" in model else 3072
        logger.info(f"OpenAIEmbeddings: {model} ({self._dims} dims)")
    
    @property
    def dimensions(self) -> int:
        return self._dims
    
    def embed(self, texts: List[str]) -> List[List[float]]:
        """Crea embeddings via OpenAI API."""
        response = self.client.embeddings.create(
            model=self.model,
            input=texts
        )
        return [item.embedding for item in response.data]


class GoogleEmbeddings(EmbeddingService):
    """Embeddings de Google."""
    
    def __init__(self):
        import google.generativeai as genai
        self.genai = genai
        self._dims = 768
        logger.info(f"GoogleEmbeddings: text-embedding-004 ({self._dims} dims)")
    
    @property
    def dimensions(self) -> int:
        return self._dims
    
    def embed(self, texts: List[str]) -> List[List[float]]:
        """Crea embeddings via Google API."""
        embeddings = []
        for text in texts:
            result = self.genai.embed_content(
                model="models/text-embedding-004",
                content=text
            )
            embeddings.append(result['embedding'])
        return embeddings


# Batch processing para eficiencia
class BatchEmbeddingService:
    """Wrapper para procesar en batches."""
    
    def __init__(self, service: EmbeddingService, batch_size: int = 100):
        self.service = service
        self.batch_size = batch_size
    
    def embed_all(self, texts: List[str]) -> List[List[float]]:
        """Procesa todos los textos en batches."""
        all_embeddings = []
        
        for i in range(0, len(texts), self.batch_size):
            batch = texts[i:i + self.batch_size]
            embeddings = self.service.embed(batch)
            all_embeddings.extend(embeddings)
            logger.debug(f"Embedded batch {i//self.batch_size + 1}")
        
        return all_embeddings
```

---

# Vector Databases en Profundidad

## Algoritmos de Búsqueda

| Algoritmo | Descripción | Trade-off |
|-----------|-------------|-----------|
| **Flat/Brute** | Búsqueda exacta | Lento pero preciso |
| **IVF** | Inverted File Index | Rápido, menos preciso |
| **HNSW** | Hierarchical Navigable Small World | Muy rápido, memoria alta |
| **PQ** | Product Quantization | Comprimido, menos preciso |

## Implementación con ChromaDB

```python
# vector_store.py
"""Vector store con ChromaDB."""
import logging
from typing import List, Dict, Optional
from dataclasses import dataclass
import chromadb
from chromadb.config import Settings

logger = logging.getLogger(__name__)


@dataclass
class SearchResult:
    """Resultado de búsqueda."""
    id: str
    content: str
    metadata: Dict
    score: float


class VectorStore:
    """
    Almacén vectorial con ChromaDB.
    
    Soporta operaciones CRUD y búsqueda semántica.
    """
    
    def __init__(
        self,
        collection_name: str,
        persist_directory: Optional[str] = None,
        embedding_function=None
    ):
        # Configurar cliente
        if persist_directory:
            self.client = chromadb.PersistentClient(
                path=persist_directory,
                settings=Settings(anonymized_telemetry=False)
            )
        else:
            self.client = chromadb.Client()
        
        # Crear/obtener colección
        self.collection = self.client.get_or_create_collection(
            name=collection_name,
            metadata={"hnsw:space": "cosine"},
            embedding_function=embedding_function
        )
        
        logger.info(f"VectorStore initialized: {collection_name}")
    
    def add(
        self,
        texts: List[str],
        ids: List[str],
        metadatas: Optional[List[Dict]] = None,
        embeddings: Optional[List[List[float]]] = None
    ):
        """
        Agrega documentos al store.
        
        Args:
            texts: Contenido de los chunks.
            ids: IDs únicos.
            metadatas: Metadata por documento.
            embeddings: Embeddings pre-computados (opcional).
        """
        self.collection.add(
            documents=texts,
            ids=ids,
            metadatas=metadatas,
            embeddings=embeddings
        )
        logger.info(f"Added {len(texts)} documents")
    
    def search(
        self,
        query: str,
        top_k: int = 5,
        filter: Optional[Dict] = None,
        query_embedding: Optional[List[float]] = None
    ) -> List[SearchResult]:
        """
        Búsqueda semántica.
        
        Args:
            query: Texto de búsqueda.
            top_k: Número de resultados.
            filter: Filtro de metadata.
            query_embedding: Embedding pre-computado.
        
        Returns:
            List[SearchResult]: Resultados ordenados por similitud.
        """
        if query_embedding:
            results = self.collection.query(
                query_embeddings=[query_embedding],
                n_results=top_k,
                where=filter
            )
        else:
            results = self.collection.query(
                query_texts=[query],
                n_results=top_k,
                where=filter
            )
        
        # Convertir a SearchResult
        search_results = []
        for i in range(len(results['ids'][0])):
            search_results.append(SearchResult(
                id=results['ids'][0][i],
                content=results['documents'][0][i],
                metadata=results['metadatas'][0][i] if results['metadatas'] else {},
                score=1 - results['distances'][0][i]  # Convertir distancia a similitud
            ))
        
        return search_results
    
    def delete(self, ids: List[str]):
        """Elimina documentos por ID."""
        self.collection.delete(ids=ids)
        logger.info(f"Deleted {len(ids)} documents")
    
    def update(
        self,
        ids: List[str],
        texts: Optional[List[str]] = None,
        metadatas: Optional[List[Dict]] = None,
        embeddings: Optional[List[List[float]]] = None
    ):
        """Actualiza documentos existentes."""
        self.collection.update(
            ids=ids,
            documents=texts,
            metadatas=metadatas,
            embeddings=embeddings
        )
        logger.info(f"Updated {len(ids)} documents")
    
    @property
    def count(self) -> int:
        """Número de documentos en la colección."""
        return self.collection.count()
```

---

# Optimización de Retrieval

## Técnicas de Mejora

| Técnica | Descripción | Cuándo usar |
|---------|-------------|-------------|
| **Reranking** | Reordenar con modelo más preciso | Siempre recomendado |
| **Hybrid Search** | Combinar BM25 + vector | Búsquedas con keywords |
| **Query Expansion** | Expandir query con sinónimos | Queries cortas |
| **HyDE** | Hypothetical Document Embeddings | Queries ambiguas |

## Reranker

```python
# reranker.py
"""Reranking de resultados."""
import logging
from typing import List
from sentence_transformers import CrossEncoder

logger = logging.getLogger(__name__)


class Reranker:
    """
    Reordena resultados con Cross-Encoder.
    
    Más preciso que similitud coseno pero más lento.
    """
    
    def __init__(self, model_name: str = "cross-encoder/ms-marco-MiniLM-L-6-v2"):
        self.model = CrossEncoder(model_name)
        logger.info(f"Reranker initialized: {model_name}")
    
    def rerank(
        self,
        query: str,
        documents: List[str],
        top_k: int = 5
    ) -> List[tuple]:
        """
        Reordena documentos por relevancia.
        
        Args:
            query: Query original.
            documents: Lista de documentos a reordenar.
            top_k: Número de resultados a retornar.
        
        Returns:
            List[tuple]: (índice, documento, score) ordenados.
        """
        # Crear pares query-documento
        pairs = [(query, doc) for doc in documents]
        
        # Obtener scores
        scores = self.model.predict(pairs)
        
        # Ordenar por score
        scored_docs = list(zip(range(len(documents)), documents, scores))
        scored_docs.sort(key=lambda x: x[2], reverse=True)
        
        return scored_docs[:top_k]
```

## Hybrid Search

```python
# hybrid_search.py
"""Búsqueda híbrida: BM25 + Vector."""
import logging
from typing import List, Dict
from rank_bm25 import BM25Okapi
import numpy as np

logger = logging.getLogger(__name__)


class HybridSearch:
    """
    Combina búsqueda léxica (BM25) con semántica (vector).
    """
    
    def __init__(
        self,
        vector_store,
        documents: List[str],
        alpha: float = 0.5  # 0=solo BM25, 1=solo vector
    ):
        self.vector_store = vector_store
        self.documents = documents
        self.alpha = alpha
        
        # Inicializar BM25
        tokenized_docs = [doc.lower().split() for doc in documents]
        self.bm25 = BM25Okapi(tokenized_docs)
        
        logger.info(f"HybridSearch initialized (alpha={alpha})")
    
    def search(self, query: str, top_k: int = 10) -> List[Dict]:
        """
        Búsqueda híbrida.
        
        Args:
            query: Texto de búsqueda.
            top_k: Número de resultados.
        
        Returns:
            List[Dict]: Resultados con scores combinados.
        """
        # BM25 search
        tokenized_query = query.lower().split()
        bm25_scores = self.bm25.get_scores(tokenized_query)
        bm25_scores = self._normalize(bm25_scores)
        
        # Vector search
        vector_results = self.vector_store.search(query, top_k=len(self.documents))
        vector_scores = np.zeros(len(self.documents))
        for result in vector_results:
            idx = int(result.id.split("_")[-1])  # Asume IDs como "doc_0"
            vector_scores[idx] = result.score
        vector_scores = self._normalize(vector_scores)
        
        # Combinar scores
        combined_scores = (1 - self.alpha) * bm25_scores + self.alpha * vector_scores
        
        # Ordenar y retornar top_k
        top_indices = np.argsort(combined_scores)[::-1][:top_k]
        
        results = []
        for idx in top_indices:
            results.append({
                "index": idx,
                "content": self.documents[idx],
                "bm25_score": bm25_scores[idx],
                "vector_score": vector_scores[idx],
                "combined_score": combined_scores[idx]
            })
        
        return results
    
    def _normalize(self, scores: np.ndarray) -> np.ndarray:
        """Normaliza scores a [0, 1]."""
        min_score = scores.min()
        max_score = scores.max()
        if max_score - min_score == 0:
            return np.zeros_like(scores)
        return (scores - min_score) / (max_score - min_score)
```

---

# Casos Prácticos

## Caso 1: RAG para Documentación Técnica

```python
# rag_documentation.py
"""RAG para documentación técnica."""
import logging
from pathlib import Path

from extractors import get_extractor
from cleaners import TextCleaner
from chunkers import RecursiveChunker, ChunkConfig
from embeddings import LocalEmbeddings, BatchEmbeddingService
from vector_store import VectorStore
from reranker import Reranker

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class DocumentationRAG:
    """Sistema RAG para documentación técnica."""
    
    def __init__(self, persist_dir: str = "./chroma_docs"):
        self.cleaner = TextCleaner()
        self.chunker = RecursiveChunker(ChunkConfig(
            max_chunk_size=500,
            overlap=50
        ))
        self.embeddings = BatchEmbeddingService(
            LocalEmbeddings("all-mpnet-base-v2")
        )
        self.store = VectorStore(
            "documentation",
            persist_directory=persist_dir
        )
        self.reranker = Reranker()
        
        logger.info("DocumentationRAG initialized")
    
    def ingest_file(self, filepath: str):
        """
        Ingesta un archivo de documentación.
        
        Args:
            filepath: Ruta al archivo.
        """
        # Extraer
        extractor = get_extractor(filepath)
        raw_text = extractor.extract(filepath)
        
        # Limpiar
        clean_text = self.cleaner.clean(raw_text)
        
        # Chunk
        chunks = self.chunker.chunk(clean_text)
        logger.info(f"Created {len(chunks)} chunks from {filepath}")
        
        # Embed
        embeddings = self.embeddings.embed_all(chunks)
        
        # Store
        ids = [f"{Path(filepath).stem}_{i}" for i in range(len(chunks))]
        metadatas = [{"source": filepath, "chunk_index": i} for i in range(len(chunks))]
        
        self.store.add(
            texts=chunks,
            ids=ids,
            metadatas=metadatas,
            embeddings=embeddings
        )
        
        logger.info(f"Indexed {len(chunks)} chunks from {filepath}")
    
    def query(self, question: str, top_k: int = 5) -> str:
        """
        Consulta RAG.
        
        Args:
            question: Pregunta del usuario.
            top_k: Número de chunks a recuperar.
        
        Returns:
            str: Respuesta generada.
        """
        # Buscar
        results = self.store.search(question, top_k=top_k * 2)
        
        # Reranking
        docs = [r.content for r in results]
        reranked = self.reranker.rerank(question, docs, top_k=top_k)
        
        # Construir contexto
        context = "\n\n---\n\n".join([doc for _, doc, _ in reranked])
        
        # Generar respuesta (usando LLM)
        from openai import OpenAI
        client = OpenAI()
        
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {
                    "role": "system",
                    "content": """Responde basándote SOLO en el contexto.
                    Si no está en el contexto, di "No tengo esa información".
                    Cita secciones relevantes cuando sea posible."""
                },
                {
                    "role": "user",
                    "content": f"Contexto:\n{context}\n\nPregunta: {question}"
                }
            ]
        )
        
        return response.choices[0].message.content


# Uso
if __name__ == "__main__":
    rag = DocumentationRAG()
    
    # Ingestar documentación
    rag.ingest_file("./docs/api_reference.pdf")
    rag.ingest_file("./docs/user_guide.docx")
    
    # Consultar
    answer = rag.query("¿Cómo autenticar llamadas a la API?")
    print(answer)
```

---

## Recursos Adicionales

- [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - Comparación de modelos de embedding
- [ChromaDB Docs](https://docs.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [LangChain Text Splitters](https://python.langchain.com/docs/modules/data_connection/document_transformers/)

---

*"Los datos bien modelados son la base de la inteligencia."*
