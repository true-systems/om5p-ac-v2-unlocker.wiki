#### 1. Get router LAN IP address and root password
You need to login into the [Cloudtrax](https://ct4.cloudtrax.com) web admin interface.

Go to `Manage` then `Access Points` submenu, where you should see router MAC address, Mesh and LAN IP addresses.

Go to `Configure` then `Advanced` and under `Security` section you should see your router root password.

In next steps we assume, that your router LAN IP address is `192.168.1.100`.

#### 2. Setup SSH authentication using public key on the router
You can either use following make command:
```
make setup_ssh_publickey_auth ROUTER_IP=192.168.1.100
```
or you can do it manually by following this [Dropbear public-key authentication HowTo](https://wiki.openwrt.org/doc/howto/dropbear.public-key.auth)

#### 3. Backup router flash content
```
make mtd_backup ROUTER_IP=192.168.1.120 ROUTER_MODEL=mr1750
```

#### 4. Download unlocker Git repository
```
git clone ...
```

#### 5. Install & configure TFTP server

Example of setup steps needed on my Ubuntu system:

```
apt-get install tftpd-hpa
sudo ip addr add 192.168.100.8/24 dev eth0
sudo ufw allow proto udp from 192.168.100.9 to 192.168.100.8 port 69
```

Then check, that you've `-c` or `--create` parameter in `tftpd-hpa` configuration:

```
grep TFTP_OPTIONS /etc/default/tftpd-hpa 
TFTP_OPTIONS="--secure --create"
```

This `--create` option is very importan, as it allows new files to be created. Unlocker is uploading backup of ART partition to TFTP server and if it's not possible then it will fail and the unlocking process will fail with blinking red LED.

Please note, that it's recommended to use `tftpd-hpa` as tftp server, because the basic `tftpd` package based on `netkit-tftp` doesn't work properly and the backup uploading process of the ART partition will timeout and never finish.

#### 6. Compile the unlocker files
```
cd unlocker
make ci-prepare om5p-ac-v2-unlocker
```
If everything went fine, you now should've two files `fwupgrade.cfg` and `fwupgrade.cfg.sig` under `output` directory. If something fails during the build, you can run build again with verbose messages `make ci-prepare om5p-ac-v2-unlocker V=99`, fix the problem and create a [pull request](https://github.com/true-systems/om5p-ac-v2-unlocker/pulls) :-)

Now copy the files to TFTP server directory `copy output/fwupgrade.cfg* /opt/tftp`.

#### 7. 
