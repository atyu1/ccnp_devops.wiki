# Agent-based vs Agentless
- Agent-based require agent on host but it mostly provides more features
- Example: Chef, Puppet
- Agentless does not need agent, just master node from where it connects via common protocol, like ssh,snmp, netconf, RestAPI,...
- Example: Ansible
- Mix can have mostly some proxy agent which connect as agentless
- Example: Saltstack

# Config
- Mostly they use YAML or Tool specific

# IaC vs Config Manamgent
- Terraform help to work with infra and run images
- Not always possible to use pre-build images and we need to do post deployment config
- We can combine with Ansible to add day1 config

    Mutable infrastructure vs. immutable infrastructure

    Imperative vs. declarative

    Management: controller vs. controller-less

    Managed Nodes: agent vs. agentless