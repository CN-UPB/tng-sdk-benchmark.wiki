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

Telemetry Alarming service, code-named **adoh**

**panco**

https://docs.openstack.org/panko/latest/install/development.html#configuring-devstack

Restart service `service --status-all`

Keystone is Identity management and authentication service for openstack

### set openstack client

https://docs.oracle.com/cd/E78305_01/E78304/html/openstack-envars.html

```
export OS_PROJECT_DOMAIN_ID=default
export OS_USER_DOMAIN_ID=default
export OS_PROJECT_NAME=admin
export OS_TENANT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=backflipad
export OS_AUTH_URL=http://fgcn-backflip9.cs.uni-paderborn.de/identity
export OS_IDENTITY_API_VERSION=3
```

```
openstack token issue
```

## Install cilometer

```
apt-get install ceilometer-agent-compute
apt-get install ceilometer-agent-ipmi
```

## Restart keystone

```
systemctl restart apache2.service
systemctl status apache2.service
netstat -nltp | egrep apache2
```