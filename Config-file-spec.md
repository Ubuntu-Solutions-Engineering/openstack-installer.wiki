Right now the config.yaml is used for both configuration and possibly state information. I'd like to move any option considered 'global' (useful to all users) to a system config directory **/etc/default/openstack-installer**

A basic ini style config file:

## Global Options

```ini
[default]
# Enable Debug
debug=yes

# Proxy Support
# http_proxy=http://proxy.url:3128
# https_proxy=https://proxy.url:3128

# Apt mirror
# apt_mirror=http://us.archive.ubuntu.com/ubuntu/
```

## Run specific options

Possibly continue to use yaml style:

```yaml

# OpenStack release
openstack_release: juno

# OpenStack password
openstack_password: password

# Run in headless mode
headless: true

# installation method
install_type: Single

# Containers
container_ip: 10.0.x.x
container_name: openstack-single-username
```

Currently a single `config.yaml` is processed and then merged left onto any preloaded config object. A little difficult to follow and this spec is here to discuss how we tackle storing configuration options for reproducable deployments and common options.

## State information

Perhaps a third config containing some runtime state information

```yaml


# Current state of install
current_state: 2

# lxc network
lxc_network: 10.0.7.0/24

```