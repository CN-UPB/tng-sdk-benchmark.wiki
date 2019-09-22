### BUG - Docker write results as root -@avi

Docker should write results as local user, so that they could be read/written by a local user without `sudo permission`

![File permission issue](https://github.com/CN-UPB/pg-backflip/blob/master/screenshots/docker-vs-host-fs-mounts-file-permission-issue.png)