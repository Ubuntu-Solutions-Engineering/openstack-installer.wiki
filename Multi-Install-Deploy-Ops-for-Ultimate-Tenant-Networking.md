# Local, GRE, VXLAN, VLAN Tenant Networks

There are many options to choose from concerning openstack networking. I'll describe a base case here for a functional local, gre, vxlan, and vlan tenant network config using the openstack-installer multi-install option. For simplicity, I have os-admin/os-data/os-internal all flattened onto 10.16.0.0/24, which is also my maas-pxe net.
I'll add two vlans that exist outside of openstack, e.g. networks where other hardware hosts live in the datacenter, and 1 each of gre, vxlan, and local tenant network types.

#### Network Overview

MAAS-PXE/FLATTENED OS-NETWORKS - 10.16.0.0/24 

EXTERNAL/FLOATING-NET - 10.0.1.0/24

VLAN17-TENANT-NET - 10.16.3.0/24

VLAN18-TENANT-NET - 10.16.4.0/24

GRE-TENANT-NET - 10.50.0.0/24

VXLAN-TENANT-NET - 10.60.0.0/24

LOCAL-TENANT-NET - 10.70.0.0/24 


This example architecture uses at a minimum nova-compute and quantum-gateway deployed to each it's own server (physical or virtual....we'll use physical here). You will want to ensure consistency of the bridge <-> interface mappings in your charmconf (the naming is arbitrary). This could be achieved using only two interfaces, one for your juju-br0, and the other would provide a means of access to your external nets and tenant networks via vlan tags, you would also layer your tenant network traffic over the second interface. To separate things out a little bit I'll use eth0 for juju-br0 and vxlan/gre tunnels, eth1 for br-vlan (vlan tenant networks), and eth2 for external networks.

#### Example bridge <-> interface mappings for compute

    - 1 Compute node: 
        - eth0 - juju-br0 
            - Connected to untagged 10.16.0.0/24 network
            - vxlan and gre tunnels overs this network
        - eth1 - br-vlan
            - Connected to trunk which contains tagged vlans for tenant networks

    - Network node: 
        - eth0 - juju-br0
            - Connected to untagged 10.16.0.0/24 network
            - vxlan and gre tunnels over this network
        - eth1 - br-vlan
            - Connected to trunk which contains tagged vlans for tenant networks
        - eth2 - br-ex
            - Connected to trunk which contains tagged vlans for external networks


The rest of the openstack services can be deployed to servers with 1 network interface seeing as the os-adim, os-data, os-internal networks have all been flattened onto one address space in this config.


#### Step #1 Deployment

A custom charmconf should be specified to ensure your openvswitch bridges get created on the correct interfaces (alongside other things), also a bootstrap node, and a flag to allow to edit the placements of your services.
I have pasted a sample charmconf towards the bottom of the post, keep in mind that I have included a fair amount of params in my charmconf definition, most of which could be left unspecified (TODO: I'll try to tear out the unnecessary bits that are default params to make it more clear which configs really matter that aren't defaults).  

```bash
JUJU_BOOTSTRAP_TO=bootstrap.maas sudo -E openstack-installer --charm-config charmconf.yaml --edit-placement
```

Once the installer ensues and you reach the placement ui, you should place Compute and Neutron services on their respective nodes. Ensure the rest of the services are placed and continue the deployment process.


#### Step #2 Post Deployment

Once all of your services are deployed, there are a few changes that need be made to get everything in a working order. The first of which is to disable juju from reverting any changes that are made to the node or service configs. We can accomplish this by running
```bash
juju block all-changes
```

After instructing juju not to overwrite your changes, edit your network interfaces file to reflect the following given your nodes respective interfaces.


### Network node interfaces file

```bash
# eth0 used by juju-br0
auto eth0
iface eth0 inet manual

# Bridge to use for LXC/KVM containers
auto juju-br0
iface juju-br0 inet dhcp
    bridge_ports eth0


# eth1 for br-vlan
auth eth1
inet eth1 iface manual

up ip l set eth1 up
down ip l set eth1 down
post-up  ethtool  -K  eth1  gso off  gro off || true


# eth2 for br-ex
auto eth2
iface eth2 inet manual

up ip l set eth2 up
down ip l set eth2 down
post-up  ethtool  -K  eth2  gso off  gro off || true
```

### Compute node interfaces


