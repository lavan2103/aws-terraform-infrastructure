# AWS Terraform Infrastructure

A reusable Terraform project that provisions:

- VPC
- Public subnet
- Internet gateway
- Route table
- Security group
- EC2 instance
- Terraform outputs

> This project can create billable AWS resources. Review `terraform plan` carefully and destroy resources after testing.

## Prerequisites

- Terraform 1.6+
- AWS CLI configured
- AWS account

## Usage

```bash
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Destroy resources:

```bash
terraform destroy
```

## Security

Replace `allowed_ssh_cidr` with your own public IP address followed by `/32`.
Never commit AWS credentials or `terraform.tfvars`.
