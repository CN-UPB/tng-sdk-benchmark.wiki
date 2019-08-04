### How to fetch NBI access token?

```
curl -X POST --insecure \
https://131.234.29.187:9999/osm/admin/v1/tokens \
-H 'Content-Type: application/json' \
--data '{
    "username": "admin",
    "password": "admin",
    "project": "admin",
    "project_id" : "6edb5643-bc69-4c9d-8623-b4eee539a458"
}'
```
![curl request to get token from OSM NBI API](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/curl-request-to-get-nbi-token.png)
