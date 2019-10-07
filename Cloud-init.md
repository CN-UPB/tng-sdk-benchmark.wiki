# -@avi

```

# static networking configuration

network:
  version: 1
  config:
    # Physical interfaces.
    - type: physical
      name: eth0
      mac_address: "c0:d6:9f:2c:e8:80"
    # VLAN interface.
    - type: vlan
      name: eth0.101
      vlan_link: eth0
      vlan_id: 101
      mtu: 1500

bootcmd:
  - ifdown eth0
  - ifup eth0

datasource:
  apply_network_config: True
```

* Somehow the config doesnt seems  to be working on `avi-ci-t2`
* Might try with a simpler user, like creating users!
* How do we bake cloud-init config into the image? So that we dont have to add it at the time of spawning new machine?

Re-run cloud-init config
```
cloud-init clean
cloud-init init
```