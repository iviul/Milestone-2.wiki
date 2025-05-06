Terraform 

The project is structured into separate directories for AWS and GCP, both sharing a similar modular layout:

terraform/
├── README.md
├── aws/
│   ├── backend.tf
│   ├── main.tf
│   ├── provider.tf
│   ├── terraform.tfvars
│   ├── variables.tf
│   └── modules/
│       ├── db/
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   └── variables.tf
│       ├── instance/
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   └── variables.tf
│       └── network/
│           ├── main.tf
│           ├── outputs.tf
│           └── variables.tf
├── gcp/
│   ├── backend.tf
│   ├── main.tf
│   ├── provider.tf
│   ├── terraform.tfvars
│   ├── variables.tf
│   └── modules/
│       ├── db/
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   └── variables.tf
│       ├── instance/
│       │   ├── main.tf
│       │   ├── outputs.tf
│       │   └── variables.tf
│       └── network/
│           ├── main.tf
│           ├── outputs.tf
│           └── variables.tf

Each environment has its own terraform.tfvars file to provide cloud-specific variables. Terraform modules are reused for structure and scalability.

The Terraform configuration does not use root credentials. Instead, it uses dedicated service accounts or IAM users with limited and specific permissions, aligned to the principle of least privilege.

