The general principle when modifying config is to use hiera and the param lookup convention.

## Examples

### Masterless Puppet with Hiera to change server config

We'll start with a simple no-op change to demonstrate the hiera approach.  Using a location specified in the default hiera.yaml

```
# /puppet/hiera.yaml
---
version: 5
hierarchy:
  - name: Common              # A level of the hierarchy. They can be more using different data sources
    path: common.yaml         # The path of the file, under the datadir, where data is stored
defaults:
  data_hash: yaml_data        # Use the YAML backend
  datadir: data               # Yaml files are stored in the data dir of your Puppet environment
```

And data here:

```
# /puppet/data/common.yaml
ssh::config::comment: a test comment here
```

And our same site.pp from before
```
# /puppet/site.pp
include ssh
```

Then a masterless apply will give us

```
puppet apply --modulepath=/puppet/modules --hiera_config=/puppet/hiera.yaml /puppet/site.pp
```

Then if we look at the config we see the comment changed!

The module performs a check to see ensure that the config is valid before applying any changes and also since the avriables are typed, the module will give you feedback as to what the expected parameters are.
