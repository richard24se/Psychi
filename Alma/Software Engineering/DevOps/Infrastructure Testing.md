# Infrastructure Testing 🧪

> Testing de infraestructura: Terratest, InSpec, molecule.

---

## Terratest (Go)

```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestVPC(t *testing.T) {
    opts := &terraform.Options{
        TerraformDir: "../modules/vpc",
        Vars: map[string]interface{}{
            "name": "test-vpc",
            "cidr": "10.0.0.0/16",
        },
    }
    defer terraform.Destroy(t, opts)
    terraform.InitAndApply(t, opts)
    
    vpcID := terraform.Output(t, opts, "vpc_id")
    assert.NotEmpty(t, vpcID)
}
```

---

## Molecule (Ansible Testing)

```bash
pip install molecule molecule-docker

# Crear escenario
molecule init scenario --driver-name docker

# Ejecutar tests
molecule test
# create → converge → verify → destroy
```

```yaml
# molecule/default/molecule.yml
platforms:
  - name: instance
    image: ubuntu:22.04
verifier:
  name: ansible
```

---

## InSpec (Compliance)

```ruby
# Verificar que nginx está instalado y corriendo
describe package('nginx') do
  it { should be_installed }
end

describe service('nginx') do
  it { should be_running }
end

describe port(80) do
  it { should be_listening }
end
```

---

## Conceptos Relacionados

- [[Terraform Modules]] - Terraform
- [[Ansible Fundamentals]] - Ansible
- [[Go Testing]] - Testing en Go

---

*"Test your infrastructure like you test your code."*
