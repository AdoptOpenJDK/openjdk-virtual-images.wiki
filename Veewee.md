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

# (Optional) veewee-to-packer
If you have Veewee templates you can export them to packer via:

```
sudo gem install veewee-to-packer
veewee-to-packer <definition.rb file for your template>
```

Back to [[Home]]