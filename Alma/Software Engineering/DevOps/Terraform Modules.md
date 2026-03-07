# Terraform Modules 🏗️

> Infrastructure as Code con Terraform modules para infraestructura reutilizable.

---

## Estructura de Módulo

```
modules/
└── vpc/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md
```

---

## Module Básico

```hcl
# modules/vpc/variables.tf
variable "name" {
  description = "VPC name"
  type        = string
}

variable "cidr" {
  description = "CIDR block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "azs" {
  description = "Availability zones"
  type        = list(string)
}

# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block = var.cidr
  tags = { Name = var.name }
}

resource "aws_subnet" "public" {
  count             = length(var.azs)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.cidr, 8, count.index)
  availability_zone = var.azs[count.index]
  tags = { Name = "${var.name}-public-${count.index}" }
}

# modules/vpc/outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = aws_subnet.public[*].id
}
```

---

## Usar Módulo

```hcl
module "vpc" {
  source = "./modules/vpc"
  name   = "production"
  cidr   = "10.0.0.0/16"
  azs    = ["us-east-1a", "us-east-1b"]
}

module "vpc_staging" {
  source = "./modules/vpc"
  name   = "staging"
  cidr   = "10.1.0.0/16"
  azs    = ["us-east-1a"]
}
```

---

## Comandos

```bash
terraform init      # Descargar providers y modules
terraform plan      # Preview cambios
terraform apply     # Aplicar cambios
terraform destroy   # Destruir infraestructura
terraform state list  # Ver estado
```

---

## Conceptos Relacionados

- [[Terraform State Management]] - Estado
- [[Ansible Fundamentals]] - Config management
- [[GCP Cloud Run]] - GCP
- [[AWS Lambda Functions]] - Serverless

---

*"Terraform: declarative infrastructure that's reproducible."*
