The installer takes a cli option to specify additional charm configurations

`sudo openstack-install --charm-config charm-conf.yaml`

You only need to set options that you wish to override or add as the charm config will be merged in with the package provided one.

For example, to define `ceph-osd` properties:

```yaml
ceph-osd:
  osd-journal: /dev/sdf
  osd-devices: /dev/sdb /dev/sdc /dev/sdd /dev/sde /dev/sdg
  osd-journal-size: 10240
  osd-reformat: "true"
  ceph-public-network: 10.16.0.0/16
  ceph-cluster-network: 10.60.0.0/16
```