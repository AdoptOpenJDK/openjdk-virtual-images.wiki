You can then add the newly created box into Vagrant:

`vagrant box add 'openjdk-development' '<location of openjdk-development.box>' -f`

**NOTE** `-f` forces the override of the box if you had a previous version

### Initialise the box
**WARNING** This step will be going away as we will be providing a pre-built `Vagrantfile`

This creates the initial `Vagrantfile`.

`vagrant init 'openjdk-development'`

### Boot the box

`vagrant up`

### SSH into the box

`vagrant ssh`

You can login with the usual vagrant credentials of:

**Username:** `vagrant`<br>
**Password:** `vagrant`

### Shutdown the box

`vagrant halt`

### Re-(Provision) the box

If there was an error in the initial provisioning of the box (in our case from Chef) this will allow you to re-provision the Vagrant box after you fix the provisioner.

`vagrant provision`

### Destroy the box

This will remove the Vagrant box if you want to `vagrant up` from a completely clean state.

`vagrant destroy`

Back to [[Home]]