
## Run a stack locally
```
git clone https://github.com/Alfresco/alfresco-spk.git
cd alfresco-spk/stacks/community-allinone
vagrant up
```
Browse [stacks](https://github.com/Alfresco/alfresco-spk/tree/master/stacks) folder and change `VAGRANT_VAGRANTFILE` to test the stack of your choice; to customize it, read more about `Stack definitions` below.

## Build an Image
```
git clone https://github.com/Alfresco/alfresco-spk.git
cd alfresco-spk/stacks/community-allinone
vagrant packer-build
```
This will build an Amazon AMI, but could also create an OVF, Vagrant .box or any other nature [supported by Packer](https://www.packer.io/docs/templates/builders.html)