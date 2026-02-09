# Redis para Caching 🔴

> Base de datos en memoria para caching de alto rendimiento.

---

## Contenido

1. [Instalación](#instalación)
2. [Conexión](#conexión)
3. [Operaciones Básicas](#operaciones-básicas)
4. [Patrones de Caching](#patrones-de-caching)
5. [Uso con FastAPI](#uso-con-fastapi)
6. [Async Redis](#async-redis)

---

## Instalación

```bash
pip install redis        # Cliente síncrono
pip install redis[hiredis]  # Con parser C (más rápido)
```

---

## Conexión

```python
# redis_client.py
"""Cliente Redis con connection pooling."""
import os
import logging
import redis
from typing import Optional

logger = logging.getLogger(__name__)


def get_redis_client() -> redis.Redis:
    """
    Crea cliente Redis con connection pool.
    
    Returns:
        redis.Redis: Cliente configurado.
    """
    pool = redis.ConnectionPool(
        host=os.getenv("REDIS_HOST", "localhost"),
        port=int(os.getenv("REDIS_PORT", 6379)),
        password=os.getenv("REDIS_PASSWORD"),
        db=int(os.getenv("REDIS_DB", 0)),
        max_connections=10,
        decode_responses=True  # Retorna strings en lugar de bytes
    )
    
    client = redis.Redis(connection_pool=pool)
    
    # Verificar conexión
    client.ping()
    logger.info("Connected to Redis")
    
    return client


# Singleton para reusar conexión
_redis_client: Optional[redis.Redis] = None

def get_client() -> redis.Redis:
    """Obtiene cliente singleton."""
    global _redis_client
    if _redis_client is None:
        _redis_client = get_redis_client()
    return _redis_client
```

---

## Operaciones Básicas

```python
# operations.py
"""Operaciones básicas de Redis."""
import json
import logging
from typing import Any, Optional
import redis

logger = logging.getLogger(__name__)


class RedisCache:
    """Wrapper para operaciones de cache."""
    
    def __init__(self, client: redis.Redis, prefix: str = "cache"):
        self.client = client
        self.prefix = prefix
    
    def _key(self, key: str) -> str:
        """Genera key con prefijo."""
        return f"{self.prefix}:{key}"
    
    # Strings
    def set(self, key: str, value: Any, ttl: int = 3600) -> bool:
        """
        Guarda valor con TTL.
        
        Args:
            key: Clave.
            value: Valor (se serializa a JSON).
            ttl: Time to live en segundos.
        """
        serialized = json.dumps(value)
        result = self.client.setex(self._key(key), ttl, serialized)
        logger.debug(f"SET {key} (TTL: {ttl}s)")
        return result
    
    def get(self, key: str) -> Optional[Any]:
        """Obtiene valor deserializado."""
        value = self.client.get(self._key(key))
        if value:
            logger.debug(f"HIT {key}")
            return json.loads(value)
        logger.debug(f"MISS {key}")
        return None
    
    def delete(self, key: str) -> bool:
        """Elimina una clave."""
        return bool(self.client.delete(self._key(key)))
    
    def exists(self, key: str) -> bool:
        """Verifica si existe una clave."""
        return bool(self.client.exists(self._key(key)))
    
    # Hashes (para objetos)
    def hset(self, name: str, mapping: dict, ttl: int = 3600):
        """Guarda hash."""
        key = self._key(name)
        self.client.hset(key, mapping=mapping)
        self.client.expire(key, ttl)
    
    def hget(self, name: str, field: str) -> Optional[str]:
        """Obtiene campo de hash."""
        return self.client.hget(self._key(name), field)
    
    def hgetall(self, name: str) -> dict:
        """Obtiene todo el hash."""
        return self.client.hgetall(self._key(name))
    
    # Listas
    def lpush(self, key: str, *values):
        """Agrega al inicio de lista."""
        return self.client.lpush(self._key(key), *values)
    
    def lrange(self, key: str, start: int, end: int) -> list:
        """Obtiene rango de lista."""
        return self.client.lrange(self._key(key), start, end)
    
    # Sets
    def sadd(self, key: str, *values):
        """Agrega a set."""
        return self.client.sadd(self._key(key), *values)
    
    def smembers(self, key: str) -> set:
        """Obtiene miembros del set."""
        return self.client.smembers(self._key(key))
    
    # Utilidades
    def clear_pattern(self, pattern: str) -> int:
        """Elimina claves que coinciden con patrón."""
        keys = self.client.keys(self._key(pattern))
        if keys:
            return self.client.delete(*keys)
        return 0


# Uso
cache = RedisCache(get_client())
cache.set("user:123", {"name": "Richard", "role": "admin"}, ttl=3600)
user = cache.get("user:123")
```

---

## Patrones de Caching

### Cache-Aside (Lazy Loading)

```python
# patterns/cache_aside.py
"""Patrón Cache-Aside."""
import logging
from typing import Optional, Callable, Any

logger = logging.getLogger(__name__)


class CacheAside:
    """
    Cache-Aside: Lee de cache, si no existe lee de BD y guarda en cache.
    
    Pros: Solo cachea lo que se usa
    Cons: Cache miss = latencia extra
    """
    
    def __init__(self, cache: RedisCache, default_ttl: int = 3600):
        self.cache = cache
        self.default_ttl = default_ttl
    
    def get_or_set(
        self,
        key: str,
        fetch_func: Callable[[], Any],
        ttl: Optional[int] = None
    ) -> Any:
        """
        Obtiene de cache o ejecuta función y cachea.
        
        Args:
            key: Clave de cache.
            fetch_func: Función para obtener dato si no está en cache.
            ttl: TTL opcional.
        
        Returns:
            Any: Valor cacheado o recién obtenido.
        """
        # Intentar cache
        cached = self.cache.get(key)
        if cached is not None:
            return cached
        
        # Cache miss - obtener de origen
        logger.info(f"Cache miss for {key}, fetching from source")
        value = fetch_func()
        
        # Guardar en cache
        self.cache.set(key, value, ttl or self.default_ttl)
        
        return value


# Uso con base de datos
def get_user(user_id: int) -> dict:
    cache_key = f"user:{user_id}"
    
    return cache_aside.get_or_set(
        cache_key,
        lambda: db.query(User).filter_by(id=user_id).first().to_dict(),
        ttl=300
    )
```

### Write-Through

```python
# patterns/write_through.py
"""Patrón Write-Through."""
import logging

logger = logging.getLogger(__name__)


class WriteThrough:
    """
    Write-Through: Escribe a cache y BD simultáneamente.
    
    Pros: Cache siempre consistente
    Cons: Latencia de escritura
    """
    
    def __init__(self, cache: RedisCache, repository):
        self.cache = cache
        self.repository = repository
    
    def save(self, key: str, data: dict, ttl: int = 3600):
        """Guarda en BD y cache."""
        # Guardar en BD primero
        self.repository.save(data)
        logger.info(f"Saved to database: {key}")
        
        # Actualizar cache
        self.cache.set(key, data, ttl)
        logger.info(f"Updated cache: {key}")
    
    def get(self, key: str) -> Optional[dict]:
        """Obtiene de cache (con fallback a BD)."""
        cached = self.cache.get(key)
        if cached:
            return cached
        
        # Fallback a BD
        data = self.repository.find(key)
        if data:
            self.cache.set(key, data)
        return data
```

### Decorator para Caching

```python
# patterns/decorator.py
"""Decorator para caching automático."""
import functools
import hashlib
import json
import logging
from typing import Callable

logger = logging.getLogger(__name__)


def cached(ttl: int = 3600, prefix: str = "func"):
    """
    Decorator para cachear resultados de funciones.
    
    Args:
        ttl: Time to live en segundos.
        prefix: Prefijo para las claves.
    """
    def decorator(func: Callable):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            # Generar clave basada en argumentos
            key_data = json.dumps({"args": args, "kwargs": kwargs}, sort_keys=True)
            key_hash = hashlib.md5(key_data.encode()).hexdigest()[:8]
            cache_key = f"{prefix}:{func.__name__}:{key_hash}"
            
            # Intentar cache
            cached_result = cache.get(cache_key)
            if cached_result is not None:
                logger.debug(f"Cache HIT: {cache_key}")
                return cached_result
            
            # Ejecutar función
            logger.debug(f"Cache MISS: {cache_key}")
            result = func(*args, **kwargs)
            
            # Cachear resultado
            cache.set(cache_key, result, ttl)
            
            return result
        return wrapper
    return decorator


# Uso
@cached(ttl=600)
def expensive_computation(x: int, y: int) -> int:
    """Cálculo costoso que se cachea."""
    import time
    time.sleep(2)  # Simular operación lenta
    return x ** y

result = expensive_computation(2, 10)  # Lento primera vez
result = expensive_computation(2, 10)  # Instantáneo desde cache
```

---

## Uso con FastAPI

```python
# fastapi_redis.py
"""Integración de Redis con FastAPI."""
from fastapi import FastAPI, Depends, HTTPException
from contextlib import asynccontextmanager
import redis.asyncio as redis
import logging

logger = logging.getLogger(__name__)

# Pool de conexiones global
redis_pool = None


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Maneja ciclo de vida de Redis."""
    global redis_pool
    redis_pool = redis.ConnectionPool.from_url(
        "redis://localhost:6379",
        max_connections=10,
        decode_responses=True
    )
    logger.info("Redis pool created")
    yield
    await redis_pool.disconnect()
    logger.info("Redis pool closed")


app = FastAPI(lifespan=lifespan)


async def get_redis() -> redis.Redis:
    """Dependency para obtener cliente Redis."""
    return redis.Redis(connection_pool=redis_pool)


@app.get("/users/{user_id}")
async def get_user(user_id: int, r: redis.Redis = Depends(get_redis)):
    """Endpoint con caching."""
    cache_key = f"user:{user_id}"
    
    # Check cache
    cached = await r.get(cache_key)
    if cached:
        return {"source": "cache", "data": json.loads(cached)}
    
    # Fetch from DB (simulado)
    user = {"id": user_id, "name": f"User {user_id}"}
    
    # Cache result
    await r.setex(cache_key, 300, json.dumps(user))
    
    return {"source": "database", "data": user}


@app.delete("/cache/{key}")
async def invalidate_cache(key: str, r: redis.Redis = Depends(get_redis)):
    """Invalida entrada de cache."""
    deleted = await r.delete(key)
    return {"deleted": bool(deleted)}
```

---

## Async Redis

```python
# async_redis.py
"""Redis asíncrono para alto rendimiento."""
import asyncio
import redis.asyncio as redis
import logging

logger = logging.getLogger(__name__)


async def get_async_client() -> redis.Redis:
    """Crea cliente Redis asíncrono."""
    return await redis.from_url(
        "redis://localhost:6379",
        encoding="utf-8",
        decode_responses=True
    )


async def batch_operations():
    """Operaciones batch con pipeline."""
    client = await get_async_client()
    
    # Pipeline para múltiples operaciones
    async with client.pipeline(transaction=True) as pipe:
        for i in range(100):
            pipe.set(f"key:{i}", f"value:{i}")
            pipe.expire(f"key:{i}", 3600)
        
        results = await pipe.execute()
    
    logger.info(f"Executed {len(results)} operations")
    await client.close()


async def pub_sub_example():
    """Ejemplo de Pub/Sub."""
    client = await get_async_client()
    pubsub = client.pubsub()
    
    await pubsub.subscribe("notifications")
    
    async for message in pubsub.listen():
        if message["type"] == "message":
            logger.info(f"Received: {message['data']}")


# Ejecutar
asyncio.run(batch_operations())
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - Usar Redis con FastAPI
- [[AsyncIO Deep Dive]] - Programación asíncrona
- [[Microservices Patterns]] - Caching en microservicios
- [[Software Engineering]] - Índice principal

---

*"Redis: The speed of memory with the persistence of disk."*
