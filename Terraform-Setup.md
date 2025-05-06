## Terraform 

The project is structured into separate directories for AWS and GCP, both sharing a similar modular layout:

![FileStructure](https://drive.google.com/file/d/1a1D4Jsbwy4bHU7SSHzvru-szNQaReNAR/view?usp=sharing)
![FileStructure](https://drive.google.com/file/d/1a1D4Jsbwy4bHU7SSHzvru-szNQaReNAR/view?usp=sharing)

Each environment has its own terraform.tfvars file to provide cloud-specific variables. Terraform modules are reused for structure and scalability.

The Terraform configuration does not use root credentials. Instead, it uses dedicated service accounts or IAM users with limited and specific permissions, aligned to the principle of least privilege.


***


## Step by Step Guide

**1. Go to the desired directory**

cd directory name

**2. Initialize Terraform**

terraform init

**3. Validate variables**

terraform validate

**4. Review the deployment plan**

terraform plan -var-file="terraform.tfvars" -out=tfplan

**5. Apply changes**

terraform apply tfplan

**6. Release infrastructure if necessary**

terraform destroy -var-file="terraform.tfvars"


***


**Note:**
* Do not use root access.

* Verify that service accounts have the required roles (compute.admin, storage.admin, etc.).

* If you are using a backend (e.g. for GCS or S3), make sure it is created and available before terraform init.
