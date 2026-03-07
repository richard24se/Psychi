# GraphQL Fundamentals 📊

> GraphQL: query language para APIs.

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
  users(limit: Int = 10): [User!]!
}

type Mutation {
  createUser(name: String!, email: String!): User!
  updateUser(id: ID!, name: String): User!
}
```

---

## Client (Apollo)

```tsx
import { useQuery, useMutation, gql } from '@apollo/client';

const GET_USERS = gql`
  query GetUsers($limit: Int) {
    users(limit: $limit) {
      id
      name
      email
      posts { title }
    }
  }
`;

function UserList() {
  const { data, loading, error } = useQuery(GET_USERS, { variables: { limit: 10 } });
  if (loading) return <Spinner />;
  return data.users.map(u => <UserCard key={u.id} user={u} />);
}
```

---

## GraphQL vs REST

| Aspecto | REST | GraphQL |
|---------|------|---------|
| Over-fetching | ✅ Común | ❌ Solo lo que pides |
| Endpoints | Múltiples | Uno (/graphql) |
| Versioning | v1, v2 | Schema evolution |
| Caching | HTTP native | Custom (Apollo) |
| Learning curve | Baja | Media |

---

## Conceptos Relacionados

- [[API Integration Patterns]] - Frontend APIs
- [[Django REST Framework]] - REST
- [[Flask RESTful APIs]] - Flask REST

---

*"Ask for what you need, get exactly that."*
