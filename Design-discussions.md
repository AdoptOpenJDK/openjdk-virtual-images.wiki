# INTRODUCTION
## Goals
This document attempts to codify the design principles at work during the process of creating the OpenJDK virtual images infrastructure, and later any derivative projects (e.g. build farm). It also attempts to explain some of the design choices made during the evolution of this project. 

## Motivation
One of the main obstacles for new contributors to the OpenJDK project is setting up a consistent development environment under which OpenJDK will build. It often requires bleeding-edge tools and libraries which are seldom available as packages (for Linux systems) or pre-canned binary installers (OSX, Windows).

Those contributors who have enough knowledge to satisfy these dependencies and get to the point where OpenJDK builds will likely each end up with subtle differences in their development environments. These differences may be harmless in the general case, but may lead to difficult to reproduce bugs/behaviour, impeding collaboration between developers.

The proposed solution to these issues is for the OpenJDK project to produce, make available and maintain on an ongoing basis a standard build environment for the use of anyone wishing to contribute to the project. Hence a new contributor would have almost no prework to do before being able to modify OpenJDK and then build and test their changes.

## Requirements
### OS independence
Contributors should be able to set up the standard build environment under any operating system. _(Note: constrain to 64-bit only?)_

### Minimal prerequisite software
Contributors should have to install minimal software on their machines in order for the build environment to run.

### Customisability
Contributors who have slightly differing requirements/use cases should be able to take the base build environment and override/modify it to suit their needs.

### Field upgradeability
Many contributors will be unable to repeatedly download large files in order to obtain the latest revision of the build environment, due to bandwidth constraints and/or costs. It is therefore desirable for an instance of the build environment to be incrementally updated after its initial setup.

# DESIGN OVERVIEW
The OpenJDK virtual images project aims to make available the following to end users:

- A standard Linux development environment encapsulated within a virtual machine image.
    - Note that while VMs providing other OSes may be provided in future, this is not an initial goal. 

In order to provide this environment, the following components will be developed:

- A means of producing a consistent, minimal Linux installation within a virtual machine container.
- A Vagrantfile wrapping the machine image, allowing various properties of the virtual machine to be modified by individual contributors to suit their needs.
- A published set of configuration management manifests which, when applied to the base image mentioned above, will result in a fully functional development environment within which it is possible to modify, build and test the OpenJDK project.

# DESIGN DETAIL
We now proceed to discuss the various components in some detail, specifying technologies/platforms where appropriate.

## Base image
### Operating system
Ubuntu has been chosen as the base operating system upon which the development containers will be built. It is a commercially developed, freely available Linux distribution with a predictable and relatively frequent release cycle.

* Discussion point: current base image in repo is based on 13.10. Any objection to using 13.04 (LTS), for predictability of base image upgrade?

### Image build
[Packer][packer] is a tool used to create identical machine images for multiple platforms from a single source configuration.

Packer can produce machine images for several platforms, including Virtualbox, Qemu and Openstack. This target independence means that the same Packer configuration file can be used to provision the development/build environment on host platforms other than the one chosen by the OpenJDK infrastructure team, if required.

## Virtual machine
### Hypervisor
[VirtualBox][vbox] has been chosen as the hypervisor which the OpenJDK development image will target. It is freely available, open souce, and is supported on several host operating systems including Linux, Windows and OSX.

### VM Manager
While users may choose to run the provided VirtualBox image directly, the preferred and supported method for running the development/build VMs will be through the use of [Vagrant][vagrant].

Vagrant is intended to provide an abstraction layer on top of a hypervisor. The particular benefits it brings to this project are:

* VM image management: developers need not worry about maintaing a snapshot of a "known good" VM. If the development VM is modified so as to make it unusable for development, Vagrant enables sers to quickly revert to the base image provided.
* Host/guest integration: one of Vagrant's key features are [synced folders][vagrantsync], which provide a simple way of making files available across both the host and guest operating systems.
    * Note: worth investigating setting up a separate /openjdk shared folder, to avoid people accidentallying the Vagrantfile?

## Development environment
### OS configuration management
The base image will be provisioned using [Puppet][puppet], an open-source, declarative configuration management system with good support for a variety of operating systems/distributions, including Ubuntu.

A declarative configuration management system is preferable for base image installation, as it enables manifest maintainers to simply express the final intended state, rather than needing to write manifests which manage individual state transitions.

In particular, the base image will make use of Packer's [puppet-masterless][packer-puppet] provisioner.

### Build tools configuration management
The [current manifests][chefbuild] for provisioning the build environment are written as [Chef][chef] cookbooks. Chef is an open-source, imperative configuration management system.

It would be preferable to have a single configuration management system for both the base VM operating system as well as provisioning the OpenJDK build/development environment. Once the base image can be reliably and deterministically provisioned and distributed, the possibility of collapsing down to a single configuration management system will be investigated in further detail.

### Regular updates
The VM image will be configured to periodically check out and apply the latest operating system and build environment manifests from the OpenJDK infrastructure github repository.

For each of these manifests, there will be at least 2 branches; `stable` and `testing`. Virtual machines will by default be configured to retrieve and apply manifests from the `stable` branches. Proposed changes to the build environment will always be merged into the `testing` branch and tested by the OpenJDK developers/willing volunteers before being merged into `stable` for general release.

# Introduction
_(robbed from original home page)_
Adopt OpenJDK will provide a set of virtual images for various development efforts in the programme. These virtual images will typically be:

- A Linux O/S hosted on VirtualBox
- Be Stopped/started via Vagrant
- Have its Base attributes overridable by a Vagrantfile
- Have its software installed and configured via Chef
- The scope may expand to other Guest Operating Systems (e.g. Mac OS X) and Virtual Image containers (e.g. QEMU)

[packer]: http://packer.io
[vbox]: https://www.virtualbox.org/
[vagrant]: http://www.vagrantup.com/
[vagrantsync]: http://docs.vagrantup.com/v2/synced-folders/index.html
[puppet]: http://puppetlabs.com/puppet/what-is-puppet
[chefbuild]: https://github.com/adoptopenjdk/openjdk-chef-build
[chef]: http://www.getchef.com/chef/
[packer-puppet]: http://www.packer.io/docs/provisioners/puppet-masterless.html