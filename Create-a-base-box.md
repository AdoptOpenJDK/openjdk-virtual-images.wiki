### Packer.io

**Creating the box**

**NOTE** The base definition downloads the iso files (Ubuntu + VirtualBox Guest definitions) from their respective websites into the `packer_cache` directory. We've therefore deliberately ignored that folder from Git.

**Inspect the template**

For example:

`packer inspect openjdk-development.json`

**Validate the template**

For example:

`packer validate openjdk-development.json`

**Optional: Alter the template**
You can then alter the openjdk-development.json to alter what the base box will be configured like.

**Build the box**

The following command will run for sometime, creating a brand new Ubuntu 13.10 Guest for VirtualBox and updating its various packages etc.

`packer build -force -only=virtualbox-iso openjdk-development.json`

**NOTE**: `packer build -only=<name of builder you want to build>` builds for that specific builder.
**NOTE**: `packer build -except=<comma separated list of builders you want to exclude>` builds all builders excluding name builders

### Veewee
**Creating the box**
Please note that the following commands have had veewee aliased (i.e. `sudo bundle exec veewee` is aliased to `sudo veewee`).

**NOTE** The base definition downloads the iso files (Ubuntu + VirtualBox Guest definitions) from their respective websites into the veewee/iso directory. We've therefore deliberately gitignored that folder.

**Define the box**
The following command defines a set of infrastructure scripts to create a new box based off the 'ubuntu-13.10-server-amd64' template.
 
`veewee vbox define 'openjdk-development' 'ubuntu-13.10-server-amd64'`

**Optional: Alter the definition files**
You can then alter the files in the definition/openjdk-development directory to alter what the base box will be configured like.

**Build the box**

The following command will run for sometime, creating a brand new Ubuntu 13.10 Guest for VirtualBox and updating its various packages etc.

`veewee vbox build --force --auto --nogui 'openjdk-development'`

**Validate the box**
veewee vbox validate 'openjdk-development'

**Export the box**
You can then export the box for normal Vagrant/VirtualBox usage:

`veewee vbox export 'openjdk-development'`

### Packer.io

**TODO**

### Manually
**NOTE:** This section has not been tested/verified

Follow the guides here:

1. http://docs-v1.vagrantup.com/v1/docs/base_boxes.html
1. https://github.com/fespinoza/checklist_and_guides/wiki/Creating-a-vagrant-base-box-for-ubuntu-12.04-32bit-server

Back to [[Home]]