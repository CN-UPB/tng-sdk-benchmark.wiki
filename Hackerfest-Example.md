# working @Avi

```
osm ns-create --ns_name hf_basic --nsd_name hackfest_basic-ns \
  --vim_account OS-DS-BF9 \
  --ssh_keys /home/avi/.ssh/id_rsa.pub \
  --config '{vld: [ {name: mgmtnet, vim-network-name: mgmt } ] }'
```
## Able to get management IP

![](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/management-ip.png)

![](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/doesnt-ping-if-floating-ip-not-assigned.png)

## Unable to SSH using management IP

![Able to get management IP](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/able-to-ssh-into-hackerfest-from-backflip9.png)

## Issues

* Floating IPs are not getting assigned automatically by OSM?
* How to enable SSH to NS-hosts from outside network?

