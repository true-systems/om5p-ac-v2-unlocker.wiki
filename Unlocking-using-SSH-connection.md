#### 1. Backup!

You should [backup](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Detailed-How-To-(Work-In-Progress)#3-backup-router-flash-content) flash content of your router, just in case something doesn't work out as expected.

#### 2. SSH into your router

```
ssh root@router_lan_ip
```

You can get the LAN IP address in the CloudTrax dashboard.
If you're from USA or Canada, it's very likely, that SSH access to your router is forbidden by Open Mesh. There's some [geolocation](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Lock-down-of-Open-Mesh-devices#ip-geolocation) restriction in place. But it's relatively easy to circumvent this lame restriction with for example some VPN located in Europe :-)

#### 3. Unlock

Once you're connected over SSH, type following commands into the shell very carefully!

```
RSA_KEY_HEADER_SIZE=0x20
RSA_KEY_OFFSET=0x8000
ART_PARTITION=mtd7
BYTES=$((RSA_KEY_HEADER_SIZE))
SEEK=$(($RSA_KEY_OFFSET/$RSA_KEY_HEADER_SIZE))
dd if=/dev/zero bs=$BYTES count=1 | dd of=/dev/$ART_PARTITION bs=$BYTES seek=$SEEK count=1 conv=notrunc
reboot
```

Your router should be now unlocked and you should be able to upload your custom firmware image. If this process doesn't work for you for any reasons, then it would be nice if you can share your findings with us and create [new issue](https://github.com/true-systems/om5p-ac-v2-unlocker/issues/new) so we can find out why it's not working in your case.