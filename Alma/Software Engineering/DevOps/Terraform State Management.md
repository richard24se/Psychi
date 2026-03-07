# Terraform State Management 📊

> Gestionar el estado de Terraform: remote backends, locking, workspaces.

---

## Remote Backend (S3)

```hcl
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

---

## Workspaces

```bash
terraform workspace list
terraform workspace new staging
terraform workspace select production

# Usar en config
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "production" ? "t3.large" : "t3.micro"
}
```

---

## State Commands

```bash
terraform state list                    # Listar recursos
terraform state show aws_instance.web   # Ver recurso
terraform state mv old.name new.name    # Mover/renombrar
terraform state rm aws_instance.web     # Remover del estado
terraform import aws_instance.web i-123 # Importar existente
```

---

## Conceptos Relacionados

- [[Terraform Modules]] - Modules
- [[GitOps Workflow]] - GitOps

---

*"State is Terraform's source of truth. Protect it."*
