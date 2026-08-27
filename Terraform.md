# [Class Repo (AZ)](https://github.com/devclass1/azure-terraform-class)

# [Class Repo (AWS)](https://github.com/devclass1/aws-terraform)

# [Introduction to Terraform - From Zero to IaC](https://github.com/user-attachments/files/22309159/Module.1_.Introduction.to.Terraform.-.From.Zero.to.IaC.pdf)

# [Terraform AWS - Initial Configuration](https://github.com/ksarkar-devops/DevOps-Class-Documentation/wiki/Terraform-AWS-%E2%80%90-Initial-Configuration)

# [Terraform State Management for Azure](https://github.com/ksarkar-devops/DevOps-Class-Documentation/wiki/Terraform-State-Management-for-Azure)

# Labs:
1. AWS: Launch 2 VPCs, each having 1 subnet, each containing 1 instance. Make peering of the 2 VPCs. Test the connection from each instance to another.



Terraform Tutorial for Beginners

Are you looking for Terraform Tutorials? Are you a beginner in Azure and want to implement Terraform for your Azure Project? You are in the right place. Here, I am going to discuss how you can implement Infrastructure as Code (IaC) with Terraform for your Azure Infrastructure Project.

Table of Contents
- What is Terraform?
- What Is Infrastructure as Code (IaC)?
- Some IaC Tools
- A Brief History of Terraform
- What are the benefits of Terraform?
- Terraform Lifecycle
- Terraform Core Concepts
- How Terraform works?
- Terraform Configuration Files
- Brief description of each Terraform Configuration File
- Sample main.tf file to create a VNet in Azure Cloud

What is Terraform?
Terraform is a popular Infrastructure as Code (IaC) tool that simplifies the management of cloud infrastructure by automating resource deployment, configuration, and monitoring.

What Is Infrastructure as Code (IaC)?
Infrastructure as Code (IaC) is a software engineering approach that treats infrastructure as if it were code. It involves automating the management and provisioning of infrastructure resources, such as virtual machines, servers, networks, and storage, using software tools and programming languages.

In IaC, infrastructure resources are defined in a configuration file, just like software code, and this file is then used to provision the resources in a consistent and repeatable manner. Changes to the infrastructure are made by editing the configuration file, which can then be applied using the IaC tool.

IaC is beneficial because it enables the automation of infrastructure provisioning and management, reducing the potential for errors and making it easier to manage complex infrastructure. It also facilitates collaboration on infrastructure changes and allows for easier versioning and tracking of changes. Additionally, IaC allows for more efficient scaling of infrastructure resources and can help reduce costs by automating resource allocation and deallocation.

Some IaC Tools
1. Terraform: A popular IaC tool for cloud infrastructure management, supporting multiple cloud providers.
2. Ansible: A simple and agentless IaC tool that automates software deployment, configuration management, and orchestration.
3. Chef: An IaC tool that automates infrastructure management by defining infrastructure as code, using a domain-specific language.
4. Puppet: An IaC tool that automates the configuration and management of infrastructure resources, supporting multiple platforms and cloud providers.
5. CloudFormation: An IaC tool from Amazon Web Services that automates the provisioning and management of infrastructure resources on AWS.
6. SaltStack: An IaC tool that automates infrastructure management using a simple and flexible YAML-based language.
7. Pulumi: An IaC tool that enables the creation, deployment, and management of cloud infrastructure resources using popular programming languages.

A Brief History of Terraform
In 2011, Mitchell Hashimoto, the co-creator of HashiCorp Terraform, posted an article on Tumblr mentioning the need for an open-source, cloud-independent IaC solution. After three years without a solution, he decided to address the problem. In July 2014, Terraform 0.1, an open-source, cloud-agnostic infrastructure as code solution, was released. In 2017, the first major cloud partnership—with Microsoft—was announced.

Terraform was created to address the challenges of managing infrastructure in a cloud-based environment, which can be complex and time-consuming. The tool simplifies infrastructure management by automating the deployment, configuration, and monitoring of cloud resources.

Since its release, Terraform has gained popularity in the DevOps community and has become a standard tool for managing infrastructure resources in a cloud-based environment. It has continued to evolve and improve, with regular updates and enhancements that improve its functionality and usability.

What are the benefits of Terraform?
- Multi-Cloud Support: Terraform supports multiple cloud providers such as AWS, Azure, and Google Cloud Platform, allowing for seamless integration and management across different cloud environments.
- Infrastructure Versioning: Terraform allows for versioning of infrastructure changes, making it easy to track and manage infrastructure configurations over time.
- Automation: Terraform automates infrastructure provisioning and management, saving time and reducing the risk of human error.
- Consistency: Terraform ensures consistency in infrastructure configuration, reducing the risk of configuration drift and simplifying infrastructure management.
- Modular Architecture: Terraform’s modular architecture allows for easier management of complex infrastructure configurations, making it easier to maintain and update infrastructure resources.
- Collaboration: Terraform allows multiple team members to collaborate on infrastructure projects, enabling better communication and faster deployment of infrastructure changes.
- Resource Graph: Terraform’s resource graph provides a visual representation of infrastructure resources, making it easy to understand and manage complex infrastructure configurations.
- Reusability: Terraform modules can be reused across multiple infrastructure configurations, saving time and reducing duplication of effort.
- Scalability: Terraform supports the creation and management of large-scale infrastructure configurations, making it easy to scale infrastructure resources up or down as needed.
- Cost Optimization: Terraform can help optimize infrastructure costs by automating resource management and ensuring that resources are only provisioned when needed.

Terraform Lifecycle
The Terraform lifecycle consists of several stages that are followed when managing infrastructure as code. These stages are:

1. Initialization: The first stage of the lifecycle is initialization, where Terraform is initialized for a specific project or configuration. During this stage, Terraform installs any required plugins and sets up the initial state for the infrastructure configuration.
   Command: terraform init

2. Planning: In the planning stage, Terraform analyzes the configuration and generates an execution plan. This plan includes a list of changes that will be made to the infrastructure and any resources that will be created, modified, or deleted.
   Command: terraform plan

3. Execution: Once the plan is generated, the execution stage begins, where Terraform applies the changes to the infrastructure. During this stage, Terraform creates new resources, modifies existing resources, and removes resources that are no longer needed.
   Command: terraform apply

4. Verification: After the execution stage, Terraform verifies the changes that were made to the infrastructure. This includes checking the status of resources, ensuring that they are in the desired state, and validating any changes made to the infrastructure.
   Command: terraform show

For the complete tutorial and sample configuration files, visit: https://azuretraining.in/terraform-tutorial-for-beginners/
