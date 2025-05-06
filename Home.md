This project sets up a cloud infrastructure using **Terraform on both Google Cloud Platform (GCP) and Amazon Web Services (AWS)**. The infrastructure is designed to support the deployment of an application across two major cloud providers, ensuring redundancy, flexibility, and scalability.

Terraform is used as the Infrastructure as Code (IaC) tool to define and manage all cloud resources in a reproducible and automated way. The configuration is unified into a single codebase that simultaneously provisions infrastructure on both GCP and AWS.

All Terraform executions **are run under non-root IAM users/service accounts** with limited and specific permissions for security purposes. Root accounts are never used for Terraform automation.


