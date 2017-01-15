[Open Mesh MR1750](http://www.open-mesh.com/products/access-points/grp-mr1750-ac-cloud-access-point-266.html) is Dual Band 802.11ac access point.

## U-Boot

### U-Boot `US Version`

#### U-Boot boot log `US Version`

```
U-Boot 1.1.4 (Mar  2 2016 - 08:57:55)

MR1750v2 (ar955x) U-boot
 - Scorpion 1.0DRAM:
sri
Scorpion 1.0
ath_ddr_initial_config(177): (32bit) ddr2 init
tap = 0x00000003
Tap (low, high) = (0x4, 0x1f)
Tap values = (0x11, 0x11, 0x11, 0x11)
128 MB
Top of RAM usable for U-Boot at: 88000000
Reserving 234k for U-Boot at: 87fc4000
Reserving 192k for malloc() at: 87f94000
Reserving 44 Bytes for Board Info at: 87f93fd4
Reserving 36 Bytes for Global Data at: 87f93fb0
Reserving 128k for boot params() at: 87f73fb0
Stack Pointer at: 87f73f98
Now running in RAM - U-Boot at: 87fc4000
Flash Manuf Id 0xc2, DeviceId0 0x20, DeviceId1 0x18
flash size 16MB, sector count = 256
Flash: 16 MB
*** Warning *** : PCIe WLAN Module not found !!!
In:    serial
Out:   serial
Err:   serial
Net:   ath_gmac_enet_initialize...
athrs_sgmii_res_cal: cal value = 0x1
Fetching MAC Address from 0x87fec7cc
Fetching MAC Address from 0x87fec7cc
ath_gmac_enet_initialize: reset mask:c02200
Scorpion  ----> S17 PHY *
athrs17_reg_init: complete
: cfg1 0x80000000 cfg2 0x7114
eth0: ac:86:74:5b:4b:20
eth0 up
athrs17_reg_init_wan done
Max resets limit reached exiting...
athr_gmac_sgmii_setup SGMII done
: cfg1 0x800c0000 cfg2 0x7214
eth1: 00:02:6f:ff:ff:ff
eth1 up
eth0, eth1
Setting 0x18116290 to 0x58b1a14f
eth_set_enetaddr(num=0, addr=ac:86:74:5b:4b:20)
Benson New mac is set
Setting new HW address on eth0
New Address is             AC:86:74:5B:4B:20
eth_set_enetaddr(num=0, addr=ac:86:74:5b:4b:20)
Benson New mac is set
Setting new HW address on eth0
New Address is             AC:86:74:5B:4B:20
Hit any key to stop autoboot:  0
U-boot shell is disabled for this device
```

#### U-Boot environment variables `US Version`

### U-Boot `International Version`

#### U-Boot boot log `International Version`
```
U-Boot 1.1.4 (Dec  9 2014 - 11:41:56)

MR1750 (ar955x) U-boot
 - Scorpion 1.0DRAM:  
sri
Scorpion 1.0
ath_ddr_initial_config(177): (32bit) ddr2 init
tap = 0x00000003
Tap (low, high) = (0x4, 0x1f)
Tap values = (0x11, 0x11, 0x11, 0x11)
128 MB
Top of RAM usable for U-Boot at: 88000000
Reserving 227k for U-Boot at: 87fc4000
Reserving 192k for malloc() at: 87f94000
Reserving 44 Bytes for Board Info at: 87f93fd4
Reserving 36 Bytes for Global Data at: 87f93fb0
Reserving 128k for boot params() at: 87f73fb0
Stack Pointer at: 87f73f98
Now running in RAM - U-Boot at: 87fc4000
Flash Manuf Id 0xc2, DeviceId0 0x20, DeviceId1 0x18
flash size 16MB, sector count = 256
Flash: 16 MB
*** Warning *** : PCIe WLAN Module not found !!!
In:    serial
Out:   serial
Err:   serial
Net:   ath_gmac_enet_initialize...
athrs_sgmii_res_cal: cal value = 0x1
Fetching MAC Address from 0x87fea9dc
Fetching MAC Address from 0x87fea9dc
ath_gmac_enet_initialize: reset mask:c02200 
Scorpion  ----> S17 PHY *
athrs17_reg_init: complete
: cfg1 0x80000000 cfg2 0x7114
eth0: ac:86:74:58:47:e0
eth0 up
athrs17_reg_init_wan done
Max resets limit reached exiting...
athr_gmac_sgmii_setup SGMII done
: cfg1 0x800c0000 cfg2 0x7214
eth1: 00:02:6f:ff:ff:ff
eth1 up
eth0, eth1
Setting 0x18116290 to 0x58b1a14f
eth_set_enetaddr(num=0, addr=ac:86:74:58:47:e0)
Setting new HW address on eth0
New Address is             AC:86:74:58:47:E0
eth_set_enetaddr(num=0, addr=ac:86:74:58:47:e0)
Setting new HW address on eth0
New Address is             AC:86:74:58:47:E0
Hit any key to stop autoboot:  0
ath>
```

#### U-Boot environment variables `International Version`

```
ath> print
bootargs=console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=MR1750
bootcmd=test -n "${preboot}" && run preboot; test -n "${bootseq}" || bootseq=1,2; run set_bootargs_1; run set_bootargs_2; boot ${bootseq}
bootdelay=4
baudrate=115200
ipaddr=192.168.100.9
serverip=192.168.100.8
imagechk=test -n "${check_skip}" || check_skip=1 && datachk vmlinux,rootfs
preboot=flashit 0x80100000 fwupgrade.cfg
bootcmd_0=tftp 0x81000000 vmlinux-initramfs.bin && bootm 0x81000000
bootargs_0=console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=MR1750 root=31:04 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),1280k(kernel),6528k(rootfs),7808k(inactive),64k(ART)
bootcmd_1=run imagechk && bootm 0x9f0b0000
bootcmd_2=run imagechk && bootm 0x9f850000
set_bootargs_1=set bootargs_1 ${bootargs} root=31:04 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),${kernel_size_1}k(kernel),${rootfs_size_1}k(rootfs),7808k(inactive),64k(ART)
set_bootargs_2=set bootargs_2 ${bootargs} root=31:05 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),${kernel_size_2}k(kernel),${rootfs_size_2}k(rootfs),64k(ART)
ethact=eth0
kernel_size_1=1152
rootfs_size_1=6656
kernel_size_2=1152
rootfs_size_2=6656
bootseq=2,1
vmlinux_start_addr=0x9f850000
vmlinux_size=0x00110d86
vmlinux_checksum=d72caa937752ffa22ad6c63fc5fd5be2
rootfs_start_addr=0x9f970000
rootfs_size=0x00340000
rootfs_checksum=11e9401c44d70f25c22c6ca90196b2bb
stdin=serial
stdout=serial
stderr=serial
ethaddr=ac:86:74:58:47:e0

Environment size: 1526/65532 bytes
```

#### Available U-Boot commands `International version`

```
ath> ?
?       - alias for 'help'
autoscr - run script from memory
base    - print or set address offset
bdinfo  - print Board Info structure
boot    - boot default, i.e., run 'bootcmd'
bootd   - boot default, i.e., run 'bootcmd'
bootelf - Boot from an ELF image in memory
bootm   - boot application image from memory
bootp   - boot image via network using BootP/TFTP protocol
bootvx  - Boot vxWorks from an ELF image
cmp     - memory compare
coninfo - print console devices and information
cp      - memory copy
crc32   - checksum calculation
datachk - data validation using the MD5 hash
dhcp    - invoke DHCP client to obtain IP/boot params
echo    - echo args to console
elx_check      - check ELX image
erase   - erase FLASH memory
ethreg  - Switch/PHY Reg rd/wr  utility
exit    - exit script
flashit - batch write data into flash via network using TFTP protocol
flinfo  - print FLASH memory information
go      - start application at address 'addr'
help    - print online help
iminfo  - print header information for application image
itest   - return true/false on integer compare
loop    - infinite loop on address range
mct   - simple RAM test
md      - memory display
mii     - MII utility commands
mm      - memory modify (auto-incrementing)
mtest   - simple RAM test
mw      - memory write (fill)
nfs     - boot image via network using NFS protocol
nm      - memory modify (constant address)
pci     - list and access PCI Configuration Space
ping    - send ICMP ECHO_REQUEST to network host
pll cpu-pll dither ddr-pll dither - Set to change CPU & DDR speed
pll erase
pll get
printenv- print environment variables
progmac - Set ethernet MAC addresses
progmac2 - Set ethernet MAC addresses
protect - enable or disable FLASH write protection
rarpboot- boot image via network using RARP/TFTP protocol
reset   - Perform RESET of the CPU
run     - run commands in an environment variable
saveenv - save environment variables to persistent storage
setenv  - set environment variables
sleep   - delay execution for some time
test    - minimal test like /bin/sh
tftpboot- boot image via network using TFTP protocol
version - print monitor version
```

## Linux

### Serial console `International Version`

```
BusyBox v1.22.1 (2016-10-28 15:35:06 PDT) built-in shell (ash)
Enter 'help' for a list of built-in commands.

  _______                          ________             __
 |       |.-----.-----.-----.  _  |        |.-----.----|  |__
 |   -   ||  _  |  -__|     | |_| |  |  |  ||  -__|__--|     |
 |_______||   __|_____|__|__|     |__|__|__||_____|____|__|__|
          |__|  http://www.open-mesh.com ---------------------
 (c) Open-Mesh, Inc. All rights reserved.
 firmware-ng: fw-ng-r6.1.2-56ac8b2
 Powered by these open source projects:

 http://www.openwrt.org    http://polarssl.org
 http://www.open-mesh.org
 -------------------------------------------------------------
```

#### /etc/inittab

```
::sysinit:/etc/init.d/rcS S boot
::shutdown:/etc/init.d/rcS K shutdown
::askconsole:/bin/keycheck_ashlogin
```

#### /bin/keycheck_ashlogin

```bash
#! /bin/sh

if [ -x /usr/bin/ng_login ]; then
        if ! /usr/bin/ng_login; then
                echo "shell disabled..."
                exit 0
        fi
fi

exec /bin/ash --login
```

#### /usr/bin/ng_nologin `International Version`

```sh
root@mr1750-int:/# ls -al /usr/bin/ng_nologin
ls: /usr/bin/ng_nologin: No such file or directory
```

### Serial console `US Version`

```
shell disabled..Please press Enter to activate this console.
```

#### /usr/bin/ng_nologin `US Version`

```sh
root@mr1750-us:~# ls -alh /usr/bin/ng_login
lrwxrwxrwx    1 root     root           7 Jul  5  2016 /usr/bin/ng_login -> /bin/ng
```

### Kernel command line

```
console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=MR1750 root=31:05
mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),1152k(kernel),6656k(rootfs),64k(ART)
mem=128M rootfstype=squashfs,jffs2 noinitrd
```

### MTD layout

```
dev:    size   erasesize  name
mtd0: 00040000 00010000 "u-boot"
mtd1: 00010000 00010000 "u-boot-env"
mtd2: 00060000 00010000 "custom"
mtd3: 007a0000 00010000 "inactive"
mtd4: 00120000 00010000 "kernel"
mtd5: 00680000 00010000 "rootfs"
mtd6: 00310000 00010000 "rootfs_data"
mtd7: 00010000 00010000 "ART"
```

### CPU details

```
system type             : Qualcomm Atheros QCA9558 ver 1 rev 0
machine                 : OpenMesh MR1750
processor               : 0
cpu model               : MIPS 74Kc V5.0
BogoMIPS                : 358.80
wait instruction        : yes
microsecond timers      : yes
tlb_entries             : 32
extra interrupt vector  : yes
hardware watchpoint     : yes, count: 4, address/irw mask: [0x0ffc, 0x0ffc, 0x0ffb, 0x0ffb]
isa                     : mips1 mips2 mips32r1 mips32r2
ASEs implemented        : mips16 dsp dsp2
shadow register sets    : 1
kscratch registers      : 0
package                 : 0
core                    : 0
VCED exceptions         : not available
VCEI exceptions         : not available
```

### dmesg

```
[    0.000000] Linux version 3.18.8 (fw-builder@fw-builder) (gcc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r44654) ) #1 Fri Oct 28 15:39:58 PDT 2016
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019750 (MIPS 74Kc)
[    0.000000] SoC: Qualcomm Atheros QCA9558 ver 1 rev 0
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 08000000 @ 00000000 (usable)
[    0.000000] User-defined physical RAM map:
[    0.000000]  memory: 08000000 @ 00000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x00000000-0x07ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x07ffffff]
[    0.000000] Initmem setup node 0 [mem 0x00000000-0x07ffffff]
[    0.000000] On node 0 totalpages: 32768
[    0.000000] free_area_init_node: node 0, pgdat 8034a230, node_mem_map 81000000
[    0.000000]   Normal zone: 256 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 32768 pages, LIFO batch:7
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, VIPT, cache aliases, linesize 32 bytes
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0 
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 32512
[    0.000000] Kernel command line:  console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=MR1750 root=31:05 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),1152k(kernel),6656k(rootfs),64k(ART) mem=128M rootfstype=squashfs,jffs2 noinitrd
[    0.000000] PID hash table entries: 512 (order: -1, 2048 bytes)
[    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes)
[    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Writing ErrCtl register=00000000
[    0.000000] Readback ErrCtl register=00000000
[    0.000000] Memory: 126056K/131072K available (2441K kernel code, 111K rwdata, 508K rodata, 196K init, 183K bss, 5016K reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:51
[    0.000000] Clocks: CPU:720.000MHz, DDR:600.000MHz, AHB:240.000MHz, Ref:40.000MHz
[    0.000000] Calibrating delay loop... 358.80 BogoMIPS (lpj=1794048)
[    0.060000] pid_max: default: 32768 minimum: 301
[    0.060000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.070000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.070000] NET: Registered protocol family 16
[    0.080000] MIPS: machine is OpenMesh MR1750
[    0.080000] registering PCI controller with io_map_base unset
[    0.090000] ar724x-pci ar724x-pci.1: PCIe link is down
[    0.090000] registering PCI controller with io_map_base unset
[    0.320000] PCI host bridge to bus 0000:00
[    0.330000] pci_bus 0000:00: root bus resource [mem 0x10000000-0x11ffffff]
[    0.330000] pci_bus 0000:00: root bus resource [io  0x0000]
[    0.340000] pci_bus 0000:00: No busn resource found for root bus, will use [bus 00-ff]
[    0.340000] pci 0000:00:00.0: [168c:003c] type 00 class 0x028000
[    0.340000] pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x001fffff 64bit]
[    0.340000] pci 0000:00:00.0: reg 0x30: [mem 0x00000000-0x0000ffff pref]
[    0.340000] pci 0000:00:00.0: supports D1
[    0.340000] pci 0000:00:00.0: PME# supported from D0 D1 D3hot
[    0.340000] pci_bus 0000:00: busn_res: [bus 00-ff] end is updated to 00
[    0.340000] pci 0000:00:00.0: BAR 0: assigned [mem 0x10000000-0x101fffff 64bit]
[    0.350000] pci 0000:00:00.0: BAR 6: assigned [mem 0x10200000-0x1020ffff pref]
[    0.350000] PCI host bridge to bus 0000:01
[    0.360000] pci_bus 0000:01: root bus resource [mem 0x12000000-0x13ffffff]
[    0.360000] pci_bus 0000:01: root bus resource [io  0x0001]
[    0.370000] pci_bus 0000:01: No busn resource found for root bus, will use [bus 01-ff]
[    0.370000] pci_bus 0000:01: busn_res: [bus 01-ff] end is updated to 01
[    0.370000] pci 0000:00:00.0: using irq 40 for pin 1
[    0.380000] Switched to clocksource MIPS
[    0.380000] NET: Registered protocol family 2
[    0.390000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.390000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.400000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.400000] TCP: reno registered
[    0.410000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.410000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.420000] NET: Registered protocol family 1
[    0.420000] PCI: CLS 0 bytes, default 32
[    0.420000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.440000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.440000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.450000] msgmni has been set to 246
[    0.460000] io scheduler noop registered
[    0.470000] io scheduler deadline registered (default)
[    0.470000] Serial: 8250/16550 driver, 1 ports, IRQ sharing disabled
[    0.480000] console [ttyS0] disabled
[    0.500000] serial8250.0: ttyS0 at MMIO 0x18020000 (irq = 11, base_baud = 2500000) is a 16550A
[    0.510000] console [ttyS0] enabled
[    0.520000] bootconsole [early0] disabled
[    0.530000] m25p80 spi0.0: found mx25l12805d, expected m25p80
[    0.530000] m25p80 spi0.0: mx25l12805d (16384 Kbytes)
[    0.540000] 7 cmdlinepart partitions found on MTD device spi0.0
[    0.540000] Creating 7 MTD partitions on "spi0.0":
[    0.550000] 0x000000000000-0x000000040000 : "u-boot"
[    0.560000] 0x000000040000-0x000000050000 : "u-boot-env"
[    0.560000] 0x000000050000-0x0000000b0000 : "custom"
[    0.570000] 0x0000000b0000-0x000000850000 : "inactive"
[    0.570000] 0x000000850000-0x000000970000 : "kernel"
[    0.580000] 0x000000970000-0x000000ff0000 : "rootfs"
[    0.580000] mtd: device 5 (rootfs) set to be root filesystem
[    0.590000] 1 squashfs-split partitions found on MTD device rootfs
[    0.600000] 0x000000ce0000-0x000000ff0000 : "rootfs_data"
[    0.600000] 0x000000ff0000-0x000001000000 : "ART"
[    0.610000] TCP: cubic registered
[    0.610000] NET: Registered protocol family 17
[    0.620000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load br_netfilter if you need this.
[    0.630000] Bridge firewalling registered
[    0.640000] 8021q: 802.1Q VLAN Support v1.8
[    0.650000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.660000] Freeing unused kernel memory: 196K (8035f000 - 80390000)
[    1.360000] init: Console is alive
[    2.850000] libphy: ag71xx_mdio: probed
[    3.520000] ag71xx ag71xx.0: connected to PHY at ag71xx-mdio.0:05 [uid=004dd072, driver=Atheros 8035 ethernet]
[    3.530000] eth0: Atheros AG71xx at 0xb9000000, irq 4, mode:RGMII
[    3.540000] Button Hotplug driver version 0.4.1
[    3.540000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[    4.380000] init: - preinit -
[    5.110000] jffs2: notice: (294) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[    5.130000] mount_root: switching to jffs2 overlay
[    5.260000] procd: - early -
[    5.860000] procd: - ubus -
[    6.860000] random: ubusd urandom read with 11 bits of entropy available
[    6.880000] procd: - init -
[    7.890000] NET: Registered protocol family 10
[    7.890000] tun: Universal TUN/TAP device driver, 1.6
[    7.900000] tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
[    7.910000] ip6_tables: (C) 2000-2006 Netfilter Core Team
[    7.920000] Netfilter messages via NETLINK v0.30.
[    7.930000] ip_set: protocol 6
[    7.950000] nf_conntrack version 0.5.0 (1972 buckets, 7888 max)
[    7.970000] classifier_skype: module license 'proprietary' taints kernel.
[    7.970000] Disabling lock debugging due to kernel taint
[    8.000000] i2c /dev entries driver
[    8.000000] Loading modules backported from Linux version master-2014-11-04-0-gf3660a2
[    8.010000] Backport generated by backports.git backports-20141023-2-g4ff890b
[    8.030000] cfg80211: Calling CRDA to update world regulatory domain
[    8.040000] cfg80211: World regulatory domain updated:
[    8.050000] cfg80211:  DFS Master region: unset
[    8.050000] cfg80211:   (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp), (dfs_cac_time)
[    8.060000] cfg80211:   (2402000 KHz - 2472000 KHz @ 40000 KHz), (N/A, 2000 mBm), (N/A)
[    8.070000] cfg80211:   (2457000 KHz - 2482000 KHz @ 40000 KHz), (N/A, 2000 mBm), (N/A)
[    8.080000] cfg80211:   (2474000 KHz - 2494000 KHz @ 20000 KHz), (N/A, 2000 mBm), (N/A)
[    8.080000] cfg80211:   (5170000 KHz - 5250000 KHz @ 160000 KHz), (N/A, 2000 mBm), (N/A)
[    8.090000] cfg80211:   (5250000 KHz - 5330000 KHz @ 160000 KHz), (N/A, 2000 mBm), (0 s)
[    8.100000] cfg80211:   (5490000 KHz - 5730000 KHz @ 160000 KHz), (N/A, 2000 mBm), (0 s)
[    8.110000] cfg80211:   (5735000 KHz - 5835000 KHz @ 80000 KHz), (N/A, 2000 mBm), (N/A)
[    8.120000] cfg80211:   (57240000 KHz - 63720000 KHz @ 2160000 KHz), (N/A, 0 mBm), (N/A)
[    8.270000] PCI: Enabling device 0000:00:00.0 (0000 -> 0002)
[    8.270000] ath10k_pci 0000:00:00.0: pci irq legacy interrupts 0 irq_mode 0 reset_mode 0
[   10.250000] ath10k_pci 0000:00:00.0: qca988x hw2.0 (0x4100016c, 0x043202ff) fw 10.2-00082-4-2 api 3 htt 2.1 wmi 65.109.0.0 cal file
[   10.260000] ath10k_pci 0000:00:00.0: debug 1 debugfs 1 tracing 0 dfs 1 testmode 1
[   10.880000] ath: EEPROM regdomain: 0x0
[   10.880000] ath: EEPROM indicates default country code should be used
[   10.880000] ath: doing EEPROM country->regdmn map search
[   10.880000] ath: country maps to regdmn code: 0x3a
[   10.880000] ath: Country alpha2 being used: US
[   10.880000] ath: Regpair used: 0x3a
[   10.880000] cfg80211: Calling CRDA for country: US
[   10.880000] cfg80211: Regulatory domain changed to country: US
[   10.890000] cfg80211:  DFS Master region: FCC
[   10.890000] cfg80211:   (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp), (dfs_cac_time)
[   10.900000] cfg80211:   (2402000 KHz - 2472000 KHz @ 40000 KHz), (N/A, 3000 mBm), (N/A)
[   10.910000] cfg80211:   (5170000 KHz - 5250000 KHz @ 80000 KHz), (N/A, 1700 mBm), (N/A)
[   10.920000] cfg80211:   (5250000 KHz - 5330000 KHz @ 80000 KHz), (N/A, 2300 mBm), (0 s)
[   10.930000] cfg80211:   (5735000 KHz - 5835000 KHz @ 80000 KHz), (N/A, 3000 mBm), (N/A)
[   10.940000] cfg80211:   (57240000 KHz - 63720000 KHz @ 2160000 KHz), (N/A, 4000 mBm), (N/A)
[   11.010000] batman_adv: B.A.T.M.A.N. advanced 2014.1.0 (compatibility version 15) loaded
[   11.040000] u32 classifier
[   11.040000]     input device check on
[   11.040000]     Actions configured
[   11.050000] Mirror/redirect action on
[   11.080000] netem: version 1.3
[   11.190000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   11.220000] ip_tables: (C) 2000-2006 Netfilter Core Team
[   11.410000] xt_time: kernel timezone is -0000
[   11.420000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   11.470000] ath: EEPROM regdomain: 0x0
[   11.470000] ath: EEPROM indicates default country code should be used
[   11.470000] ath: doing EEPROM country->regdmn map search
[   11.470000] ath: country maps to regdmn code: 0x3a
[   11.470000] ath: Country alpha2 being used: US
[   11.470000] ath: Regpair used: 0x3a
[   11.480000] ieee80211 phy1: Selected rate control algorithm 'minstrel_ht'
[   11.490000] ieee80211 phy1: Atheros AR9550 Rev:0 mem=0xb8100000, irq=47
[   11.500000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   11.520000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   13.950000] ath9k: DEAF fix v0.1
[   14.840000] IPv6: ADDRCONF(NETDEV_UP): mesh0: link is not ready
[   14.870000] IPv6: ADDRCONF(NETDEV_UP): br-ssid2: link is not ready
[   14.870000] batman_adv: bat0: Adding interface: mesh0
[   14.880000] batman_adv: bat0: Interface activated: mesh0
[   14.890000] 8021q: adding VLAN 0 to HW filter on device bat0
[   14.890000] device bat0.32 entered promiscuous mode
[   14.900000] device bat0 entered promiscuous mode
[   14.900000] br-ssid2: port 1(bat0.32) entered forwarding state
[   14.910000] br-ssid2: port 1(bat0.32) entered forwarding state
[   14.920000] IPv6: ADDRCONF(NETDEV_CHANGE): br-ssid2: link becomes ready
[   14.930000] IPv6: ADDRCONF(NETDEV_UP): br-ssid1: link is not ready
[   14.930000] device bat0.11 entered promiscuous mode
[   14.940000] br-ssid1: port 1(bat0.11) entered forwarding state
[   14.950000] br-ssid1: port 1(bat0.11) entered forwarding state
[   14.950000] IPv6: ADDRCONF(NETDEV_CHANGE): br-ssid1: link becomes ready
[   15.000000] device bat0.3 entered promiscuous mode
[   15.000000] br-meship: port 1(bat0.3) entered forwarding state
[   15.010000] br-meship: port 1(bat0.3) entered forwarding state
[   15.080000] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[   15.090000] device eth0 entered promiscuous mode
[   15.090000] IPv6: ADDRCONF(NETDEV_UP): br-lan1: link is not ready
[   15.100000] mesh0: Created IBSS using preconfigured BSSID 02:ca:fe:ca:ca:40
[   15.110000] mesh0: Creating new IBSS network, BSSID 02:ca:fe:ca:ca:40
[   15.120000] IPv6: ADDRCONF(NETDEV_CHANGE): mesh0: link becomes ready
[   15.340000] batman_adv: bat0: distributed_arp_table: Changing from: enabled to: disabled
[   15.350000] batman_adv: bat0: New skb mark for extended isolation: 0x40000000/0x40000000
[   15.360000] batman_adv: bat0: orig_interval: Changing from: 1000 to: 5000
[   28.550000] eth0: link up (100Mbps/Full duplex)
[   28.550000] eth0: link up (100Mbps/Full duplex)
[   28.560000] br-lan1: port 1(eth0) entered forwarding state
[   28.570000] br-lan1: port 1(eth0) entered forwarding state
[   28.570000] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
[   28.580000] start loopback test
[   28.590000] IPv6: ADDRCONF(NETDEV_CHANGE): br-lan1: link becomes ready
[   29.920000] br-ssid2: port 1(bat0.32) entered forwarding state
[   30.000000] br-ssid1: port 1(bat0.11) entered forwarding state
[   30.040000] br-meship: port 1(bat0.3) entered forwarding state
[   30.110000] random: nonblocking pool is initialized
[   43.600000] br-lan1: port 1(eth0) entered forwarding state
[   54.460000] ath10k_pci 0000:00:00.0: failed to receive initialized event from target: 00000000
[   54.470000] ath10k_pci 0000:00:00.0: failed to wait for target to init: -145
[   54.780000] ath10k_pci 0000:00:00.0: failed to warm reset (attempt 1 out of 3): -145
[   56.130000] IPv6: ADDRCONF(NETDEV_UP): ap1_2: link is not ready
[   56.140000] device ap1_2 entered promiscuous mode
[   56.140000] cfg80211: Calling CRDA for country: CZ
[   56.160000] cfg80211: Regulatory domain changed to country: CZ
[   56.170000] cfg80211:  DFS Master region: ETSI
[   56.170000] cfg80211:   (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp), (dfs_cac_time)
[   56.180000] cfg80211:   (2400000 KHz - 2483000 KHz @ 40000 KHz), (N/A, 2000 mBm), (N/A)
[   56.190000] cfg80211:   (5150000 KHz - 5250000 KHz @ 80000 KHz), (N/A, 2300 mBm), (N/A)
[   56.200000] cfg80211:   (5250000 KHz - 5350000 KHz @ 80000 KHz), (N/A, 2000 mBm), (0 s)
[   56.210000] cfg80211:   (5470000 KHz - 5725000 KHz @ 80000 KHz), (N/A, 2700 mBm), (0 s)
[   56.220000] cfg80211:   (57240000 KHz - 65880000 KHz @ 2160000 KHz), (N/A, 4000 mBm), (N/A)
```

### OpenWRT version
```
DISTRIB_ID='OpenWrt'
DISTRIB_RELEASE='Bleeding Edge'
DISTRIB_REVISION='r44654'
DISTRIB_CODENAME='chaos_calmer'
DISTRIB_TARGET='ar71xx/generic'
DISTRIB_DESCRIPTION='OpenWrt Chaos Calmer r44654'
DISTRIB_TAINTS='no-all busybox'
```

### Banner
```
  _______                          ________             __
 |       |.-----.-----.-----.  _  |        |.-----.----|  |__
 |   -   ||  _  |  -__|     | |_| |  |  |  ||  -__|__--|     |
 |_______||   __|_____|__|__|     |__|__|__||_____|____|__|__|
          |__|  http://www.open-mesh.com ---------------------
 (c) Open-Mesh, Inc. All rights reserved.
 firmware-ng: fw-ng-r6.1.2-56ac8b2
 Powered by these open source projects:

 http://www.openwrt.org    http://polarssl.org
 http://www.open-mesh.org
 -------------------------------------------------------------
```

### Processes
```
  PID USER       VSZ STAT COMMAND
    1 root      1336 S    /sbin/procd
    2 root         0 SW   [kthreadd]
    3 root         0 SW   [ksoftirqd/0]
    5 root         0 SW<  [kworker/0:0H]
    7 root         0 SW<  [khelper]
   31 root         0 SW<  [writeback]
   60 root         0 SW<  [bioset]
   63 root         0 SW<  [kblockd]
   65 root         0 SW   [kswapd0]
   66 root         0 SW   [kworker/0:1]
   67 root         0 SW   [fsnotify_mark]
  153 root         0 SW   [spi0]
  170 root         0 SW<  [deferwq]
  251 root         0 SW   [kworker/0:2]
  296 root         0 SWN  [jffs2_gcd_mtd6]
  373 root       884 S    /sbin/ubusd
  374 root      1396 S    /bin/ash --login
  605 root         0 SW<  [ipv6_addrconf]
  651 root         0 SW<  [cfg80211]
  666 root         0 SW<  [ath10k_wq]
  686 root         0 SW<  [bat_events]
  927 root      2116 S    /sbin/health_care start
  931 root      2092 S    /sbin/lonely start
  937 root      1384 S    {om-watchdog} /bin/sh /sbin/om-watchdog 16
  954 root      1044 S    /sbin/logd -S 16
  961 root      2184 S    /sbin/netconfigd start
 1014 root      1388 S    /usr/sbin/crond -f -c /etc/crontabs -l 10
 1052 root      1152 S    /usr/sbin/dropbear -F -P /var/run/dropbear.1.pid -s -g -p 22 -K 300
 1097 root      1748 S    wpa_supplicant -B -P /var/run/wifi-mesh0.pid -D nl80211 -i mesh0 -c /var/run/wpa_supplicant-mesh0.conf
 1192 root       880 S    ifplugd -b -q -d 0 -i eth0 -r /lib/netconfigd/ifplugd.script
 1197 root      1288 S    /usr/sbin/syslog-ng
 1229 root      1108 S    /usr/sbin/alfred -i bat0.989 -b bat0
 1275 root      1592 S    /usr/sbin/uhttpd -f -h /www -r mr1750-int -x /cgi-bin -l / -L /usr/share/udsplash/udsplash.lua -t 60 -T 3
 1430 root      2048 S    /sbin/orphand start
 1466 root      1388 S    /usr/sbin/ntpd -n -S /usr/sbin/ntpd-hotplug -p 0.openwrt.pool.ntp.org -p 1.openwrt.pool.ntp.org -p 2.open
 1573 root      1384 S    udhcpc -p /var/run/udhcpc.br-lan1.pid -i br-lan1 -s /lib/netconfigd/dhcp.script -b -t 0
 1718 root         0 SW   [kworker/u2:3]
 1725 root      1812 S    hostapd -P /var/run/hostapd-phy0.pid -B /var/run/hostapd-phy0.conf
 1779 root      1812 S    hostapd -P /var/run/hostapd-phy1.pid -B /var/run/hostapd-phy1.conf
 1954 root      2424 S    /usr/sbin/udshape -s --lock /tmp/.switch2jffs
 1956 root      2324 S    /usr/sbin/udsplash -s --lock /tmp/.switch2jffs
 2762 root       984 S    /usr/sbin/anyip SERVER
 2925 nobody     960 S    /usr/sbin/dnsmasq -C /var/etc/dnsmasq.conf -k
 2970 root      2048 S    /sbin/dashboard_controller start
 2985 root      2092 S    /sbin/connkeeper start
 2986 root      1380 S    /bin/sh -c curl -qs --connect-timeout 1980 http://connkeeper.cloudtrax.com:80/router/listen/AC:86:74:58:4
 2987 root      1576 S    curl -qs --connect-timeout 1980 http://connkeeper.cloudtrax.com:80/router/listen/AC:86:74:58:47:E0
 4651 root         0 SW   [kworker/u2:0]
 6689 root         0 SW   [kworker/u2:1]
 7350 root         0 SW   [kworker/0:0]
 7444 root      1376 S    sleep 180
 7666 root      1220 S    /usr/sbin/dropbear -F -P /var/run/dropbear.1.pid -s -g -p 22 -K 300
 7671 root      1384 S    ash -c ps w
 7672 root      1384 R    ps w
```

### Loaded kernel modules

```
UDSMARK                 1088 12 
act_ipt                 2432  0 
act_mirred              2336  3 
act_police              3168  0 
act_skbedit             1728  2 
ag71xx                 22029  0 
arc4                    1312  4 
ath                    21620  4 ath9k
ath10k_core           141894  1 ath10k_pci
ath10k_pci             22093  0 
ath9k                 106900  0 
ath9k_common           12093  1 ath9k
ath9k_hw              393707  2 ath9k
batman_adv            122470  0 
button_hotplug          2816  0 
cfg80211              202515  5 ath9k
classifier_bittorrent   10575  0 
classifier_content    201910  0 
classifier_dns         11664  0 
classifier_netblock     3280  0 
classifier_rtmp        13544  0 
classifier_skype        3968  0 
classifier_ssl          2080  0 
cls_basic               3008  0 
cls_flow                5040  0 
cls_fw                  3456  2 
cls_route               4560  0 
cls_tcindex             4256  0 
cls_u32                 6176  5 
compat                   651  5 ath9k
crc16                   1015  1 batman_adv
crc32c_generic           928  1 
crc_ccitt               1019  0 
crypto_blkcipher       10487  1 arc4
crypto_hash             9698  2 libcrc32c
em_cmp                   736  0 
em_meta                 4512  0 
em_nbyte                 720  0 
em_text                 1344  0 
em_u32                   576  0 
filter_group            8118  0 
gpio_button_hotplug     4480  0 
hwmon                   1988  1 tmp421
i2c_dev                 3920  0 
ifb                     2640  0 
input_core             24510  2 input_polldev
input_polldev           2373  0 
ip6_tables              9281  3 ip6table_raw
ip6t_REJECT             1184  8 
ip6table_filter          608  1 
ip6table_mangle         1072  1 
ip6table_raw             576  0 
ip_set                 21476 12 xt_set
ip_set_bitmap_ip        6032  0 
ip_set_bitmap_ipmac     5824  0 
ip_set_bitmap_port      5328  0 
ip_set_hash_ip         15120  4 
ip_set_hash_ipport     15840  0 
ip_set_hash_ipportip   16736  0 
ip_set_hash_ipportnet   21808  0 
ip_set_hash_net        18784  0 
ip_set_hash_netiface   20912  0 
ip_set_hash_netport    20464  0 
ip_set_list_set         6688  0 
ip_tables               9421  4 iptable_nat
ipt_ECN                 1376  0 
ipt_MASQUERADE           624  1 
ipt_REJECT               912  8 
iptable_filter           672  1 
iptable_mangle           944  1 
iptable_nat              768  1 
iptable_raw              640  0 
ipv6                  255816 34 nf_conntrack_ipv6
kernel_classifier      13689498 classifier_dns
libcrc32c                583  1 batman_adv
mac80211              374079  4 ath9k
nf_conntrack           52265 33 nf_nat_pptp
nf_conntrack_amanda     1824  1 nf_nat_amanda
nf_conntrack_broadcast     861  1 nf_conntrack_snmp
nf_conntrack_ftp        5280  1 nf_nat_ftp
nf_conntrack_h323      34543  1 nf_nat_h323
nf_conntrack_ipv4       4672506 
nf_conntrack_ipv6       4960504 
nf_conntrack_irc        2816  1 nf_nat_irc
nf_conntrack_pptp       3168  1 nf_nat_pptp
nf_conntrack_proto_gre    2878  1 nf_conntrack_pptp
nf_conntrack_sip       17901  1 nf_nat_sip
nf_conntrack_snmp        784  1 nf_nat_snmp_basic
nf_conntrack_tftp       2832  1 nf_nat_tftp
nf_defrag_ipv4           838  1 nf_conntrack_ipv4
nf_defrag_ipv6          9063  1 nf_conntrack_ipv6
nf_log_common           2479  2 nf_log_ipv4
nf_log_ipv4             3136  0 
nf_log_ipv6             3296  0 
nf_nat                  8875 13 nf_nat_pptp
nf_nat_amanda            768  0 
nf_nat_ftp              1200  0 
nf_nat_h323             4816  0 
nf_nat_ipv4             3665  1 iptable_nat
nf_nat_irc               976  0 
nf_nat_masquerade_ipv4    1388  1 ipt_MASQUERADE
nf_nat_pptp             1488  0 
nf_nat_proto_gre         864  1 nf_nat_pptp
nf_nat_sip              6960  0 
nf_nat_snmp_basic       6944  0 
nf_nat_tftp              560  0 
nf_reject_ipv4          1955  1 ipt_REJECT
nf_reject_ipv6          2023  1 ip6t_REJECT
nfnetlink               3995  2 ip_set
sch_codel               4096  0 
sch_dsmark              3600  0 
sch_gred                6224  0 
sch_hfsc               13344  0 
sch_htb                12560  4 
sch_ingress              944  2 
sch_netem               6864  2 
sch_prio                3184  0 
sch_red                 4352  0 
sch_sfq                 8048  0 
sch_tbf                 5104  0 
tc_classid_mapper        848  1 
tmp421                  2496  0 
ts_bm                   1392  0 
ts_fsm                  2528  0 
ts_kmp                  1328  5 
tun                    15135  0 
udsmac                   752  0 
x_tables               10741 53 ipt_REJECT
xt_CLASSIFY              576  0 
xt_CT                   2320  0 
xt_DSCP                 1504  0 
xt_HL                   1296  0 
xt_LOG                   768  0 
xt_NETMAP               1168  0 
xt_REDIRECT             1056  8 
xt_TCPMSS               2608  0 
xt_addrtype             2144  0 
xt_comment               480  0 
xt_connbytes            1488 20 
xt_connlimit            3376  0 
xt_connmark             1216  0 
xt_conntrack            2160  9 
xt_dscp                  992  0 
xt_ecn                  1296  0 
xt_helper                880  0 
xt_hl                    800  0 
xt_id                    480  0 
xt_length                688  0 
xt_limit                 992  0 
xt_mac                   624  0 
xt_mark                  6721506 
xt_multiport            1184 96 
xt_nat                  1072  0 
xt_owner                 688  0 
xt_physdev              1344 58 
xt_pkttype               624  6 
xt_quota                 736  0 
xt_recent               6336  0 
xt_set                  4240  8 
xt_state                 688  0 
xt_statistic             784  0 
xt_string                736  0 
xt_tcpmss                992  0 
xt_tcpudp               1696113 
xt_time                 1632  0 
```
