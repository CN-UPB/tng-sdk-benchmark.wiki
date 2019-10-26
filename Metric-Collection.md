# -@avi

```
docker exec -ti $(docker ps | grep osm_mon.1. | awk '{print $1}') bash
```