# Contract Testing 📜

> Validar contratos entre servicios.

---

## Concepto

```
┌─────────────────────────────────────────────────────────────────┐
│                    Contract Testing                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Consumer ────→ Contract ←──── Provider                         │
│                    │                                            │
│            "I expect GET /users                                 │
│             to return {id, name}"                               │
│                                                                  │
│  Consumer tests:    Provider tests:                             │
│  Mocks provider     Verifies contract                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Pact

```python
from pact import Consumer, Provider


pact = Consumer('UserService').has_pact_with(
    Provider('APIGateway'),
    pact_dir='./pacts'
)


@pytest.fixture
def pact_session():
    pact.start_service()
    yield pact
    pact.stop_service()


def test_get_user(pact_session):
    # Define expected interaction
    pact_session.given('a user exists') \
        .upon_receiving('a request for user') \
        .with_request('GET', '/users/1') \
        .will_respond_with(200, body={
            'id': '1',
            'name': 'John'
        })
    
    with pact_session:
        # Make actual request to mock
        response = requests.get(pact.uri + '/users/1')
        assert response.json()['name'] == 'John'
```

---

## Provider Verification

```python
from pact import Verifier


def test_provider_honors_contract():
    verifier = Verifier(provider='APIGateway', provider_base_url='http://localhost:8000')
    
    output, logs = verifier.verify_pacts(
        pact_dir='./pacts',
        provider_states_setup_url='http://localhost:8000/_pact/setup'
    )
    
    assert output == 0
```

---

## vs Integration Tests

| Contract | Integration |
|----------|-------------|
| Fast, isolated | Slow, real services |
| Tests interface | Tests behavior |
| Runs independently | Needs all services |

---

## Conceptos Relacionados

- [[Integration Testing]] - Integration
- [[Microservices Patterns]] - Services
- [[API Versioning]] - Versioning
- [[Software Engineering]] - Índice

---

*"Agree on the contract, test independently."*
