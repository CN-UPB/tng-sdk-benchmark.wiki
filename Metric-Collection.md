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

## openstack commands

```
. openstack-environment.vars.sh 

openstack user create --domain default --password-prompt ceilometer
openstack role add --project service --user ceilometer admin
openstack service create --name ceilometer --description "Telemetry" metering

openstack user create --domain default --password-prompt gnocchi
openstack service create --name gnocchi --description "Metric Service" metric
openstack role add --project service --user gnocchi admin

openstack endpoint create --region RegionOne metric public http://131.234.29.231:8041
openstack endpoint create --region RegionOne metric internal http://131.234.29.231:8041
openstack endpoint create --region RegionOne metric admin http://131.234.29.231:8041

# Verification
openstack role assignment list --names
openstack service list
```

## Gnocchi commands

```
gnocchi metric list
gnocchi resource list -t instance -c id -c user_id -c flavor_id
gnocchi measures show --resource-id dcaf2c23-1da7-4ca0-853c-541574323aed cpu
gnocchi measures show --resource-id 06e76595-4155-4bbc-a7ec-8ea99117f019 --start 2017-07-14T20:35 disk.usage
```

SWIFT-hash `backflip`

openstack user passwords for ceilometer and gnocchi `backflip`

Test if openstack is running

```
sudo systemctl status "devstack@*"
sudo systemctl restart "devstack@n-*"

```

# Devstack

* Your devstack will have installed keystone, glance, nova, placement, cinder, neutron, and horizon. Floating IPs will be available, guests have access to the external world.
* 

```
openstack --version
openstack versions show

apt-get install mongodb-server mongodb-clients python-pymongo
sudo journalctl --unit devstack@*

```

> [ERROR] /opt/stack/devstack/lib/glance:335 g-api did not start

```
./unstack.sh
./clean.sh
# kill all processes from user 'stack'
killall -u stack
./stack.sh

openstack service list --os-username=admin
```

### Useful Links

* https://ask.openstack.org/en/question/110863/gnocchi-keystone-unable-to-validate-token/
* https://docs.openstack.org/mitaka/install-guide-ubuntu/environment-nosql-database.html#environment-nosql-database
* https://docs.openstack.org/mitaka/install-guide-ubuntu/ceilometer-install.html
* https://bugs.launchpad.net/ceilometer/+bug/1753109