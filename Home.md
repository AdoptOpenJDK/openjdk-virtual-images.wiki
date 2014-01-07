Welcome to the openjdk-virtual-images wiki!

# WARNING

The instructions in this document have not been verified yet, we still need to build some virtual images to prove the instructions!

# Introduction

Adopt OpenJDK will provide a set of virtual images for various development efforts in the programme. These virtual images will be:

1. A Linux O/S hosted on VirtualBox
1. Stopped/started via Vagrant
1. Base attributes overridable by a Vagrantfile
1. Software installed and configured via Chef

# Types of Virtual Images

There are several types of environment we aim to provide:

## OpenJDK 8/9 Development Image

This virtual image has the following attributes:

* Linux O/S - Ubuntu 13-10 64bit
* 2GB RAM
* 20GB HDD
* With a GUI (Unity)
* 1 CPU is enabled

It will have the following software installed on it:

* OpenJDK Source code from jdk8/tl and/or jdk9 forests
* jtreg
* Eclipse and/or Netbeans
* TODO

## BuildFarm Node

TODO

# Initial Setup
There is some initial setup you need to start with.

## VirtualBox

VirtualBox is a popular virtual image container, Install the package for your O/S from https://www.virtualbox.org/

## Vagrant

Vagrant is a command line based tool to stop/start/configure pre-built virtual images. In particular it has strong compatibility with VirtualBox and allows end users to provide a Vagrantfile to override some basic attributes (RAM, # of CPUs etc).

### Mac OS X
Install Vagrant through the native Mac installer at http://www.vagrantup.com.

### Linux
**Debian Based**
Install from the command line:
	
`sudo apt-get install vagrant`

## Packer.io
Veewee is a Python based framework to assist you in creating base box images for use by VirtualBox (and other virtual image containers).

See https://packer.io/ for full details on how to install and run this framework. 

### (Optional) veewee-to-packer
If you have Veewee templates you can export them to packer via:

```
sudo gem install veewee-to-packer
veewee-to-packer <definition.rb file for your template>
```

### Download
Download packer for your O/S from http://www.packer.io/downloads.html

### Install
Install packer for your O/S by following http://www.packer.io/intro/getting-started/setup.html



## Veewee
Veewee is a Ruby based framework to assist you in creating base box images for use by VirtualBox (and other virtual image containers).

See https://github.com/jedi4ever/veewee for full details on how to install and run this framework. 

### Mac OS X
You'll need to install Ruby and the gems packaging system (veewee is a Ruby gem). You can install Ruby and gems via Macports or Homebrew, then execute:

`sudo gem install bundler`

### Linux

You'll need to install Ruby and the gems packaging system (veewee is a Ruby gem).

**Debian Based**
**TODO**, then execute:

`sudo gem install bundler`

### Bundler gem
You may also need to install the bundler gem manually as well before using the veewee gem, e.g.:

`sudo gem install bundler`

### (Optional) Vagrant plugin

**WARNING:** This does not work correctly at time of writing (Expected subcommands don't appear)

You can also optionally install Veewee as a Vagrant plugin, e.g:

`sudo vagrant plugin install veewee`

# Creating a new Virtual Image

In order to create new virtual images for the Adopt OpenJDK programme you need to follow these broad steps (detailed instructions follow):

1. Create a Base Box (via Veewee/Packer.io)
1. Add the box to Vagrant
1. Export the box to virtual image (VirtualBox or other Virtual Image container)
1. Create/Update the Vagrantfile
1. Upload the virtual image and the Vagrantfile to the Adopt OpenJDK GitHub repo / webserver (**TBA**)
1. Create/Update the Chef Cookbooks and Recipes

## 1. Create a Base Box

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

## 2. Add the box to Vagrant
You can then add the newly created box into Vagrant:

`vagrant box add 'openjdk-development' '<location of openjdk-development.box>'`

### Initialise the box
This creates the initial `Vagrantfile`.

`vagrant init 'openjdk-development'`

### Boot the box

`vagrant up`

### SSH into the box

`vagrant ssh`

You can login with the usual vagrant credentials of:

**Username:** `vagrant`
**Password:** `vagrant`

## 3. Upload the Base Box
**TODO**

## 4. Create/Update the Vagrantfile

The `Vagrantfile` controls how the Virtual Image will be resourced (e.g. amount of RAM, how the networking will be bridged etc). It's a good idea to provide a basic one that will cover most users and we'll allow other users to Pull Request new ones in for different use cases (i.e. For hosts with different performance characteristics).

## 5. Create/Update the Chef Cookbooks/Recipes

Adopt OpenJDK has a Chef server that hosts the Chef Cookbooks/Recipes for the various virtual images.  These Cookbooks/Recipes are developed here: TBA and are managed in part through Librarian

# Using the Virtual Image

End users can download the virtual image and fire it up for their development needs, but first they need to install Vagrant and/or VirtualBox.

**TODO**