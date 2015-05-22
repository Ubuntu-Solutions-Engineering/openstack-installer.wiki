# Vlan Tenant Networks with Multi-install

There are many options to choose from concerning openstack networking, I'll describe a base case here for a functional vlan tenant network config using the openstack-installer multi-install option. For simplicity I have os-admin/os-data/os-internal all flattened onto 10.16.0.0/24 which is also my maas-pxe net.
I'll add two vlans that exist outside of openstack, e.g. networks where other hardware hosts live in the datacenter.

#### Vlan Tenant Networks w/o DVR

Network Overview:

MAAS-PXE/FLATTENED OS-NETWORKS - 10.16.0.0/24 

EXTERNAL/FLOATING - 10.0.1.0/24

VLAN17-TENANT - 10.16.3.0/24

VLAN18-TENANT - 10.16.4.0/24


This example architecture uses at a minimum nova-compute and quantum-gateway deployed to each its own server (physical or virtual....we'll use physical here). You will want to ensure consistency of these bridge <-> interface mappings in your charmconf (the naming is arbitrary):

    - 1 Compute node: eth0 - juju-br0, eth1 - br-vlan
    - 1 Network node: eth1 - juju-br0, eth1 - br-vlan, eth2 - br-ex
 

The rest of the openstack services can be deployed to servers with 1 network interface seeing as the os-adim, os-data, os-internal have all been flattened into one address space.


#### Step #1 Deployment

You should specify a custom charmconf to ensure your openvswitch bridges get created on the correct interfaces (alongside other things), a bootstrap node, and a flag to allow to edit the placements of your services.

```bash
JUJU_BOOTSTRAP_TO=bootstrap.maas sudo -E openstack-installer --charm-config charmconf.yaml --edit-placement
```

Once the installer ensues and you reach the placement ui, you should place Compute and Neutron services on their respective nodes. Ensure the rest of the services are placed and continue the deployment process.


#### Post Deployment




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
  --allocation-pool start=10.0.1.100,end=10.0.1.100 \
  --disable-dhcp --gateway 10.0.1.0 10.0.1.0/24

neutron subnet-create vlan17 --name vlan17-subnet \
  --allocation-pool start=10.16.3.101,end=10.16.3.200 \
  --enable-dhcp --gateway 10.16.3.1 10.16.3.0/24

neutron subnet-create vlan18 --name vlan18-subnet \
  --allocation-pool start=10.16.4.101,end=10.16.4.200 \
  --enable-dhcp --gateway 10.16.4.1 10.16.4.0/24
```

