Docksible can utilize both _ssh_ and _docker_ [ansible's connection type](http://docs.ansible.com/ansible/intro_inventory.html). It can be set via option `--ansible-connector` with _docker_ as the default one (it's _docker-exec_ in docksible actually).

### ssh

To use SSH connector base image should meet following requirements:
* should have SSH server installed
* should have SSH server keys generated
* should have SSH server configured to permit root login (see **PermitRootLogin** in [sshd_config](https://linux.die.net/man/5/sshd_config))