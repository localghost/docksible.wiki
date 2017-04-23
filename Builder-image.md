By default _docksible/builder_ is used as builder image - [control machine](http://docs.ansible.com/ansible/intro_installation.html#control-machine-requirements) in ansible's terms.

The image can be overridden with option `--builder-image`, however it has to at least have following software installed:
* ansible
* ssh client (if using [ssh connector](Connectors))
* docker client (if using [docker connector](Connectors))