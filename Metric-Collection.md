# -@avi

```
docker exec -ti $(docker ps | grep osm_mon.1. | awk '{print $1}') bash
```

`osm_mon` container and dies and respawns quickly! Is it normal?

```
watch --difference --beep 'docker ps | grep osm_mon.1.'
```

Is ceilometer compatible with out devstack installation?

https://docs.openstack.org/ceilometer/queens/contributor/devstack.html

The ceilometer services are not enabled by default, so they must be enabled in `local.conf`

https://docs.openstack.org/aodh/pike/install/install-ubuntu.html