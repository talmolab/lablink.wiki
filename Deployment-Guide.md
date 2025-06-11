# Deployment Guide

## Via GitHub Actions

- `main` branch → deploys to **prod**
- `test` branch → deploys to **staging**
- Manual trigger (`workflow_dispatch`) → deploys to **dev**

## Terraform Variables

- `resource_suffix`: Determines environment label for naming/tagging resources.
- Automatically generates:
  - SSH key pair
  - Security group
  - EC2 instance
  - EIP and its association

## Outputs

- `ec2_public_ip`: IP of the allocator server
- `private_key_pem`: SSH key used for access (downloaded in CI)

## Manual Deployment (Local)

```bash
terraform init -backend-config=backend-dev.hcl -reconfigure
terraform apply -var="resource_suffix=dev"
```

Use `AWS_PROFILE` if switching credentials.
