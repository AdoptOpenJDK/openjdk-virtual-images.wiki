Welcome to the openjdk-virtual-images wiki!

# WARNING

The instructions in this document have not been verified yet, we still need to build some virtual images to prove the instructions!

# Introduction

Adopt OpenJDK will provide a set of virtual images for various development efforts in the programme. These virtual images will typically be:

1. A Linux O/S hosted on _VirtualBox_
1. Be Stopped/started via _Vagrant_
1. Have its Base attributes overridable by a _Vagrantfile_
1. Have its software installed and configured via _Chef_

The scope may expand to other Guest Operating Systems (e.g. Mac OS X) and Virtual Image containers (e.g.)

# [[Types of Virtual Images]]

There are several virtual images we aim to provide:

1. [[OpenJDK 8/9 Development Image]]
1. BuildFarm Node (**TBA**)

Back to [[Home]]

# Initial Setup
There is some initial setup you need to start with.

1. [[VirtualBox]]
1. [[Vagrant]]
1. [[Packer.io]] & [[Veewee]] **TODO Veewee will be deprecated**

# Creating a new Virtual Image

In order to create new virtual images for the Adopt OpenJDK programme you need to follow these broad steps (detailed instructions follow):

1. [[Create a Base Box]] - via Packer.io/Veewee (**TODO** Veewee to be deprecated)
1. Add the box to Vagrant
1. Export the box to virtual image (VirtualBox or other Virtual Image container)
1. Create/Update the Vagrantfile
1. Upload the virtual image and the Vagrantfile to the Adopt OpenJDK GitHub repo / webserver (**TBA**)
1. Create/Update the Chef Cookbooks and Recipes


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