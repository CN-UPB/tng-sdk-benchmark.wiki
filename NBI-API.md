[Link to postman NBI-API call documentation](https://documenter.getpostman.com/view/8208840/SVYqPJoK?version=latest#560a2b3a-4b6e-41d4-abaa-8a90a141bb95)

![postman-api-documentation](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/postman-api-documentation.png)

### How to fetch NBI access token from command-line?

Following `cURL` command could be used to get NBI access-token.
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

[Link to postman NBI-API call documentation](https://documenter.getpostman.com/view/8208840/SVYqPJoK?version=latest#560a2b3a-4b6e-41d4-abaa-8a90a141bb95)

## Issues you might face

> Self-signed certificates

User `--insecure` with `cURL` commands or Turn-off `SSL Certificate Verification` when using **Postman**