```bash
# eth0 used by juju-br0
auto eth0
iface eth0 inet manual

# Bridge to use for LXC/KVM containers
auto juju-br0
iface juju-br0 inet dhcp
    bridge_ports eth0


# eth1 for br-vlan
auth eth1
inet eth1 iface manual

up ip l set eth1 up
down ip l set eth1 down
post-up  ethtool  -K  eth1  gso off  gro off || true
```




After your interfaces (other than eth0, which should already be configured) are properly configured bring each up with:

```bash
sudo ifconfig ethX up 0
```

A few checks to make sure everything is connected and passing traffic correctly and the setup should be complete.

Check to ensure the openvswitch ports and bridges are configured correctly. This can be done by executing
```bash
sudo ovs-vsctl show
```
on each the compute and network nodes.

The for a DVR config openvswitch should show the compute and network node's bridges and interfaces to look like the following
```bash
ubuntu@network:~$ sudo ovs-vsctl show
8f7992a6-fffc-43d6-b7ab-a1968a44269a
    Bridge br-vlan
        Port br-vlan
            Interface br-vlan
                type: internal
        Port phy-br-vlan
            Interface phy-br-vlan
                type: patch
                options: {peer=int-br-vlan}
        Port "eth1"
            Interface "eth1"
    Bridge br-tun
        fail_mode: secure
        Port patch-int
            Interface patch-int
                type: patch
                options: {peer=patch-tun}
        Port br-tun
            Interface br-tun
                type: internal
    Bridge br-ex
        Port br-ex
            Interface br-ex
                type: internal
        Port "eth2"
            Interface "eth2"
        Port phy-br-ex
            Interface phy-br-ex
                type: patch
                options: {peer=int-br-ex}
    Bridge br-int
        fail_mode: secure
        Port int-br-ex
            Interface int-br-ex
                type: patch
                options: {peer=phy-br-ex}
        Port patch-tun
            Interface patch-tun
                type: patch
                options: {peer=patch-int}
        Port br-int
            Interface br-int
                type: internal
        Port int-br-vlan
            Interface int-br-vlan
                type: patch
                options: {peer=phy-br-vlan}
    ovs_version: "2.3.1"
```

### Edit Openstack Service Configs
We can rely on the values provided by juju for the majority of the configs, and the default values for the rest. I thought I would specify a few that are pertinent in this use case.



I have listed my config files for nova.conf, neutron.conf, l3_agent.ini, and ml2_conf.ini, dhcp_agent.ini, and metadata_agent.ini at the bottom of the page for reference.



### Rectify Networks

```bash
source ~/.cloud-install/openstack-admin-rc

neutron net-create 10.0.1.0-floating -- --router:external=true \
  --provider:network_type=flat \
  --provider:physical_network=physnet1

neutron net-create vlan17 -- --router:external=false \
  --provider:network_type=vlan \
  --provider:physical_network=vnet1 \
  --provider:segmentation_id=17 \
  --shared

neutron net-create vlan18 -- --router:external=false \
  --provider:network_type=vlan \
  --provider:physical_network=vnet1 \
  --provider:segmentation_id=18 \
  --shared
```

### Rectify Subnets

```bash
source ~/.cloud-install/openstack-admin-rc

neutron subnet-create 10.0.1.0-floating --name 10.0.1.0-floating-subnet \
  --allocation-pool start=10.0.1.101,end=10.0.1.200 \
  --disable-dhcp --gateway 10.0.1.0 10.0.1.0/24

neutron subnet-create vlan17 --name vlan17-subnet \
  --allocation-pool start=10.16.3.101,end=10.16.3.200 \
  --enable-dhcp --gateway 10.16.3.1 10.16.3.0/24

neutron subnet-create vlan18 --name vlan18-subnet \
  --allocation-pool start=10.16.4.101,end=10.16.4.200 \
  --enable-dhcp --gateway 10.16.4.1 10.16.4.0/24
```

### Create and connect routers
```bash
source ~/.cloud-install/openstack-admin-rc

neutron router-create vlan17-router
neutron router-create vlan18-router

neutron router-interface-add vlan17-router vlan17-subnet
neutron router-interface-add vlan18-router vlan18-subnet

neutron router-gateway-set vlan17-router 10.0.1.0-floating
neutron router-gateway-set vlan18-router 10.0.1.0-floating
```

