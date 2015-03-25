Ceph pools are not sized automatically after deployment, I need to specify pool size, min_size, pg_num and pgp_num configs that are specific to the amount/size of available resources. This gets my cluster health = ok and nothing degraded. Check cluster health by executing ```bash ceph -w ``` from any node which has auth and comms with ceph mons.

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