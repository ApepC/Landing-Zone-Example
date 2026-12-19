# Azure Hub-and-Spoke Landing Zone (Terraform)

[![Terraform CI](https://github.com/ApepC/Landing-Zone-Example/actions/workflows/terraform.yml/badge.svg)](https://github.com/ApepC/Landing-Zone-Example/actions/workflows/terraform.yml)
![Terraform](https://img.shields.io/badge/Terraform-1.6+-7B42BC?logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)

A small hub-and-spoke network on Azure, written in Terraform to practice AZ-104 networking,
compute, governance and monitoring.

A portfolio project by [ApepC](https://github.com/ApepC).

---

## What it deploys

| Area | Resources |
|---|---|
| **Hub network** | Virtual network with subnets for Azure Bastion, a future VPN gateway, and management |
| **Spoke network** | Virtual network with web and data subnets |
| **Peering** | Hub-to-spoke and spoke-to-hub peering with forwarded traffic allowed |
| **Secure access** | Azure Bastion with a public IP; VMs use SSH keys only |
| **Compute** | A jumpbox VM in the hub, and a web VM in the spoke that installs Nginx on first boot |
| **Network security** | NSG on the web subnet: HTTP/HTTPS from the internet, SSH only from Bastion, everything else denied |
| **Governance** | Azure Policy "Allowed locations" assigned to the spoke resource group |
| **Monitoring** | Log Analytics workspace, plus a CPU alert on the web VM that emails an action group |

---

## Deploy

You need Terraform 1.6+, the Azure CLI and an SSH key pair.

```bash
# 1. Sign in; azurerm 4.x needs the subscription ID
az login
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)

# 2. Set your values: alert email and SSH public key
cp terraform.tfvars.example terraform.tfvars

# 3. Initialize, review and deploy
terraform init
terraform plan
terraform apply
```

When it finishes, `terraform output` shows the web server's public IP. Browse to it to see
the Nginx welcome page, or connect to either VM through Bastion in the Azure portal.

Azure Bastion and the two VMs cost money while they run. Remove everything when you're done:

```bash
terraform destroy
```

---

## CI

`terraform.yml` runs `terraform fmt -check`, `terraform init -backend=false` and
`terraform validate` on every push and pull request. It needs no Azure account.

---

## Project structure

```
Landing-Zone-Example/
├── main.tf                   # all resources
├── variables.tf              # inputs, with SSH key validation
├── outputs.tf                # Bastion name, web IP, VM names, workspace ID
├── terraform.tfvars.example  # copy to terraform.tfvars
├── scripts/
│   └── install_nginx.sh      # runs on the web VM through the Custom Script extension
└── .github/workflows/
    └── terraform.yml         # format + validate
```

---

## License

[MIT](LICENSE)
