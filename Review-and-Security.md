My intention with this module was to provide a mechanism to setup both openssh servers and clients with secutrity best practises and a reasonably hardened configuration.  To that end, I've tried to use some open source tooling to vet the output configuration from Puppet.  

Its worth noting that securing infrastructure that uses ssh goes well beyond the configuration of the host and should be supplemented by additional security both at the network and OS level.

## Default configuration satisfies the following

```
ssh-audit localhost
lynis audit system
```

Ideally, I'd like to make the tests run these :)

## Further work

- Multiple factor authentication
- Principle of least access
- Auditing, logging and monitoring
- Cloud specific solutions: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html 
- https://github.com/Netflix/bless)