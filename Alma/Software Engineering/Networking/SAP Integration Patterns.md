# SAP Integration Patterns 🏢

> Integración con SAP: RFC, BAPI, IDoc, OData.

---

## Métodos de Integración

| Método | Protocolo | Uso |
|--------|-----------|-----|
| **RFC** | SAP proprietary | Function calls |
| **BAPI** | RFC-based | Business API |
| **IDoc** | EDI-like | Async documents |
| **OData** | REST/HTTP | Modern APIs |
| **ABAP Cloud** | REST | S/4HANA Cloud |

---

## PyRFC (Python → SAP)

```python
from pyrfc import Connection

conn = Connection(
    ashost='sap-server.example.com',
    sysnr='00',
    client='100',
    user='SAP_USER',
    passwd='password',
)

# Call BAPI
result = conn.call('BAPI_CUSTOMER_GETLIST',
    IDRANGE=[{'SIGN': 'I', 'OPTION': 'BT', 'LOW': '0001000000', 'HIGH': '0001999999'}],
    MAXROWS=100,
)

for customer in result['ADDRESSDATA']:
    print(f"{customer['CUSTOMER']}: {customer['NAME']}")

conn.close()
```

---

## OData API (S/4HANA)

```python
import requests

base_url = "https://sap-server.example.com/sap/opu/odata/sap"

# Read sales orders
response = requests.get(
    f"{base_url}/API_SALES_ORDER_SRV/A_SalesOrder",
    auth=('user', 'password'),
    params={'$top': 10, '$filter': "SalesOrderType eq 'OR'"},
    headers={'Accept': 'application/json'},
)

orders = response.json()['d']['results']
```

---

## Conceptos Relacionados

- [[REST API Design Best Practices]] - REST APIs
- [[Data Pipeline Patterns]] - ETL from SAP
- [[Apache Kafka Fundamentals]] - SAP + Kafka

---

*"SAP: the backbone of enterprise."*
