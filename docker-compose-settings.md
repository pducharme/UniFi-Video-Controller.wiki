Sample docker-compose  unifi-video.yml

Amend as appropriate for your PUID/ GUID and volumes data folders.

***

>   unifi-video-controller:                                                                                                                                                                                                          image: pducharme/unifi-video-controller
>     container_name: unifi-video                                                                                                                                                                                                    volumes:
>       - /opt/unifi/data:/var/lib/unifi-video
>       - /opt/unifi/video:/var/lib/unifi-video/videos
>     cap_add:
>       - SYS_ADMIN
>       - DAC_READ_SEARCH
>     ports:
>       - 10001:10001
>       - 1935:1935
>       - 6666:6666
>       - 7080:7080
>       - 7442:7442
>       - 7443:7443
>       - 7444:7444
>       - 7445:7445
>       - 7446:7446
>       - 7447:7447
>     environment:
>       - PUID=1000
>       - PGID=1000
>       - DEBUG=1
>     