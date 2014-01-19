# OVERVIEW
## Goals
This document attempts to codify the design principles at work during the process of creating the OpenJDK virtual images infrastructure, and later any derivative projects (e.g. build farm). It also attempts to explain some of the design choices made during the evolution of this project. 

## Motivation
One of the main obstacles for new contributors to the OpenJDK project is setting up a consistent development environment under which OpenJDK will build. It often requires bleeding-edge tools and libraries which are seldom available as packages (for Linux systems) or pre-canned binary installers (OSX, Windows).

Those contributors who have enough knowledge to satisfy these dependencies and get to the point where OpenJDK builds will likely each end up with subtle differences in their development environments. These differences may be harmless in the general case, but may lead to difficult to reproduce bugs/behaviour, impeding collaboration between developers.

A proposed solution to these issues is for the OpenJDK project to produce, make available and maintain on an ongoing basis a standard build environment for the use of anyone wishing to contribute to the project. Hence a new contributor would have almost no prework to do before being able to modify OpenJDK and then build and test their changes.

## Requirements
### OS independence
Contributors should be able to set up the standard build environment under any operating system. _(Note: constrain to 64-bit only?)_

### Minimal prerequisite software
Contributors should have to install minimal software on their machines in order for the build environment to run.

### Customisability
Contributors who have slightly differing requirements/use cases should be able to take the base build environment and override/modify it to suit their needs.

### Field upgradeability
Many contributors will be unable to repeatedly download large files in order to obtain the latest revision of the build environment, due to bandwidth constraints and/or costs. It is therefore desirable for an instance of the build environment to be incrementally updated after its initial setup.

# Introduction
_(robbed from original home page)_
Adopt OpenJDK will provide a set of virtual images for various development efforts in the programme. These virtual images will typically be:

- A Linux O/S hosted on VirtualBox
- Be Stopped/started via Vagrant
- Have its Base attributes overridable by a Vagrantfile
- Have its software installed and configured via Chef
- The scope may expand to other Guest Operating Systems (e.g. Mac OS X) and Virtual Image containers (e.g. QEMU)