## Masterless puppet with librarian-puppet

We'll start with a masterless setup.  

I like to use [librarian-puppet](https://librarian-puppet.com/), a tool for managing puppet modules that make up a configuration.  Librarian-puppet helps me quickly setup the modules and structure I need to provision a system.

Once you have librarian-puppet installed , you can use it to create an initial Puppetfile:

```
root@cz:~# librarian-puppet init
      create  Puppetfile
```

Edit the file to include the name of the module and a link to the git repository

```
mod 'tlcowling-ssh', :git => 'https://github.com/tlcowling/puppet-ssh.git
```

Tell librarian-puppet to install dependencies (use the optional --verbose flag if you encounter and need to diagnose any issues).  Note: The directory from where you run this command will be where the puppet modules are installed.

```
librarian-puppet install
```

Now we can include the module in some puppet code

```
# /puppet/site.pp
include ssh
```

and then use puppet apply to initiate a masterless puppet run

```
puppet apply --modulepath=/puppet/modules /puppet/code/site.pp
```

You should see the catalog applied and you will have a managed ssh configuration.

Next up: [modifying the config](https://github.com/tlcowling/puppet-ssh/wiki/Modifying-Config)
