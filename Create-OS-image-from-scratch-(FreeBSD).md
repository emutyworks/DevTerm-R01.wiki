[[Build kernel and boot with QEMU]]

##
*This is a memorandum of trial and error.  

I'm trying to boot with DevTerm R-01.  
First, goal is to boot.  
Next, we plan to port device drivers and so on.  

It was a little more successful!. :D   
[[Connect with USB UART]]  
[![DevTerm R-01: Create OS image from scratch (FreeBSD)](https://img.youtube.com/vi/aqiG22UF5c0/0.jpg)](https://www.youtube.com/watch?v=aqiG22UF5c0)  
[How to write with USB-UART of DevTerm R-01](https://github.com/emutyworks/DevTerm-R01/wiki/Connect-with-USB-UART)  
<a target="_blank" href="https://pbs.twimg.com/media/FZQl8waUEAA7SPS?format=png&name=large
"><img src="https://pbs.twimg.com/media/FZQl8waUEAA7SPS?format=png&name=large" width="600"></a>  

## Build kernel and boot with DevTerm R-01
* https://wiki.freebsd.org/riscv
* [FreeBSD on RISC-Vのビルド試行 1(FreeBSD on RISC-V build attempt 1)](https://msyksphinz.hatenablog.com/entry/2016/10/03/020000)
* https://wiki.freebsd.org/riscv/QEMU
* https://wiki.freebsd.org/FlattenedDeviceTree

<img src="https://fedoraproject.org/w/uploads/thumb/1/18/SD_Allwinner_nezha.png/1024px-SD_Allwinner_nezha.png">  

(Image source) https://fedoraproject.org/wiki/Architectures/RISC-V/Allwinner

```
*This procedure was done with FreeBSD 13.1(Windows 10 Pro/Hyper-V).

- Prepare
$ sudo pkg install -y swig python3 git gmake subversion gcc wget\
    bison gmp mpfr mpc gawk gsed pkgconf texinfo \
    opensbi u-boot-qemu-riscv64 qemu riscv64-gcc9 riscv64-binutils \
    devel/riscv64-none-elf-gcc riscv64-none-elf-gcc

  [Change shell to bash] *"/bin/sh" gives an error in gmake of "riscv-gnu-toolchain".
  $ echo $SHELL
  ----------
  /bin/sh
  ----------
  $ sudo pkg install bash
  $ chsh -s /usr/local/bin/bash <user name>
  $ echo $SHELL
  ----------
  /usr/local/bin/bash
  ----------

- SPL(Boot0)
*https://lists.freebsd.org/archives/freebsd-riscv/2022-February/000154.html

$ git clone https://github.com/smaeul/sun20i_d1_spl
$ cd sun20i_d1_spl
$ git checkout origin/mainline
$ vi arch/riscv/cpu/riscv64/mmu.c b/arch/riscv/cpu/riscv64/mmu.c
----------
#ifdef CFG_USE_MAEE
<        csr_set(CSR_MXSTATUS, 0x638000);
---
>        csr_set(CSR_MXSTATUS, 0x438000);
#else
        csr_set(CSR_MXSTATUS, 0x438000);
#endif
----------
$ gmake CROSS_COMPILE=riscv64-none-elf- p=sun20iw1p1 mmc
$ cd ..

- OpenSBI
$ git clone https://github.com/tekkamanninja/opensbi -b allwinner_d1
$ cd opensbi
$ gmake CROSS_COMPILE=riscv64-none-elf- PLATFORM=generic FW_PIC=y BUILD_INFO=y
$ cd ..

- U-boot
$ git clone https://github.com/tekkamanninja/u-boot -b allwinner_d1
$ cd u-boot
$ gmake CROSS_COMPILE=riscv64-none-elf- ARCH=riscv nezha_defconfig
$ gmake CROSS_COMPILE=riscv64-none-elf- ARCH=riscv menuconfig
----------
Deveice Drivers --->
  MMC Host controller Support --->
    [*] Poll for broken card detection case
----------
$ gmake CROSS_COMPILE=riscv64-none-elf- ARCH=riscv u-boot.bin u-boot.dtb

- Build u-boot.toc1
$ vi toc1.cfg
----------
[opensbi]
file = fw_dynamic.bin
addr = 0x40000000
[dtb]
file = u-boot.dtb
addr = 0x44000000
[u-boot]
file = u-boot.bin
addr = 0x4a000000
----------
$ cp ../opensbi/build/platform/generic/firmware/fw_dynamic.bin .
$ tools/mkimage -T sunxi_toc1 -d toc1.cfg u-boot.toc1
$ cd ..

- Install External GCC Toolchain
$ export PREFIX=$HOME/riscv
$ git clone https://github.com/freebsd-riscv/riscv-gnu-toolchain
$ cd riscv-gnu-toolchain
$ git submodule update --init --recursive

  [How to deal with this error]
  ----------
  fatal: unable to connect to github.com:
  github.com[0: 13.114.40.48]: errno=Operation timed out
  fatal: clone of 'git://github.com/rth7680/qemu-palcode.git' into submodule
   path 'riscv-gnu-toolchain/riscv-qemu/roms/qemu-palcode' failed
  Failed to clone 'roms/qemu-palcode' a second time, aborting
  fatal: Failed to recurse into submodule path 'riscv-qemu'
  ----------

  $ cd riscv-qemu/roms/
  $ git clone https://github.com/rth7680/qemu-palcode.git
  $ cd ~/riscv-gnu-toolchain/
  $ git submodule update --init --recursive

$ ./configure --prefix=$PREFIX
$ gmake -j10 freebsd
$ cd ..

- Get source
$ svn co http://svn.freebsd.org/base/head freebsd-riscv
$ cd freebsd-riscv

- Build world
$ export CROSS_BINUTILS_PREFIX=$PREFIX/riscv64-unknown-freebsd13.1/bin/; \
export CROSS_COMPILER_PREFIX=$PREFIX/bin/riscv64-unknown-freebsd13.1-; \
export XCC=${CROSS_COMPILER_PREFIX}gcc; \
export XCXX=${CROSS_COMPILER_PREFIX}c++; \
export XCPP=${CROSS_COMPILER_PREFIX}cpp; \
export STRIPBIN=${CROSS_COMPILER_PREFIX}strip; \
export X_COMPILER_TYPE=gcc;
$ sudo make -j10 TARGET_ARCH=riscv64 buildworld -DWITH_FDT

- Build FreeBSD kernel
$ vi sys/gnu/dts/include/dt-bindings/leds/common.h
----------
< #define LED_COLOR_ID_MAX        8
---
> #define LED_COLOR_ID_MULTI    8
> #define LED_COLOR_ID_RGB      9
> #define LED_COLOR_ID_MAX      10
----------

$ vi sys/riscv/conf/GENERIC
----------
# Flattened Device Tree
options         FDT
< makeoptions     MODULES_EXTRA+="dtb/sifive"

# SiFive device drivers
< device          fu540spi
< include         "../sifive/std.sifive"
---
> #makeoptions     MODULES_EXTRA+="dtb/sifive"
> makeoptions    FDT_DTS_FILE=sun20i-d1-nezha.dts
> options        FDT_DTB_STATIC

# SiFive device drivers
> #device          fu540spi
> #include         "../sifive/std.sifive"
----------

$ mkdir -p sys/gnu/dts/riscv/allwinner
$ cp ../u-boot/arch/riscv/dts/sun20i-d1-nezha.dts sys/gnu/dts/riscv/allwinner/
$ cp ../u-boot/arch/riscv/dts/sun20i-d1.dtsi sys/gnu/dts/riscv/allwinner/
$ cp ../u-boot/include/dt-bindings/clock/sun20i-d1-*.h sys/gnu/dts/include/dt-bindings/clock/
$ cp ../u-boot/include/dt-bindings/reset/sun20i-d1-*.h sys/gnu/dts/include/dt-bindings/reset/
$ cp ../u-boot/include/dt-bindings/mailbox/sun20i-d1-*.h sys/gnu/dts/include/dt-bindings/mailbox/
$ cp ../u-boot/include/dt-bindings/clock/sun50i-rtc.h sys/gnu/dts/include/dt-bindings/clock/
$ sudo make TARGET_ARCH=riscv64 buildkernel

- Create root partition
$ export DESTDIR=$HOME/riscv-world
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installworld
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR distribution
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installkernel

$ cd $DESTDIR
$ vi boot/defaults/loader.conf
----------
#vfs.root.mountfrom="ufs:/dev/da0p3"
----------
$ echo "/dev/gpt/rootfs         /               ufs     rw,noatime      1       1" >> etc/fstab
$ echo "/dev/gpt/swapfs         none            swap    sw              0       0" >> etc/fstab
$ echo "hostname=devtermR01" > etc/rc.conf
$ echo "./etc/fstab type=file uname=root gname=wheel mode=0644" >> METALOG
$ echo "./etc/rc.conf type=file uname=root gname=wheel mode=0644" >> METALOG
$ makefs -B little \
    -o label=rootfs -o version=2 -o softupdates=1 \
    -D -s 3g \
    rootfs.ufs METALOG

- Create EFI partition
$ export EFIDIR=$HOME/efistage
$ mkdir -p $EFIDIR/EFI/BOOT/
$ cp $DESTDIR/boot/loader.efi $EFIDIR/EFI/BOOT/BOOTRISCV64.EFI
$ mkdir -p $EFIDIR/EFI/FreeBSD/
$ vi $EFIDIR/EFI/FreeBSD/loader.env
----------
rootdev=disk0p3
----------
$ makefs -t msdos \
    -o fat_type=32 -o sectors_per_cluster=1 -o volume_label=EFISYS \
    -s 50m \
    efi.part $EFIDIR

- Create Image File
$ mkdir tmp_raw
$ makefs -t msdos \
    -o fat_type=32 -o sectors_per_cluster=1 -o volume_label=RAW \
    -s 32m \
    raw.part tmp_raw
$ mkimg -s gpt -f raw \
    -p mbr:=raw.part \
    -p efi:=efi.part \
    -p freebsd-ufs/rootfs:=rootfs.ufs \
    -o riscv.img

- Add SPL(Boot0)/U-boot to Image File
$ sudo mdconfig -a -t vnode -f riscv.img -u 0
$ ls -la /dev/md*
----------
crw-r-----  1 root  operator  0x6e Aug 13 09:51 /dev/md0
crw-r-----  1 root  operator  0x6f Aug 13 09:51 /dev/md0p1
crw-r-----  1 root  operator  0x70 Aug 13 09:51 /dev/md0p2
crw-r-----  1 root  operator  0x71 Aug 13 09:51 /dev/md0p3
crw-------  1 root  wheel      0xc Aug 13 01:05 /dev/mdctl
----------
$ sudo dd if=../sun20i_d1_spl/nboot/boot0_sdcard_sun20iw1p1.bin of=/dev/md0 bs=512 seek=16
$ sudo dd if=../u-boot/u-boot.toc1 of=/dev/md0 bs=512 seek=32800
$ sudo mdconfig -d -u 0

*Please flash "riscv.img" to Micro SD Card with balenaEtcher.
```
## Memo
* [FreeBSD/RISC-V and Device Drivers](https://people.freebsd.org/~br/freebsd_riscv.pdf)
### loader.env
* [How to boot a FreeBSD system in any partitions with loader.efi](https://nofu.jp/wiki/en/blog/2021/2021-01-09)
* https://github.com/freebsd/freebsd-src/blob/master/stand/efi/loader/main.c  
```
read_loader_env("LoaderEnv", "/efi/freebsd/loader.env", false);
```
### loader.conf
* https://www.freebsd.org/cgi/man.cgi?loader.conf(5)
```
freebsd-riscv/stand/defaults/loader.conf
riscv-world/boot/defaults/loader.conf
```