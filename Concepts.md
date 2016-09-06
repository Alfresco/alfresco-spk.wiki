## What is an Instance template

An Instance Template is a JSON file that includes all information to build an immutable image; it contains: 1. chef-alfresco configuration, using Chef attributes syntax; it also includes the list of recipes to invoke (run_list) 2. vagrant-packer configuration, using Packer syntax

Alfresco SPK provides a list of pre-defined instance-templates that are used by the sample stacks.

