Welcome to the ceph-docker wiki!

# Your first cluster

## Monitor

Run your first monitor:

`docker run -d --net=host -e MON_IP=192.168.0.20 -e MON_NAME=mymon -v /etc/ceph:/etc/ceph ceph/mon`

## OSD

Run your first OSD:

```
$ docker exec 34e03fcc2b60 ceph osd create
0
$ docker run -v /var/lib/ceph/osd/ceph-0:/var/lib/ceph/osd/ceph-0 -v /etc/ceph:/etc/ceph ceph/osd
```