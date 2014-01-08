Building a base box is done via the _packer.io_ tool.

**NOTE** The base definition downloads the iso files (Ubuntu + VirtualBox Guest definitions) from their respective websites into the `packer_cache` directory. We've therefore deliberately ignored that folder from Git.

# Inspect the template

This lets you know what builders (e.g. virtual-box-iso, vmware-iso) and processors are available. For example:

`packer inspect openjdk-development.json`

# Validate the template

For example:

`packer validate openjdk-development.json`

## Optional: Alter the template
You can then alter the openjdk-development.json to alter what the base box will be configured like.

# Build the box

The following command will run for sometime, creating a brand new Ubuntu 13.10 Guest for VirtualBox and updating its various packages etc.

`packer build -force -only=virtualbox-iso openjdk-development.json`

**NOTE**: `packer build -only=<name of builder you want to build>` builds for that specific builder.
**NOTE**: `packer build -except=<comma separated list of builders you want to exclude>` builds all builders excluding name builders

Back to [[Home]]