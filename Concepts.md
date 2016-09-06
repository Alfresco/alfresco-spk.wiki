#### The Instance template

An Instance Template is a JSON file that includes all information to build an immutable image; it contains: 1. chef-alfresco configuration, using Chef attributes syntax; it also includes the list of recipes to invoke (run_list) 2. vagrant-packer configuration, using Packer syntax

Alfresco SPK provides a list of pre-defined instance-templates that are used by the sample stacks.

### Stack definitions
In every [stack example](https://github.com/Alfresco/alfresco-spk/tree/master/stacks) you will find the following items:
```
# Where the instance template is located
instance_template_path = "../instance-templates/community-allinone.json"

# chef-alfresco binary
cookbooks_url = "https://artifacts.alfresco.com/nexus/service/local/repositories/releases/content/org/alfresco/devops/chef-alfresco/0.6.20/chef-alfresco-0.6.20.tar.gz"

# chef-alfresco recipes to invoke
run_list = ["alfresco::default"]
```

Single-instance stacks - such as [Alfresco Community Allinone](https://github.com/Alfresco/alfresco-spk/tree/master/stacks/community-allinone.vagrant.rb) - are simpler to start with; if you're looking for multi-machine configurations, check [Alfresco Enterprise Clustered](https://github.com/Alfresco/alfresco-spk/tree/master/stacks/enterprise-clustered.vagrant.rb)
