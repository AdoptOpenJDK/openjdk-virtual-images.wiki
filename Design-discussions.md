# OVERVIEW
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

# Design overview
The OpenJDK virtual images project aims to make available the following to end users:

- A standard Linux development environment encapsulated within a virtual machine image.
    - Note that while VMs providing other OSes may be provided in future, this is not an initial goal. 

In order to provide this environment, the following components will be developed:

- A means of producing a consistent, minimal Linux installation within a virtual machine container.
- A Vagrantfile wrapping the machine image, allowing various properties of the virtual machine to be modified by individual contributors to suit their needs.
- A published set of configuration management manifests which, when applied to the base image mentioned above, will result in a fully functional development environment within which it is possible to modify, build and test the OpenJDK project.

# Introduction  
_(robbed from original home page)_
Adopt OpenJDK will provide a set of virtual images for various development efforts in the programme. These virtual images will typically be:

- A Linux O/S hosted on VirtualBox
- Be Stopped/started via Vagrant
- Have its Base attributes overridable by a Vagrantfile
- Have its software installed and configured via Chef
- The scope may expand to other Guest Operating Systems (e.g. Mac OS X) and Virtual Image containers (e.g. QEMU)