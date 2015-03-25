I guess its hard to know what the significance of this is if you have nothing to compare it to, but basically I'v been hitting bottlenecks in a few different areas (disk related). I was previously using 5 osd platters and 1 journal ssd per ceph-osd node, I was experiencing io wait due to the one ssd journal being hit way to hard from the 5 osd's, this was stopping the platters from being able to deliver anything over 50% IO capacity ....long story short my ssd journal being shared by 5 osd's was the root cause of my issue (this also caused my 10 deployed instances to be very slow (5 - 15 MB/s r/w)).

I recently (2 hours ago) reconfigured my osd servers by pulling the platters and replacing with 4x ssd per osd server, and am not separating my journals from osd's (journals now on osd drives (ssd's)). This server is not really purpose built (to much memory and cpu per disk ratio)to be a ceph-osd node, but it is used as one in my test lab ATM.....anyway I thought this was an interesting resource overview. 

The test I ran was "dd if=/dev/zero of=~/deletethisfile bs=1G count=20 conv=fdatasync" on 10 instances simultaneously to generate some heavy IO - each instance is getting 25 - 30 MB/s throughput when writing.
![screenshot 2015-03-24 18 41 07](https://cloud.githubusercontent.com/assets/5590546/6816896/b4283c64-d256-11e4-94ba-f139edf1f75e.png)


As an additional note, setting "disk-cachemodes: network=writeback,block=writeback" (not as a string, just raw!!!) in nova-compute charmconf will facilitate the placement of the correct xml tags in your kvm based openstack instances on the hypervisor.

EDIT: If you intend to use these configs^

Look to see that the correct configs exist:
```bash
ubuntu@compute:~$ virsh list
 Id    Name                           State
----------------------------------------------------
 3     instance-00000002              running
 4     instance-00000003              running
 5     instance-00000004              running
 6     instance-00000005              running
 7     instance-00000006              running
 8     instance-00000007              running
 9     instance-00000009              running
 10    instance-00000008              running
 11    instance-0000000a              running
 12    instance-0000000b              running

ubuntu@compute:~$ virsh edit instance-00000002
```


```xml
<domain type='kvm'>
  <name>instance-00000002</name>
  <uuid>967cb1e8-7f6d-40ee-92b8-99c3f1ad543f</uuid>

    <disk type='network' device='disk'>
      <driver name='qemu' type='raw' cache='writeback'/>
      <auth username='nova-compute'>
        <secret type='ceph' uuid='514c9fca-8cbe-11e2-9c52-3bc8c7819472'/>
      </auth>
      <source protocol='rbd' name='nova/967cb1e8-7f6d-40ee-92b8-99c3f1ad543f_disk'>
        <host name='10.16.0.157' port='6789'/>
        <host name='10.16.0.158' port='6789'/>
        <host name='10.16.0.159' port='6789'/>
      </source>
      <target dev='vda' bus='virtio'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </disk>

</domain>
```

Last but not least my nova charm configs:
```yaml
nova-compute:
  ceph-osd-replication-count: 1
  disk-cachemodes: network=writeback,block=writeback  # This must not be a string
  enable-live-migration: 'true'
  enable-resize: 'true'
  libvirt-image-backend: rbd
  migration-auth-type: ssh
  multi-host: 'no'
  openstack-origin: cloud:trusty-juno
  config-flags: libvirt_live_migration_flag="VIR_MIGRATE_UNDEFINE_SOURCE,VIR_MIGRATE_PEER2PEER,VIR_MIGRATE_LIVE,VIR_MIGRATE_PERSIST_DEST"
```