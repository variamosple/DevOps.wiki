# Definition

Infrastructure as Code or IaC is the best practice that allows an organization or project to create the infrastructure of a software project based on templates or scripts that define the environment where the app is going to run.

# Infrastructure As Code Adoption Index

* **Minumun value:** 0

* **Max value:** 10

* **Increment:** 1.67

# IaC Best practices 

## Version Control Workflow
The control version workflow could be the same as the entire application. 
## Templates
Depending on the Cloud provider or the infrastructure the kind of template is choused. For multi-cloud applications, the recommendation is to use a tool like Terraform, that allows managing any cloud provider in a similar way. Exist other technologies like ARM Templates and .bicep templates used specifically with Microsoft Azure, and Cloud Formation Templates used for Amazon.
It is recommended the use of Templates for IaC implementations rather than the use of scripts like PowerShell or manually implementation in administrative cloud consoles for the next reasons:
* Templates are declarative
* Templates are not procedural


## Infraestructure Scripts
## IaC Pipeline
The IaC implementation of the infrastructure should be automatized, and one best practice to do this is to use multidisciplinary pipelines
## Configuration As Code
## Secrets Management.

# Tools
* ARM Templates
* .bicep templates
* GitHub Workflows
* Azure 
* PowerShell
* C4 Deployment Diagrams



