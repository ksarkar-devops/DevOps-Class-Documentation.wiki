Welcome to Module 1: Introduction to Terraform - From Zero to IaC.
These notes will provide you with a structured and thorough introduction to Terraform, a widely adopted Infrastructure as Code (IaC) tool. By the end of this module, you will understand what Terraform is, why it exists, its key components, and how to write and execute a simple Terraform configuration.

---

## 1. The Evolution to Infrastructure as Code (IaC)

### 1.1 Before IaC: Manual Provisioning

Traditionally, infrastructure was built manually:

- Buying/racking physical servers.
- Installing OS, patching, configuring networking.
- Copy-pasting scripts across environments.

**Problems:**

- **Slow:** Hours or days to stand up systems.
- **Inconsistent:** "Works on my machine" issues.
- **Error-prone:** Manual clicks in a console lead to configuration drift.

### 1.2 Configuration Management Era

Tools like Ansible, Puppet, and Chef automated configuration of already-provisioned servers.
But there was still a gap: who provisions the infrastructure itself?

**Example:** Ansible can install Nginx on a server, but where does the server come from? You still had to create it manually via AWS console or CLI.

### 1.3 Birth of Infrastructure as Code

IaC tools like Terraform and CloudFormation (AWS-native) emerged to solve this gap:

- Define infrastructure (VMs, networks, load balancers, databases, etc.) in code.
- **Declarative:** *This is what I want*, not *These are the steps to get there.*
- **Immutable approach:** Recreate instead of mutate servers → consistency and reliability.
- Repeatable, version-controlled, collaborative infrastructure.

Think of IaC as "treating infrastructure like application code":
- Code stored in Git.
- Reviewed, tested, deployed via CI/CD pipelines.
- Rollbacks by rolling back code.

---

## 2. Introduction to Terraform

### 2.1 What Is Terraform?

- Created by HashiCorp in 2014.
- An open-source Infrastructure as Code tool that allows you to define and provision infrastructure across multiple cloud providers and services.
- Written in Go, configuration in HCL (HashiCorp Configuration Language), a human-friendly declarative syntax.

### 2.2 Why Terraform?

- **Cloud-agnostic:** Works with AWS, Azure, GCP, VMware, Kubernetes, and 1000s of providers.
- **Declarative:** You state the desired end state of infrastructure.
- **Execution planning:** `terraform plan` shows you what will change before it is applied.
- **State management:** Keeps track of what it created (so it knows how to update/destroy resources).
- **Modular and reusable:** Configurations can be broken into modules.

### 2.3 Terraform vs. Other IaC Tools

| Tool | Scope | Approach | Notes |
|---|---|---|---|
| Terraform | Multi-cloud provisioning | Declarative | Best for infra provisioning |
| AWS CloudFormation | AWS-only provisioning | Declarative | AWS-native, limited scope |
| Ansible | Config management & some provisioning | Procedural + Declarative | Better at software configuration, not infra lifecycle |
| Pulumi | Multi-cloud | Imperative (code in JS/Python/etc.) | Code-heavy vs Terraform's declarative HCL |

---

## 3. Core Concepts in Terraform

### 3.1 Providers

Plugins that let Terraform interact with APIs of cloud providers or services.
Example: AWS, Azure, Kubernetes, GitHub.
Defined in code:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

### 3.1 Resources

The fundamental building blocks: represent things like EC2 instances, S3
buckets, databases, etc.

```hcl
resource "aws_instance" "example" {
  ami = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```


terraform-hello/  
├── [main.tf](./main.tf)  
├── [variables.tf](./variables.tf)  
└── [outputs.tf](./outputs.tf)
