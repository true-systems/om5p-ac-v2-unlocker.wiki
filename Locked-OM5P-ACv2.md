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

                                                               <-- here I've sent something over serial console>

U-boot shell is disabled for this device

                                                               <-- device reboots here

U-Boot 1.1.4-gea06b91f-dirty (Oct 19 2015 - 17:01:33)
ELX version: 1.0.2
...
```