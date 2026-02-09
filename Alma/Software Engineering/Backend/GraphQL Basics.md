# GraphQL Basics 📊

> Query language para APIs.

---

## Schema

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}

type Query {
  user(id: ID!): User
  users: [User!]!
  posts: [Post!]!
}

type Mutation {
  createUser(name: String!, email: String!): User!
  createPost(title: String!, content: String!, authorId: ID!): Post!
}
```

---

## Strawberry (Python)

```python
import strawberry
from typing import List


@strawberry.type
class User:
    id: str
    name: str
    email: str
    
    @strawberry.field
    async def posts(self) -> List["Post"]:
        return await get_user_posts(self.id)


@strawberry.type
class Query:
    @strawberry.field
    async def user(self, id: str) -> User:
        return await get_user(id)
    
    @strawberry.field
    async def users(self) -> List[User]:
        return await get_all_users()


schema = strawberry.Schema(query=Query)
```

---

## FastAPI Integration

```python
from strawberry.fastapi import GraphQLRouter


graphql_app = GraphQLRouter(schema)
app.include_router(graphql_app, prefix="/graphql")
```

---

## Query

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    name
    email
    posts {
      title
    }
  }
}
```

---

## Conceptos Relacionados

- [[FastAPI Zero to Hero]] - REST
- [[API Design]] - Design
- [[DataLoader]] - N+1 solution
- [[Software Engineering]] - Índice

---

*"Ask for what you need."*
