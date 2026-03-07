# Redis Data Structures 🔴

> Estructuras de datos en Redis y patrones de uso.

---

## Estructuras

| Tipo | Comandos | Uso |
|------|----------|-----|
| **String** | GET, SET, INCR | Cache, counters |
| **Hash** | HGET, HSET, HGETALL | Objetos |
| **List** | LPUSH, RPOP, LRANGE | Queues, feeds |
| **Set** | SADD, SMEMBERS, SINTER | Tags, unique items |
| **Sorted Set** | ZADD, ZRANGE, ZRANK | Rankings, scores |
| **Stream** | XADD, XREAD, XRANGE | Event log |

---

## Python (redis-py)

```python
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# Strings
r.set('user:123:name', 'Richard', ex=3600)  # 1h TTL
r.get('user:123:name')
r.incr('page:views')

# Hash
r.hset('user:123', mapping={'name': 'Richard', 'email': 'r@example.com'})
r.hgetall('user:123')

# Sorted Set (leaderboard)
r.zadd('leaderboard', {'alice': 100, 'bob': 85, 'charlie': 92})
r.zrevrange('leaderboard', 0, 9, withscores=True)  # Top 10

# Pub/Sub
pubsub = r.pubsub()
pubsub.subscribe('notifications')
```

---

## Patrones

| Patrón | Implementación |
|--------|---------------|
| **Cache-Aside** | Check Redis → Miss → Query DB → Set Redis |
| **Rate Limiter** | INCR + EXPIRE |
| **Distributed Lock** | SET NX EX |
| **Session Store** | Hash con TTL |

---

## Conceptos Relacionados

- [[Django Caching]] - Django cache
- [[Connection Pool Management]] - Pools
- [[AWS DynamoDB]] - DynamoDB

---

*"Redis: not just a cache, a data structure server."*
