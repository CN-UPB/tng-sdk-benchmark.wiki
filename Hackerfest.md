### Avi

```
osm ns-create --ns_name hf_basic --nsd_name hackfest_basic-ns \
  --vim_account OS-DS-BF9 \
  --ssh_keys /home/avi/.ssh/id_rsa.pub \
  --config '{vld: [ {name: mgmtnet, vim-network-name: mgmt } ] }'
```
Able to get management IP

> Unable to SSH using management IP