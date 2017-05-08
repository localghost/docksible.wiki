### Description

Provision docker image `IMAGE` with playbook `PLAYBOOK`.

### Usage
```
docksible [OPTIONS] IMAGE PLAYBOOK [-- ANSIBLE_OPTIONS]
```

### Options

- `--tag/-t`: allows to name the image that is being built. If no name is provided than image will only have id assigned.

- `--ansible-connector/-c`: allows to choose the connector ansible will use for provisioning the image, it can either be `docker-exec` or `ssh`. In the first case, ansible will provision the image using `docker exec` command. This makes possible to provision the image without the need to have SSH server running in the provisioned container. In the `ssh` case, it is currently required that the provisioned image comes with SSH server installed and configured.

- `--ansible-dir/-a`: directory from which `ansible-playbook` command will be invoked. By default, current working directory is used. The directory is mounted into the provisioner container at the same path it exists on host.

- `--builder-image/-b`: docker image of the container acting as provisioner, controller in ansible's terms. By default, `docksible/builder:latest` image is used. It might be convenient to override the image in some use cases, e.g. if some additional python module is needed in the controller which is not provided by the default image.

- `--provisioned-name/-n`: name by which it is possible to refer to the provisioned container in ansible scripts. If provided, this name will be used as the name of the provisioned container and as its hostname. The first is needed for `docker-exec` connector and the second for `ssh`.

- `--inventory-group/-g`: name of the ansible's group the provisioned container should belong to. The option can be repeated multiple times.

### Ansible options

All arguments passed after `PLAYBOOK`, and separated from `PLAYBOOK` with `--` (two dashes), will be forwarded directly to the `ansible-playbook` command invoked to provision the provisioned container.

### Examples

Provision CentOS 7.3 image using `docker exec`.
```
docksible centos:7.3.1611 playbook.yml
```

The same but additionally assign the provisioned container to ansible groups `docker` and `centos`, and pass `-vv` option to `ansible-playbook` command.
```
docksible -g docker -g centos centos:7.3.1611 playbook.yml -- -vv
```

The same using `ssh` connector and CentOS 7.3 image pre-provisioned with SSH server.
```
docksible -g docker -g centos -c ssh docksible/centos:7.3 playbook.yml -- -vv
```