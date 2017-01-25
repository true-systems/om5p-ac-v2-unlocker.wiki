[Open Mesh OM5P-AC](http://www.open-mesh.com/products/access-points/grp-om5p-ac-cloud-access-point.html) is Dual Band 802.11ac access point.

## Hardware

### PCB (top)

![](http://projects.dymacz.pl/om5p-ac-v2_unlocker/img/om5p-ac_v2__pcb-top.jpg)

\* _FLASH chip adapter is not installed by the vendor_

### PCB (bottom)

![](http://projects.dymacz.pl/om5p-ac-v2_unlocker/img/om5p-ac_v2__pcb-bottom.jpg)

## U-Boot

### U-Boot boot log

```
U-Boot 1.1.4-gea06b91f-dirty (Oct 19 2015 - 17:01:33)
ELX version: 1.0.2

7479PLC - Scorpion 1.0DRAM:
sri
Scorpion 1.0
ath_ddr_initial_config(178): (16bit) ddr2 init
tap = 0x00000003
Tap (low, high) = (0x2, 0x20)
Tap values = (0x11, 0x11, 0x11, 0x11)
128 MB
Flash Manuf Id 0xc2, DeviceId0 0x20, DeviceId1 0x18
Flash [MX25L12845E] sectors: 256
Flash: 16 MB
*** Warning *** : PCIe_2 WLAN Module not found !!!
In:    serial
Out:   serial
Err:   serial
Net:   ath_gmac_enet_initialize...
athrs_sgmii_res_cal: cal value = 0x1
Fetching MAC Address from 0x87fee30c
Fetching MAC Address from 0x87fee30c
<0>ath_gmac_enet_initialize: reset mask:c02200
Scorpion ---->8035 PHY*
AR8035 PHY reg init
: cfg1 0x80000000 cfg2 0x7114
eth0: ac:86:74:66:58:20
AR8035 found!
[0:4]Phy ID 4d:d072
Port 0, Neg Success
eth0 up
Scorpion ---->8033 PHY*
AR8033 PHY init
Phy ID 4d:d074
athrs_ar8033_reg_init: Done 8111
Max resets limit reached exiting...
athr_gmac_sgmii_setup SGMII done
: cfg1 0x800c0000 cfg2 0x7214
eth1: ac:86:74:66:58:21
eth1 up
eth0, eth1
Setting 0x18116290 to 0x458ba14f
Hit any key to stop autoboot:  0
U-boot shell is disabled for this device
```

### U-Boot environment variables

```
ath> printenv
bootdelay=2
baudrate=115200
ethaddr="00:AA:BB:CC:DD:10"
ipaddr=192.168.100.9
serverip=192.168.100.8
dir=
lu=tftp 0x80060000 ${dir}u-boot.bin&&erase 0x9f000000 +$filesize&&cp.b $fileaddr 0x9f000000 $filesize
lf=tftp 0x80060000 ${dir}7479PLC${bc}-jffs2&&erase 0x9f050000 +0x630000&&cp.b $fileaddr 0x9f050000 $filesize
lk=tftp 0x80060000 ${dir}vmlinux${bc}.lzma.uImage&&erase 0x9f680000 +$filesize&&cp.b $fileaddr 0x9f680000 $filesize
bootcmd_1=run imagechk && bootm 0x9f0b0000
bootcmd_2=run imagechk && bootm 0x9f850000
preboot=flashit 0x80100000 fwupgrade.cfg
imagechk=test -n "${check_skip}" || check_skip=1 && datachk vmlinux,rootfs
bootcmd_0=tftp 0x81000000 vmlinux-initramfs.bin && bootm 0x81000000
bootargs_0=${bootargs} root=31:04 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),1280k(kernel),6528k(rootfs),7808k(inactive),64k(ART)
set_bootargs_1=set bootargs_1 ${bootargs} root=31:04 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),${kernel_size_1}k(kernel),${rootfs_size_1}k(rootfs),7808k(inactive),64k(ART)
set_bootargs_2=set bootargs_2 ${bootargs} root=31:05 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),${kernel_size_2}k(kernel),${rootfs_size_2}k(rootfs),64k(ART)
bootargs_1=console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=OM5P-ACv2 root=31:04 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),1152k(kernel),6656k(rootfs),7808k(inactive),64k(ART)
bootargs_2=console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=OM5P-ACv2 root=31:05 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),k(kernel),k(rootfs),64k(ART)
bootargs=console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=OM5P-ACv2
bootcmd=test -n "${preboot}" && run preboot; test -n "${bootseq}" || bootseq=1,2; run set_bootargs_1; run set_bootargs_2; boot "${bootseq}"
ethact=eth0
vmlinux_start_addr=0x9f0b0000
vmlinux_size=0x00110bea
vmlinux_checksum=82046ca42542b74099fe178ebadb2ae1
rootfs_start_addr=0x9f1d0000
rootfs_size=0x00340000
rootfs_checksum=58de6f7c12a26a733e3870211644b343
bootseq=1,2
kernel_size_1=1152
rootfs_size_1=6656
stdin=serial
stdout=serial
stderr=serial

Environment size: 2187/65532 bytes
```

### Available U-Boot commands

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

### Serial console

```
shell disabled..Please press Enter to activate this console.
```

### /etc/inittab

```
::sysinit:/etc/init.d/rcS S boot
::shutdown:/etc/init.d/rcS K shutdown
::askconsole:/bin/keycheck_ashlogin
```

### /bin/keycheck_ashlogin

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

### /usr/bin/ng_nologin

```sh
root@om5p:~# ls -alh /usr/bin/ng_login
lrwxrwxrwx    1 root     root           7 Jul  5  2016 /usr/bin/ng_login -> /bin/ng
```

### Kernel command line

```
console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=OM5P-ACv2 root=31:05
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
system type		: Qualcomm Atheros QCA9558 ver 1 rev 0
machine			: OpenMesh OM5P ACv2
processor		: 0
cpu model		: MIPS 74Kc V5.0
BogoMIPS		: 358.80
wait instruction	: yes
microsecond timers	: yes
tlb_entries		: 32
extra interrupt vector	: yes
hardware watchpoint	: yes, count: 4, address/irw mask: [0x0ffc, 0x0ffc, 0x0ffb, 0x0ffb]
isa			: mips1 mips2 mips32r1 mips32r2
ASEs implemented	: mips16 dsp dsp2
shadow register sets	: 1
kscratch registers	: 0
package			: 0
core			: 0
VCED exceptions		: not available
VCEI exceptions		: not available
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
[    0.000000] Kernel command line:  console=ttyS0,115200 rootfstype=squashfs,jffs2 init=/etc/preinit board=OM5P-ACv2 root=31:05 mtdparts=spi0.0:256k(u-boot),64k(u-boot-env),384k(custom),7808k(inactive),1152k(kernel),6656k(rootfs),64k(ART) mem=128M rootfstype=squashfs,jffs2 noinitrd
[    0.000000] PID hash table entries: 512 (order: -1, 2048 bytes)
[    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes)
[    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Writing ErrCtl register=00000000
[    0.000000] Readback ErrCtl register=00000000
[    0.000000] Memory: 126056K/131072K available (2441K kernel code, 111K rwdata, 508K rodata, 196K init, 183K bss, 5016K reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:51
[    0.000000] Clocks: CPU:720.000MHz, DDR:600.000MHz, AHB:200.000MHz, Ref:40.000MHz
[    0.000000] Calibrating delay loop... 358.80 BogoMIPS (lpj=1794048)
[    0.060000] pid_max: default: 32768 minimum: 301
[    0.060000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.070000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.070000] NET: Registered protocol family 16
[    0.080000] MIPS: machine is OpenMesh OM5P ACv2
[    0.520000] registering PCI controller with io_map_base unset
[    0.520000] ar724x-pci ar724x-pci.1: PCIe link is down
[    0.530000] registering PCI controller with io_map_base unset
[    0.540000] i2c-gpio i2c-gpio.0: using pins 19 (SDA) and 18 (SCL)
[    0.540000] PCI host bridge to bus 0000:00
[    0.550000] pci_bus 0000:00: root bus resource [mem 0x10000000-0x11ffffff]
[    0.550000] pci_bus 0000:00: root bus resource [io  0x0000]
[    0.560000] pci_bus 0000:00: No busn resource found for root bus, will use [bus 00-ff]
[    0.560000] pci 0000:00:00.0: [168c:003c] type 00 class 0x028000
[    0.560000] pci 0000:00:00.0: reg 0x10: [mem 0x00000000-0x001fffff 64bit]
[    0.560000] pci 0000:00:00.0: reg 0x30: [mem 0x00000000-0x0000ffff pref]
[    0.560000] pci 0000:00:00.0: supports D1
[    0.560000] pci 0000:00:00.0: PME# supported from D0 D1 D3hot
[    0.560000] pci_bus 0000:00: busn_res: [bus 00-ff] end is updated to 00
[    0.560000] pci 0000:00:00.0: BAR 0: assigned [mem 0x10000000-0x101fffff 64bit]
[    0.570000] pci 0000:00:00.0: BAR 6: assigned [mem 0x10200000-0x1020ffff pref]
[    0.570000] PCI host bridge to bus 0000:01
[    0.580000] pci_bus 0000:01: root bus resource [mem 0x12000000-0x13ffffff]
[    0.580000] pci_bus 0000:01: root bus resource [io  0x0001]
[    0.590000] pci_bus 0000:01: No busn resource found for root bus, will use [bus 01-ff]
[    0.590000] pci_bus 0000:01: busn_res: [bus 01-ff] end is updated to 01
[    0.590000] pci 0000:00:00.0: using irq 40 for pin 1
[    0.600000] Switched to clocksource MIPS
[    0.600000] NET: Registered protocol family 2
[    0.610000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.610000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.620000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.620000] TCP: reno registered
[    0.630000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.630000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.640000] NET: Registered protocol family 1
[    0.640000] PCI: CLS 0 bytes, default 32
[    0.640000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.660000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.660000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.670000] msgmni has been set to 246
[    0.680000] io scheduler noop registered
[    0.690000] io scheduler deadline registered (default)
[    0.690000] Serial: 8250/16550 driver, 1 ports, IRQ sharing disabled
[    0.700000] console [ttyS0] disabled
[    0.720000] serial8250.0: ttyS0 at MMIO 0x18020000 (irq = 11, base_baud = 2500000) is a 16550A
[    0.730000] console [ttyS0] enabled
[    0.740000] bootconsole [early0] disabled
[    0.750000] m25p80 spi0.0: mx25l12805d (16384 Kbytes)
[    0.760000] 7 cmdlinepart partitions found on MTD device spi0.0
[    0.760000] Creating 7 MTD partitions on "spi0.0":
[    0.770000] 0x000000000000-0x000000040000 : "u-boot"
[    0.770000] 0x000000040000-0x000000050000 : "u-boot-env"
[    0.780000] 0x000000050000-0x0000000b0000 : "custom"
[    0.780000] 0x0000000b0000-0x000000850000 : "inactive"
[    0.790000] 0x000000850000-0x000000970000 : "kernel"
[    0.800000] 0x000000970000-0x000000ff0000 : "rootfs"
[    0.800000] mtd: device 5 (rootfs) set to be root filesystem
[    0.810000] 1 squashfs-split partitions found on MTD device rootfs
[    0.810000] 0x000000ce0000-0x000000ff0000 : "rootfs_data"
[    0.820000] 0x000000ff0000-0x000001000000 : "ART"
[    0.830000] TCP: cubic registered
[    0.830000] NET: Registered protocol family 17
[    0.840000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load br_netfilter if you need this.
[    0.850000] Bridge firewalling registered
[    0.850000] 8021q: 802.1Q VLAN Support v1.8
[    0.870000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.880000] Freeing unused kernel memory: 196K (8035f000 - 80390000)
[    1.640000] init: Console is alive
[    3.250000] libphy: ag71xx_mdio: probed
[    3.270000] libphy: ag71xx_mdio: probed
[    3.940000] ag71xx ag71xx.0: connected to PHY at ag71xx-mdio.0:04 [uid=004dd072, driver=Atheros 8035 ethernet]
[    3.950000] eth0: Atheros AG71xx at 0xb9000000, irq 4, mode:RGMII
[    4.620000] ag71xx ag71xx.1: connected to PHY at ag71xx-mdio.1:01 [uid=004dd074, driver=Atheros 8031/8033 ethernet]
[    4.630000] eth1: Atheros AG71xx at 0xba000000, irq 5, mode:SGMII
[    4.640000] Button Hotplug driver version 0.4.1
[    4.650000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[    5.650000] init: - preinit -
[    6.470000] jffs2: notice: (303) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[    6.490000] mount_root: switching to jffs2 overlay
[    6.650000] procd: - early -
[    7.280000] procd: - ubus -
[    8.280000] random: ubusd urandom read with 13 bits of entropy available
[    8.300000] procd: - init -
[   10.700000] NET: Registered protocol family 10
[   10.710000] tun: Universal TUN/TAP device driver, 1.6
[   10.710000] tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
[   10.720000] ip6_tables: (C) 2000-2006 Netfilter Core Team
[   10.740000] Netfilter messages via NETLINK v0.30.
[   10.750000] ip_set: protocol 6
[   10.770000] nf_conntrack version 0.5.0 (1972 buckets, 7888 max)
[   10.780000] classifier_skype: module license 'proprietary' taints kernel.
[   10.790000] Disabling lock debugging due to kernel taint
[   10.810000] i2c /dev entries driver
[   10.820000] Loading modules backported from Linux version master-2015-10-26-0-g28c26cb
[   10.830000] Backport generated by backports.git backports-20150903-4-g12cf266
[   10.860000] cfg80211: World regulatory domain updated:
[   10.870000] cfg80211:  DFS Master region: unset
[   10.870000] cfg80211:   (start_freq - end_freq @ bandwidth), (max_antenna_gain, max_eirp), (dfs_cac_time)
[   10.880000] cfg80211:   (2402000 KHz - 2472000 KHz @ 40000 KHz), (N/A, 2000 mBm), (N/A)
[   10.890000] cfg80211:   (2457000 KHz - 2482000 KHz @ 40000 KHz), (N/A, 2000 mBm), (N/A)
[   10.900000] cfg80211:   (2474000 KHz - 2494000 KHz @ 20000 KHz), (N/A, 2000 mBm), (N/A)
[   10.910000] cfg80211:   (5170000 KHz - 5250000 KHz @ 160000 KHz), (N/A, 2000 mBm), (N/A)
[   10.910000] cfg80211:   (5250000 KHz - 5330000 KHz @ 160000 KHz), (N/A, 2000 mBm), (0 s)
[   10.920000] cfg80211:   (5490000 KHz - 5730000 KHz @ 160000 KHz), (N/A, 2000 mBm), (0 s)
[   10.930000] cfg80211:   (5735000 KHz - 5835000 KHz @ 80000 KHz), (N/A, 2000 mBm), (N/A)
[   10.940000] cfg80211:   (57240000 KHz - 63720000 KHz @ 2160000 KHz), (N/A, 0 mBm), (N/A)
[   11.210000] PCI: Enabling device 0000:00:00.0 (0000 -> 0002)
[   11.220000] ath10k_pci 0000:00:00.0: pci irq legacy interrupts 0 irq_mode 0 reset_mode 0
[   11.900000] ath10k_pci 0000:00:00.0: Direct firmware load for ath10k/QCA988X/hw2.0/board-2.bin failed with error -2
[   11.910000] ath10k_pci 0000:00:00.0: Falling back to user helper
[   11.970000] firmware ath10k!QCA988X!hw2.0!board-2.bin: firmware_loading_store: map pages failed
[   13.010000] ath10k_pci 0000:00:00.0: firmware crashed! (uuid 24f954ee-d4ca-4130-89e6-f0388cb7b39e)
[   13.010000] ath10k_pci 0000:00:00.0: qca988x hw2.0 (0x4100016c, 0x043222ff sub 0000:0000) fw 10.2.4.70.12-2 fwapi 5 bdapi 1 htt-ver 0.0 wmi-op 5 htt-op 2 cal file max-sta 128 raw 0 hwcrypto 1 features no-p2p,raw-mode
[   13.030000] ath10k_pci 0000:00:00.0: debug 1 debugfs 1 tracing 0 dfs 1 testmode 1
[   13.040000] ath10k_pci 0000:00:00.0: firmware register dump:
[   13.050000] ath10k_pci 0000:00:00.0: [00]: 0x4100016C 0x000015B3 0x009B8D2D 0x00955B31
[   13.060000] ath10k_pci 0000:00:00.0: [04]: 0x009B8D2D 0x00060330 0x0000001A 0x0040FF98
[   13.070000] ath10k_pci 0000:00:00.0: [08]: 0x00401CC0 0x0040AD74 0x0040AD7C 0x0040FD40
[   13.070000] ath10k_pci 0000:00:00.0: [12]: 0x00000009 0x00000000 0x00958360 0x0095836B
[   13.080000] ath10k_pci 0000:00:00.0: [16]: 0x00958080 0x0094085D 0x00000000 0x00000000
[   13.090000] ath10k_pci 0000:00:00.0: [20]: 0x409B8D2D 0x0040ACE4 0xFFFF00FF 0x00000000
[   13.100000] ath10k_pci 0000:00:00.0: [24]: 0x80951DD3 0x0040AD44 0x00027E00 0xC09B8D2D
[   13.110000] ath10k_pci 0000:00:00.0: [28]: 0x80951E22 0x0040AD74 0x00401CC0 0x0040AE28
[   13.110000] ath10k_pci 0000:00:00.0: [32]: 0x8098FABD 0x0040ADB4 0x00401CC0 0x0040AE28
[   13.120000] ath10k_pci 0000:00:00.0: [36]: 0x8098A250 0x0040ADD4 0x0040AE24 0x00000001
[   13.130000] ath10k_pci 0000:00:00.0: [40]: 0x809885E7 0x0040AE14 0x0040F388 0x00400000
[   13.140000] ath10k_pci 0000:00:00.0: [44]: 0x80988866 0x0040AE84 0x00400600 0x00400000
[   13.150000] ath10k_pci 0000:00:00.0: [48]: 0x80983C65 0x0040AEA4 0x0040C8D4 0x009BD034
[   13.150000] ath10k_pci 0000:00:00.0: [52]: 0x80940875 0x0040AEF4 0x00400000 0x00400600
[   13.160000] ath10k_pci 0000:00:00.0: [56]: 0x80940945 0x0040AF24 0x00000000 0x00000008
[   14.000000] ath10k_pci 0000:00:00.0: failed to receive control response completion, polling..
[   15.000000] ath10k_pci 0000:00:00.0: ctl_resp never came in (-145)
[   15.000000] ath10k_pci 0000:00:00.0: failed to connect to HTC: -145
[   15.110000] ath10k_pci 0000:00:00.0: could not init core (-145)
[   15.110000] ath10k_pci 0000:00:00.0: could not probe fw (-145)
[   15.120000] ath10k_pci 0000:00:00.0: cannot restart a device that hasn't been started
[   15.150000] batman_adv: B.A.T.M.A.N. advanced 2014.1.0 (compatibility version 15) loaded
[   15.180000] u32 classifier
[   15.180000]     input device check on
[   15.180000]     Actions configured
[   15.190000] Mirror/redirect action on
[   15.200000] netem: version 1.3
[   15.340000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   15.350000] ip_tables: (C) 2000-2006 Netfilter Core Team
[   15.450000] xt_time: kernel timezone is -0000
[   15.460000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   15.500000] ath: phy1: timeout (1000 us) on reg 0x30018: 0xbadc0ffe & 0x00000007 != 0x00000004
[   15.510000] ath: phy1: timeout (1000 us) on reg 0x30018: 0xbadc0ffe & 0x00000007 != 0x00000004
[   15.510000] ath: phy1: Unable to initialize hardware; initialization status: -5
[   15.510000] ath9k qca955x_wmac: failed to initialize device
[   15.520000] ath9k: probe of qca955x_wmac failed with error -5
[   15.530000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   15.540000] Error: Driver 'gpio-keys-polled' is already registered, aborting...
[   16.750000] IPv6: ADDRCONF(NETDEV_UP): br-ssid1: link is not ready
[   16.960000] IPv6: ADDRCONF(NETDEV_UP): eth1: link is not ready
[   16.960000] device eth1 entered promiscuous mode
[   16.980000] br-lan2: port 1(eth1) entered forwarding state
[   16.980000] br-lan2: port 1(eth1) entered forwarding state
[   17.030000] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[   17.030000] device eth0 entered promiscuous mode
[   17.060000] IPv6: ADDRCONF(NETDEV_UP): br-lan1: link is not ready
[   17.750000] br-lan2: port 1(eth1) entered disabled state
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
    1 root      1332 S    /sbin/procd
    2 root         0 SW   [kthreadd]
    3 root         0 SW   [ksoftirqd/0]
    5 root         0 SW<  [kworker/0:0H]
    7 root         0 SW<  [khelper]
   31 root         0 SW<  [writeback]
   62 root         0 SW<  [bioset]
   66 root         0 SW<  [kblockd]
   68 root         0 SW   [kswapd0]
   70 root         0 SW   [fsnotify_mark]
  158 root         0 SW   [spi0]
  175 root         0 SW<  [deferwq]
  254 root         0 SW   [kworker/0:2]
  265 root         0 SW   [kworker/u2:2]
  305 root         0 SWN  [jffs2_gcd_mtd6]
  382 root       884 S    /sbin/ubusd
  606 root         0 SW<  [ipv6_addrconf]
  659 root         0 SW<  [cfg80211]
  665 root         0 SW<  [ath10k_wq]
  667 root         0 SW<  [ath10k_aux_wq]
  679 root         0 SW<  [bat_events]
  889 root      2088 S    /sbin/lonely start
  895 root      1384 S    {om-watchdog} /bin/sh /sbin/om-watchdog 12
  912 root      1044 S    /sbin/logd -S 16
  920 root      2168 S    /sbin/netconfigd start
 1080 root      1388 S    /usr/sbin/crond -f -c /etc/crontabs -l 10
 1183 root      1552 S    /usr/sbin/uhttpd -f -h /www -r 5_102_88_32 -x /cgi-bin -l / -L /usr/share/udsplash/udsplash.lua -t 60 -T
 1191 root      2044 S    /sbin/orphand start
 1214 root      1388 S    /usr/sbin/ntpd -n -S /usr/sbin/ntpd-hotplug -p 0.openwrt.pool.ntp.org -p 1.openwrt.pool.ntp.org -p 2.open
 1429 root       772 S    /sbin/askfirst /bin/keycheck_ashlogin
 7455 root      1152 S    /usr/sbin/dropbear -F -P /var/run/dropbear.1.pid -p 22 -K 300
10247 root      2092 S    /sbin/health_care start
10268 root         0 SW   [kworker/0:0]
11681 root         0 SW   [kworker/u2:0]
11930 root       880 S    ifplugd -b -q -d 0 -i eth0 -r /lib/netconfigd/ifplugd.script
11939 root       880 S    ifplugd -b -q -d 0 -i eth1 -r /lib/netconfigd/ifplugd.script
12127 root      1384 S    udhcpc -p /var/run/udhcpc.br-lan2.pid -i br-lan2 -s /lib/netconfigd/dhcp.script -b -t 0
12321 nobody     960 S    /usr/sbin/dnsmasq -C /var/etc/dnsmasq.conf -k
12332 root      2420 S    /usr/sbin/udshape -s --lock /tmp/.switch2jffs
12334 root      2320 S    /usr/sbin/udsplash -s --lock /tmp/.switch2jffs
13446 root      2044 S    /sbin/dashboard_controller start
13460 root      2088 S    /sbin/connkeeper start
13461 root      1380 S    /bin/sh -c curl -qs --connect-timeout 2169 http://connkeeper.cloudtrax.com:80/router/listen/AC:86:74:66:5
13462 root      1576 S    curl -qs --connect-timeout 2169 http://connkeeper.cloudtrax.com:80/router/listen/AC:86:74:66:58:20
16882 root      1376 S    sleep 180
17023 root      1220 S    /usr/sbin/dropbear -F -P /var/run/dropbear.1.pid -p 22 -K 300
17028 root      1384 S    ash -c ps w
17029 root      1384 R    ps w
```

### Loaded kernel modules

```
UDSMARK                 1088 12 
act_ipt                 2432  0 
act_mirred              2336  1 
act_police              3168  0 
act_skbedit             1728  0 
ag71xx                 22029  0 
arc4                    1312  0 
ath                    21732  4 ath9k
ath10k_core           249465  1 ath10k_pci
ath10k_pci             26588  0 
ath9k                 102057  0 
ath9k_common           21710  1 ath9k
ath9k_hw              410839  2 ath9k
batman_adv            122470  0 
button_hotplug          2816  0 
cfg80211              213939  5 ath9k
classifier_bittorrent   10575  0 
classifier_content    201910  0 
classifier_dns         11664  0 
classifier_netblock     3280  0 
classifier_rtmp        13544  0 
classifier_skype        3968  0 
classifier_ssl          2080  0 
cls_basic               3008  0 
cls_flow                5040  0 
cls_fw                  3456  0 
cls_route               4560  0 
cls_tcindex             4256  0 
cls_u32                 6176  1 
compat                 10890  6 ath9k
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
ipv6                  255816 26 nf_conntrack_ipv6
kernel_classifier      13689498 classifier_dns
libcrc32c                583  1 batman_adv
mac80211              399528  4 ath9k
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
sch_htb                12560  2 
sch_ingress              944  0 
sch_netem               6864  0 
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
xt_physdev              1344 54 
xt_pkttype               624  6 
xt_quota                 736  0 
xt_recent               6336  0 
xt_set                  4240  8 
xt_state                 688  0 
xt_statistic             784  0 
xt_string                736  0 
xt_tcpmss                992  0 
xt_tcpudp               1696109 
xt_time                 1632  0 
```
