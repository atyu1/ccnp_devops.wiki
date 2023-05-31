- Infrastructure manager
- Declarative - manage resources to achieve desired state
- Plan and config are separate operations
- To reach the goal, it runs the plan, plan is checking the current stage and create incremental plan 
- Supports dry-run to see proposed changes
- Modules keep resources and data
- Extendable by plug-ins to support more providers
- tracks the state and can dedect out of sync behaviour

# Architecture:
- Core 
  - statically compiled binary written in go
  - read and process the config files and modules
  - resource state management
  - creating resource graph for plans
  - plan execution
  - communication and plugin management
- Plugins
  - Written in go too
  - Addons to support communications with multiple providers
  - Like AWS, Cisco ACI, Openstack, Heroku, Azure, vmWare, ...

# Configuration Language
- Module = group of resoruces
- Resource = one element to create like router, vpc, network, instance, ...
- Resource is delcared in terraform file - extension .tf
- Syntax is HCL
  - Arguments = key value , variable
  - Blocks = containers for other content , inside {}

- Variables can be kept in special file .tfvars (templating option)
- We can access variables by: ${var.name} - replace name with attribue name from .tfvars
- mostly there is one variables.tf which defines the variable and .tfvars assign real value 
- local file terraform.tfstate keeps info about actual state and use this to create plans and find difference in later modifications (json file)

There are also additional ways of defining variables:

- Command line: Use the -var attribute in the command line. This flag will not save variables and they will need to be applied on every Terraform execution.
- Environment variables: Terraform will read any environment variables beginning with TF_VAR_name and will autopopulate variables.

# Data sources
- Defined instead of resource > data
- RO objects and just retrieve the value but does not change it and its managed by provider (not terraform)

# Dependencies
- terraform build dependencies automatically but this can overwrite it
- use depends_on = [ items ]

# Sequence of commands:
1. Init working directory: ```terraform init```
1. Create .tf modules and variable files
1. Validate config: ```terraform validate```
1. Generate and display the plan: ```terraform plan```
1. Execute the plan: ```terraform apply```
1. Delete the infra: ```terraform destroy```
1. Generate visual graph: ```terrafrom graph```
1. Show current state: ```terraform show```