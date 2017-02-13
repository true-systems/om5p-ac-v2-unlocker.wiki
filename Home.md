# OpenMesh OM5P-AC-v2 U-Boot unlocker
### **BIG FAT WARNING**

> Unlocking your router is a risky procedure, and if you make a mistake and brick your router, it might take some time and resources to recover it. It's doable, but some soldering might be needed. First of all you should always try to [backup](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Detailed-How-To-%5BWIP%5D#3-backup-router-flash-content) content of the flash and try to unlock your router afterwards. You're doing it at your own risk, you take the full responsibility for any action you choose to take to unlock your router. We cannot be held liable for any damage you do to your device, other devices or your person. You do this at your own risk!

This project would like to help you with unlocking of [[Open Mesh OM5P-AC-v2|Open-Mesh-OM5P‐AC-v2-details]] Dual Band 802.11ac access points. This access points are [[locked down|Lock-down-of-Open-Mesh-devices]] intentionally by Open Mesh to [[prevent loading of custom firmware versions|Lock-down-of-Open-Mesh-devices#background]].

You can read more about the background of this project on [our blog](http://blog.true.cz/2017/02/free-your-router-again/).

## Unlocking How-To

First of all, you should [backup](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Detailed-How-To-%5BWIP%5D#3-backup-router-flash-content) the content of the flash and then try the methods described bellow.

If something doesn't work as expected for any reasons, then it would be nice if you can share your findings with us and create [new issue](https://github.com/true-systems/om5p-ac-v2-unlocker/issues/new) so we can find out why it's not working in your case and try to fix it. It's very likely, that someone else is going to have the similar issue.

#### 1. Easy method using SSH for OM5P-AC and MR1750

This unlocking process has been tested on [Open Mesh OM5P-AC-v2](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Open-Mesh-OM5P%E2%80%90AC-v2-details) and [MR1750](https://github.com/true-systems/om5p-ac-v2-unlocker/wiki/Open-Mesh-MR1750-details) devices and might work till Open Mesh makes changes in their system to prevent this.

#### 2. Unlocking using U-Boot exploit for OM5P-AC only

If previous process didn't worked for you, then you should probably move on and read [[detailed description|Detailed-How-To-(Work-In-Progress)]] of complete unlocking process and try it.

Please note, that this process which is using the U-Boot exploit is prepared only for OM5P-AC-v2 device and doesn't work on any other Open Mesh devices, like for example MR1750.

## Exploit details

We've documented all the [[details|Open-Mesh-lock-down-exploit]] about the U-Boot exploit used for the actual unlocking of the OM5P-AC-v2 devices.

## Support

Althought we've tried to do everything possible to iron out all possible bugs, it's just a software and it still might contain some bugs and unhandled corner cases. Feel free to create [[new issue|https://github.com/true-systems/om5p-ac-v2-unlocker/issues/new]] with detailed description of your problem and we'll try to help. Please don't try to email us and ask for the support. We don't answer such emails.


