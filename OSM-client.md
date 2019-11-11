# Clear service, nsd and vnfd created by sample tng-bench run

```
source osm-env.sh 

osm ns-delete example_vnf_00000
osm nsd-delete example_vnf
osm vnfd-delete example_vnf_00000
```