You can then add the newly created box into Vagrant:

`vagrant box add 'openjdk-development' '<location of openjdk-development.box>' -f`

**NOTE** `-f` forces the override of the box if you had a previous version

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

Back to [[Home]]