#### Charmconf
Note: The following charmconf includes configs for deploying with ceph as a backend for nova & cinder.
```yaml
# TENANT VLAN + DVR CHARMCONF

openstack-dashboard:
  openstack-origin: cloud:trusty-kilo
  neutron-network-vpn: "true"
  neutron-network-firewall: "true"
  neutron-network-lb: "true"
  webroot: /horizon
  debug: "no"
  offline-compression: "yes"
  default-role: Member
  ubuntu-theme: "yes"
  prefer-ipv6: "false"
  use-syslog: "false"
  
heat:
  openstack-origin: cloud:trusty-kilo
  region: RegionOne 
  database: heat
  rabbit-vhost: openstack
  rabbit-user: heat
  database-user: heat
  use-syslog: "false"

juju-gui:
  password: password

keystone:
  openstack-origin: cloud:trusty-kilo
  admin-password: password
  verbose: "false"
  service-port: 5000
  identity-backend: sql
  https-service-endpoints: "false"
  worker-multiplier: 2
  token-expiration: 3000
  ldap-server: None
  keystone-admin-role: Admin
  service-tenant: services
  use-syslog: "false"
  admin-user: admin
  admin-role: Admin
  admin-port: 35357
  use-https: "no"
  enable-pki: "false"
  ldap-suffix: None
  ldap-readonly: "true"
  keystone-service-admin-role: KeystoneServiceAdmin
  database: keystone
  region: RegionOne
  assignment-backend: sql
  log-level: WARNING
  ldap-password: None
  ldap-config-flags: None
  debug: "false"
  prefer-ipv6: "false"
  database-user: keystone
  
glance:
  openstack-origin: cloud:trusty-kilo
  os-admin-network: 10.16.0.0/24
  ceph-osd-replication-count: 1
  verbose: "false"
  worker-multiplier: 2
  use-syslog: "false"
  rabbit-user: glance
  prefer-ipv6: "false"
  database: glance
  region: RegionOne
  rabbit-vhost: openstack
  debug: "false"
  database-user: glance

neutron-api:
  openstack-origin: cloud:trusty-kilo
  os-admin-network: 10.16.0.0/24
  vlan-ranges: physnet1 vnet1:17:18
  region: RegionOne
  verbose: "false"
  l2-population: "true"
  enable-dvr: "true"
  enable-l3ha: "false"
  debug: "false"
  prefer-ipv6: "false"
  use-syslog: "false"
  overlay-network-type: gre vxlan
  rabbit-user: neutron
  database: neutron
  flat-network-providers: physnet1
  rabbit-vhost: openstack
  database-user: neutron
  neutron-external-network:
  neutron-plugin: ovs
  neutron-security-groups: "true"
  worker-multiplier: 2
  min-l3-agents-per-router: 2
  quota-network: -1
  quota-subnet: -1
  quota-security-group: -1
  quota-security-group-rule: -1
  quota-floatingip: -1
  quota-router: -1
  quota-pool: -1
  quota-health-monitors: -1
  quota-member: -1
  quota-port: -1
  
neutron-openvswitch:
  disable-security-groups: "false"
  use-syslog: "false"
  rabbit-vhost: openstack
  rabbit-user: neutron
  debug: "false"
  verbose: "false"
  data-port: br-ex:eth0 br-vlan:eth1
  bridge-mappings: physnet1:br-ex vnet1:br-vlan
  vlan-ranges: physnet1 vnet1:17:18
  
nova-cloud-controller:
  openstack-origin: cloud:trusty-kilo
  os-admin-network: 10.16.0.0/24
  console-keymap: en-us
  cpu-allocation-ratio: 16.0
  quantum-plugin: ovs
  database-user: nova
  database: nova
  neutron-database-user: neutron
  neutron-database: neutron
  prefer-ipv6: "false"
  debug: "false"
  verbose: "false"
  use-syslog: "false"
  worker-multiplier: 2
  rabbit-user: nova
  rabbit-vhost: openstack
  region: RegionOne
  network-manager: Neutron
  neutron-external-network:
  quantum-security-groups: "yes"
  service-guard: "true"

nova-compute:
  openstack-origin: cloud:trusty-kilo
  flat-interface: eth2
  virt-type: kvm
  database-user: nova
  neutron-database: neutron
  verbose: "false"
  use-syslog: "false"
  database: nova
  libvirt-image-backend: rbd
  ceph-osd-replication-count: 1
  multi-host: "no"
  migration-auth-type: ssh
  enable-live-migration: "true"
  enable-resize: "true"
  disk-cachemodes: network=writeback,block=none
  config-flags: libvirt_live_migration_flag="VIR_MIGRATE_UNDEFINE_SOURCE,VIR_MIGRATE_PEER2PEER,VIR_MIGRATE_LIVE,VIR_MIGRATE_PERSIST_DEST"

quantum-gateway:
  openstack-origin: cloud:trusty-kilo
  instance-mtu: 1400
  database: nova
  database-user: nova
  ext-port: eth2
  vlan-ranges: physnet1 vnet1:17:18
  flat-network-providers: physnet1
  bridge-mappings: physnet1:br-ex vnet1:br-vlan
  plugin: ovs
  run-internal-router: leader
  use-syslog: "false"
  ha-legacy-mode: "false"
  verbose: "false"
  nova-rabbit-vhost: openstack
  rabbit-user: neutron
  nova-rabbit-user: nova
  ha-bindiface: eth0
  nagios_servicegroups:
  ha-mcastport: 5409
  data-port: br-vlan:eth1
  enable-l3-agent: "true"
  nagios_context: juju
  rabbit-vhost: openstack
  debug: "false"
  
cinder:
  openstack-origin: cloud:trusty-kilo
  os-admin-network: 10.16.0.0/24
  glance-api-version: 2
  block-device: None
  ceph-osd-replication-count: 1
  region: RegionOne
  debug: "false"
  database-user: cinder
  rabbit-vhost: openstack
  database: cinder
  api-listening-port: 8776
  enabled-services: all
  verbose: "false"
  use-syslog: "false"
  worker-multiplier: 2
  overwrite: "false"
  
cinder-ceph:
  ceph-osd-replication-count: 1

ceph:
  source: cloud:trusty-kilo
  fsid: "f649b7fa-1f21-11e4-8efd-685b358b0b5c"
  monitor-secret: AQC6COVTsLKSABAA1Xjw8B0Hnv0KJzDEQuGpdw==
  ceph-public-network: 10.16.0.0/24

ceph-osd:
  source: cloud:trusty-kilo
  ceph-public-network: 10.16.0.0/24
  ceph-cluster-network: 10.16.0.0/24
  osd-devices: /dev/sdb /dev/sdc /dev/sdd /dev/sde /dev/sdf /dev/sdg /dev/sdh /dev/sdi
  osd-journal-size: 10240
  osd-reformat: "true"
  osd-format: xfs
  
ceph-radosgw:
  source: cloud:trusty-kilo
  use-embedded-webserver: "true"
  use-ceph-optimised-packages: "true"
  region: RegionOne
  cache-size: 500
  revocation-check-interval: 600
  use-syslog: "false"
```



