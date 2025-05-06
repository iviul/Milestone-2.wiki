The infrastructure includes the following high-level components across both cloud providers:

### Common Components

* VPC (Virtual Private Cloud) / Networking setup

* Subnets (public and private)

* Compute resources (Virtual Machines/Instances)

* IAM roles and permissions

* Storage (Buckets on GCP and S3 on AWS)

* Cloud SQL for GCP, RDS for AWS

### Google Cloud Platform (GCP)

* Google Cloud Storage bucket for Terraform state

* Service account with required permissions (no root)

* Compute Engine instance(s)

* VPC with subnets in selected regions/zones

### Amazon Web Services (AWS)

* S3 bucket for Terraform state

* IAM user with limited access (no root)

* EC2 instance(s)

* VPC with subnets in selected regions/zones


Terraform uses provider-specific modules, and all state management is handled remotely with **backend.tf files.**

