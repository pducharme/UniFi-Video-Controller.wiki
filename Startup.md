### systemd
Create the file `/etc/systemd/system/unifi-video.service` and include the below options, be sure to modify the appropriate directory and UID/GID options. The `--rm` option means that it gets removed when stopped, so to update your container you can just `docker pull pducharme/unifi-video-controller` and then `systemctl restart unifi-video`.

```
[Unit]
Description=Ubiquiti UniFi Video Server
After=docker.service, network.target
Requires=docker.service

[Service]
Restart=on-failure
Type=simple
ExecStart=/usr/bin/docker run --rm \
                              --name unifi-video \
                              --privileged \
                              -p 7442:7442 \
                              -p 7443:7443 \
                              -p 7445:7445 \
                              -p 7446:7446 \
                              -p 7447:7447 \
                              -p 7080:7080 \
                              -p 6666:6666 \
                              -v <your data dir>:/var/lib/unifi-video \
                              -v <your videos dir>:/usr/lib/unifi-video/data/videos \
                              -v <your logs dir>:/var/log/unifi-video \
                              -e TZ=America/Los_Angeles \
                              -e PUID=99 \
                              -e PGID=100 \
                              -e DEBUG=1 \
                              pducharme/unifi-video-controller

ExecStop=/usr/bin/docker stop -t 30 unifi-video

[Install]
WantedBy=default.target
```