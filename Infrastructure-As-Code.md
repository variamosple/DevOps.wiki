# Definition

Infrastructure as Code or IaC is the best practice that allows an organization or project to create the infrastructure of a software project based on templates or scripts that define the environment where the app will run.

# Infrastructure As Code Adoption Index

* **Minumun value:** 0

* **Max value:** 10

* **Increment:** 1.67

# IaC Best practices 

## Version Control Workflow
The control version workflow could be the same as the entire application. 
## Templates
Depending on the Cloud provider or the infrastructure, the template is chosen. For multi-cloud applications, the recommendation is to use a tool like Terraform that allows similarly managing any cloud provider. In addition, exist other technologies like ARM Templates and .bicep templates explicitly used with Microsoft Azure and Cloud Formation Templates used for Amazon.
It is recommended the use of Templates for IaC implementations rather than the use of scripts like PowerShell or manually performance in administrative cloud consoles for the following reasons:
* Templates are declarative
* Templates are not procedural

## Infraestructure Scripts
## IaC Pipeline
The IaC implementation of the infrastructure should be automatized, and one best practice to do this is to use multidisciplinary pipelines
## Configuration As Code
## Secrets Management.
## Code Analysis

This best practice consists in executing conde analysis to the infrastructure templates and scripts.

## Version Control

This best practice involves implementing semantic versioning and artifacts management to the infrastructure templates.

## IaC Declarative Approaches (New concept)

**Infrastructure First**

In this approach, the implementation of the infrastructure starts with the creation of the needed resources in a sandbox environment. The resources are created manually from Administration Panels. 
After the resources are created, we can generate the templates, and then stored them into code repositories, for a later updates.

**Model/Code First**

In this approach, the deployment of the infrastructure starts with the creation of the templates (.bicep, ARM, Cloud Formation, Terraform.. ), but applying the version control best practices. Once there is a stable version of the template, tested, verified, and deployed into a sandbox environment. The new template version is integrated into the production branches and deployed to the production environments.

# Tools
* ARM Templates
* .bicep templates
* GitHub Workflows
* Azure 
* PowerShell
* C4 Deployment Diagrams



