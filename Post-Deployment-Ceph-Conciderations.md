Ceph pools are not sized automatically after deployment, I need to specify pool size, min_size, pg_num and pgp_num configs that are specific to the amount/size of available resources. This gets my cluster health = ok and nothing degraded. Check cluster health by executing ```ceph -w ``` from any node which has auth and comms with ceph mons.

### Rectify OSDs

```bash
for pool in $(rados lspools); do 
  ceph osd pool set $pool size 2
  ceph osd pool set $pool min_size 1
done;
```

then

```bash
for pool in $(rados lspools); do
  ceph osd pool set $pool pg_num 256;
done;
```

then

```bash
for pool in $(rados lspools); do
  ceph osd pool set $pool pgp_num 256;
done;
```


GOAL:

```bash
ubuntu@ceph1:~$ ceph -w
    cluster f649b7fa-1f21-11e4-8efd-685b358b0b5c
     health HEALTH_OK
     monmap e1: 3 mons at {ceph0=10.16.0.159:6789/0,ceph1=10.16.0.158:6789/0,ceph2=10.16.0.157:6789/0}, election epoch 4, quorum 0,1,2 ceph2,ceph1,ceph0
     osdmap e140: 8 osds: 8 up, 8 in
      pgmap v2006: 4148 pgs, 11 pools, 221 GB data, 57023 objects
            449 GB used, 3135 GB / 3584 GB avail
                4148 active+clean
```