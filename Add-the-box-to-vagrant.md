You can then add the newly created box into Vagrant:

`vagrant box add 'openjdk-development' '<location of openjdk-development.box>' -f`

**NOTE** `-f` forces the override of the box if you had a previous version

### Boot the box

Go to the _chef_ directory off the root of this project, that's where the default _Vagrantfile_ is.  In that directory execute:

`vagrant up`

### SSH into the box
Once the box has been provisioned you can SSH into it.

`vagrant ssh`

You can login with the credentials of:

**Username:** `openjdk`<br>
**Password:** `openjdk`

If you need to do something with sudo rights then use:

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