### Compute Config Files
```
neutron/plugins/ml2/ml2_conf.ini
```
```bash
###############################################################################
# [ WARNING ]
# Configuration file maintained by Juju. Local changes may be overwritten.
###############################################################################
[ml2]
type_drivers = local,gre,vxlan,vlan,flat
tenant_network_types = local,gre,vxlan,vlan,flat
mechanism_drivers = openvswitch,l2population

[ml2_type_gre]
tunnel_id_ranges = 500:1000

[ml2_type_vxlan]
vni_ranges = 1001:2000

[ml2_type_vlan]
network_vlan_ranges = physnet1,vnet1:17:18

[ml2_type_flat]
flat_networks = *

[ovs]
enable_tunneling = True
local_ip = 10.16.0.109
bridge_mappings = physnet1:br-ex,vnet1:br-vlan
integration_bridge=br-int

[agent]
tunnel_types = gre,vxlan
l2_population = True
enable_distributed_routing = True
polling_interval=2
arp_responder=True

[securitygroup]
enable_security_group = True
firewall_driver = neutron.agent.linux.iptables_firewall.OVSHybridIptablesFirewallDriver
```
```
/etc/neutron/l3_agent.ini
```
```bash
###############################################################################
# [ WARNING ]
# Configuration file maintained by Juju. Local changes may be overwritten.
###############################################################################
[DEFAULT]
interface_driver = neutron.agent.linux.interface.OVSInterfaceDriver
auth_url = http://10.16.0.100:5000/v2.0
auth_region = RegionOne
admin_tenant_name = services
admin_user = nova
admin_password = NChss2kWZL7TwHY3mJTKm3H96H9ZjMYjMTZGdS5KcrszgRtJjdKNcKG8HC9sFrrS
root_helper = sudo /usr/bin/neutron-rootwrap /etc/neutron/rootwrap.conf
handle_internal_only_routers = True
router_delete_namespaces = False
use_namespaces = True

# Set empty to allow multiple external floating pools
external_network_bridge =
gateway_external_network_id =

enable_metadata_proxy = True
ovs_use_veth = True
agent_mode = dvr
```

![](https://raw.githubusercontent.com/jamesbeedy/kilo_ops/master/imgs/Screenshot%202015-05-22%2023.45.15.png)