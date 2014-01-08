Building a base box is done via the _packer.io_ tool.

Packer.io has the concepts of a template defined in JSON which contains the following:

1. **builders** (e.g. _virtualbox-iso_) which are the types of images you can build.
2. **provisioners** (e.g. _shell_, which means shell scripts) which is how the image gets provisioned
3. **post-processors** (e.g. **TBA**) which allows you to do things like build a Vagrant box.

**NOTE** The builders typically download the iso files (e.g. Ubuntu + VirtualBox Guest definitions) from their respective websites into the `packer_cache` directory. We've therefore deliberately ignored that folder from Git.

# Inspect the template

This lets you know what builders, provisioners and post processors are available for a template. For example:

`packer inspect openjdk-development.json`

# Validate the template

This ensures that the template you have is correct for the version of Packer you are running, for example:

`packer validate openjdk-development.json`

## Optional: Alter the template

You can then alter the JSON template (e.g. _openjdk-development.json_) to alter the base virtual image.

# Build the image

The following command will run for sometime, creating brand new image(s) and provisioning them, for example:

`packer build -force -only=virtualbox-iso openjdk-development.json`

**NOTE**: `-force` forces the build (and overrides the old artifacts). <br />
**NOTE**: `packer build -only=<name of builder you want to build>` builds for that specific builder. <br />
**NOTE**: `packer build -except=<comma separated list of builders you want to exclude>` builds all builders excluding name builders.

## Debug

You can change the `"headless": true` to `"headless": false` inside the JSON to see what's happening on the guest O/S whilst it's building.

Back to [[Home]]