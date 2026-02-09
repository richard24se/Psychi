# gRPC Python 🚀

> Remote procedure calls de alto rendimiento.

---

## Proto Definition

```protobuf
// users.proto
syntax = "proto3";

package users;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (Empty) returns (stream User);
  rpc CreateUser (CreateUserRequest) returns (User);
}

message User {
  string id = 1;
  string name = 2;
  string email = 3;
}

message GetUserRequest {
  string id = 1;
}

message CreateUserRequest {
  string name = 1;
  string email = 2;
}

message Empty {}
```

---

## Generate Code

```bash
pip install grpcio grpcio-tools

python -m grpc_tools.protoc \
  -I. \
  --python_out=. \
  --grpc_python_out=. \
  users.proto
```

---

## Server

```python
import grpc
from concurrent import futures
import users_pb2
import users_pb2_grpc


class UserServicer(users_pb2_grpc.UserServiceServicer):
    def GetUser(self, request, context):
        user = db.get_user(request.id)
        return users_pb2.User(
            id=user["id"],
            name=user["name"],
            email=user["email"]
        )


def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    users_pb2_grpc.add_UserServiceServicer_to_server(UserServicer(), server)
    server.add_insecure_port('[::]:50051')
    server.start()
    server.wait_for_termination()
```

---

## Client

```python
import grpc
import users_pb2
import users_pb2_grpc


channel = grpc.insecure_channel('localhost:50051')
stub = users_pb2_grpc.UserServiceStub(channel)

response = stub.GetUser(users_pb2.GetUserRequest(id="123"))
print(response.name)
```

---

## Conceptos Relacionados

- [[Microservices Patterns]] - Communication
- [[Protocol Buffers]] - Serialization
- [[REST vs gRPC]] - Comparison
- [[Software Engineering]] - Índice

---

*"Faster than REST, stricter than JSON."*
