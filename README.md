# Terraform AWS EKS Infrastructure

Infraestrutura como código para cluster Kubernetes na AWS usando Terraform, desenvolvido durante o NLW Journey da Rocketseat.

## 🚀 Tecnologias

- **Terraform**: Infraestrutura como código
- **AWS**: Provedor de nuvem
- **EKS**: Elastic Kubernetes Service
- **VPC**: Virtual Private Cloud
- **S3**: Armazenamento para estado do Terraform

## 📁 Estrutura do Projeto

```
terraform-aws-eks/
├── modules/       # Módulos reutilizáveis
│   ├── vpc/      # Módulo de rede VPC
│   └── eks/      # Módulo do cluster EKS
├── main.tf        # Configuração principal
├── variables.tf   # Variáveis de entrada
└── .gitignore    # Arquivos ignorados pelo Git
```

## ⚙️ Configuração

1. Configure as credenciais da AWS:

```bash
aws configure
```

2. Inicialize o Terraform:

```bash
terraform init
```

3. Planeje a infraestrutura:

```bash
terraform plan
```

4. Aplique as mudanças:

```bash
terraform apply
```

## 🏗️ Recursos Criados

- **VPC**: Rede privada virtual
- **Subnets**: Sub-redes públicas e privadas
- **EKS Cluster**: Cluster Kubernetes gerenciado
- **Node Groups**: Grupos de nós para execução de pods

## 🔧 Variáveis Configuráveis

- `prefix`: Prefixo para nomes dos recursos
- `vpc_cidr_block`: Bloco CIDR da VPC
- `cluster_name`: Nome do cluster EKS
- `desired_size`: Número desejado de nós
- `max_size`: Número máximo de nós
- `min_size`: Número mínimo de nós

## 📝 Licença

Este projeto foi desenvolvido durante o NLW Journey da Rocketseat.
