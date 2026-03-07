# gRPC Protocol 📡

> Remote Procedure Calls de alto rendimiento con Protocol Buffers.

---

## Protocol Buffers

```protobuf
syntax = "proto3";

service UserService {
  rpc GetUser (GetUserRequest) returns (UserResponse);
  rpc ListUsers (ListUsersRequest) returns (stream UserResponse);
  rpc CreateUser (CreateUserRequest) returns (UserResponse);
}

message GetUserRequest {
  string user_id = 1;
}

message UserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

---

## Python Server

```python
import grpc
from concurrent import futures
import user_pb2
import user_pb2_grpc

class UserServicer(user_pb2_grpc.UserServiceServicer):
    def GetUser(self, request, context):
        user = db.get_user(request.user_id)
        if not user:
            context.abort(grpc.StatusCode.NOT_FOUND, "User not found")
        return user_pb2.UserResponse(id=user.id, name=user.name, email=user.email)

server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
user_pb2_grpc.add_UserServiceServicer_to_server(UserServicer(), server)
server.add_insecure_port('[::]:50051')
server.start()
```

---

## gRPC vs REST

| Feature | gRPC | REST |
|---------|------|------|
| Protocol | HTTP/2 | HTTP/1.1+ |
| Format | Protobuf (binary) | JSON (text) |
| Speed | Faster | Slower |
| Streaming | Bidirectional | SSE only |
| Code gen | ✅ | OpenAPI |
| Browser | Limited | ✅ Native |

---

## Conceptos Relacionados

- [[Microservices Patterns]] - Microservices
- [[GraphQL Fundamentals]] - GraphQL
- [[API Security]] - API security

---

*"gRPC: APIs at the speed of binary."*
