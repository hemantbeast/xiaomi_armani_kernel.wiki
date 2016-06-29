### Phantom v7 [14/06/2016]:

* Compiled with Hyper Toolchain 4.9 (SMxU)
* Updated kernel source to LA.BF.1.1.3_rb1.13
* Updated prima wlan to LA.BF.1.1.3_rb1.13
* F2FS updates from Armani-dev
* Upstream to Linux 3.4.112
* Removed IntelliPlug and IntelliThermal v2
* Added smartmax_eps cpufreq governor
* Added AutoSMP Hotplug
* Added MSM Thermal from showp1984 git
* Update governors to be more battery friendly
* Removed Power-suspend and moved to LCD Notifier
* Cleanup sources
* exFAT and NTFS file system support
* Update zram and zsmalloc to latest revision
* Rest [here](https://github.com/hemantbeast/xiaomi_armani_kernel/commits/phantom-v7-cm)

### Phantom v6 [10/04/2016]:

* Compiled with UBER-TC 4.9.4
* Based on new LA.BF.1.1.3_rb1.11 kernel sources
* Added new Prima WLAN driver from LA.BF.1.1.3_rb1.11
* F2FS updates from Linux 4.4
* Intelliplug v4.0 and MSM Hotplug
* Update Faux Sound to 3.6 revision
* Updated Bluetooth Driver
* Added Simple GPU Algorithm
* Added yankdemand, intellidemand, intellimm, smartmax cpufreq governors
* Enable XZ compression for kernel
* Fix charging and vibrator issues
* Rest [here](https://github.com/hemantbeast/xiaomi_armani_kernel/commits/phantom-v6-cm)

### Phantom v5 [14/01/2016]:

* Compiled with SABERMOD 5.3 Toolchain
* Implemented [LoUIS cache](https://lwn.net/Articles/516901/)
* Added conservative gpu governor
* Fixed charging issue in MIUI
* Removed Multicore power savings
* Removed MSM Limiter
* Reclaimed more RAM
* Enable advanced unaligned_access
* ARM crypto sha256/sha512 implementation
* NVIDIA Power efficient patches
* Optimize square root algorithm
* Rest [here](https://github.com/hemantbeast/xiaomi_armani_kernel/commits/phantom-cm)

### Phantom v4 [09/01/2016]:

* Fix power off charging
* Ext4 file system update
* Sweep2wake added
* Misc Update [here](https://github.com/hemantbeast/xiaomi_armani_kernel/commits/ee03fa7bf062627b726079313a088d28b589d06c)

### Phantom v3 [06/01/2016]:

* Updates from Armani-dev CM-13.0 R10
* Auo Panel fixed
* Unbalanced IRQ on boot fixed
* Zram updates
* psx2usb
* Stereo call record support
* KSM Optimize
* Adaptive LMK
* Add some Xiaomi Changes

### Phantom v2 [01/01/2016]:

* Compiled with UBER TC 5.2
* Based on latest LA.BF.1.1.3_rb1.6 sources
* Added MIUI Support
* zzmoove, yankactive, intelliactive, slim, alucard, impulse cpufreq governors
* Intelliplug, Alucard & AutoSMP Hotplug drivers
* SIO,SIOPLUS,ZEN,VR I/O schedulers
* Switch to -O3 flag optimizations
* Adreno Idler
* IntelliThermal v2
* Native DT2W thanx to @Luffy.d
* Seccomp patches thanx to @Tarun93
* Powersuspend update
* Dynamic Fsync
* Implement high performance sound in headset mode
* Sound Control update
* Selinux set permissive on boot

### Phantom v1 [21/11/2015]:

* First Release
* Compiled with UBER TC 4.9.4 20151101
* Alucard & Bricked Hotplug
* Added alucard, abyssplugv2, yankactive & bioshock governor
* USB Fast Charging
* CPU OC to 1.7GHz
* GPU OC to 590MHz & UC 100MHz
* KCAL support
* Faux Sound 3.2
* Kexec [Multi Rom Support]
* Added more TCP Congestion