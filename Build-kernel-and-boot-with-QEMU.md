[Build kernel and boot with DevTerm R-01](https://github.com/emutyworks/DevTerm-R01/wiki/Create-OS-image-from-scratch-(FreeBSD))

## Build kernel and boot with QEMU
Succeeded in building kernel and booting with QEMU. :D  
<a target="_blank" href="https://twitter.com/emutyworks/status/1549685711699210240"><img src="https://pbs.twimg.com/media/FYGWy_EUUAAuC39?format=png&name=small" width="400"></a> 

* https://wiki.freebsd.org/riscv
* [FreeBSD on RISC-Vのビルド試行 1(FreeBSD on RISC-V build attempt 1)](https://msyksphinz.hatenablog.com/entry/2016/10/03/020000)
* https://github.com/tekkamanninja/opensbi
```
*This procedure was done with FreeBSD 13.1(Windows 10 Pro/Hyper-V).

- Prepare
$ sudo pkg install -y git gmake subversion gcc wget\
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

- Install External GCC Toolchain
$ export PREFIX=$HOME/riscv
$ git clone https://github.com/freebsd-riscv/riscv-gnu-toolchain
$ cd riscv-gnu-toolchain
$ git submodule update --init --recursive

  [How to deal with this error]
  ----------
  fatal: unable to connect to github.com:
  github.com[0: 13.114.40.48]: errno=Operation timed out
  fatal: clone of 'git://github.com/rth7680/qemu-palcode.git' into submodule path 'riscv-gnu-toolchain/riscv-qemu/roms/qemu-palcode' failed
  Failed to clone 'roms/qemu-palcode' a second time, aborting
  fatal: Failed to recurse into submodule path 'riscv-qemu'
  ----------

  $ cd riscv-qemu/roms/
  $ git clone https://github.com/rth7680/qemu-palcode.git
  $ cd ~/riscv-gnu-toolchain/
  $ git submodule update --init --recursive

$ ./configure --prefix=$PREFIX
$ gmake -j16 freebsd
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
export X_COMPILER_TYPE gcc;
$ sudo make TARGET_ARCH=riscv64 buildworld

- Build FreeBSD kernel
$ sudo make TARGET_ARCH=riscv64 KERNCONF=QEMU buildkernel
$ cd ..

- Bootloader
$ git clone https://github.com/tekkamanninja/opensbi
$ cd opensbi
$ gmake CROSS_COMPILE=riscv64-none-elf- PLATFORM=generic
$ cd ..

- Install FreeBSD world and kernel
$ cd freebsd-riscv
$ export DESTDIR=$HOME/riscv-world
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installworld
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR distribution
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installkernel KERNCONF=QEMU 

- Build a complete rootfs image to run in QEMU
$ cd $DESTDIR
$ sed -E 's/time=[0-9\.]+$//' METALOG > METALOG.new
$ mv METALOG.new METALOG
$ echo 'hostname="qemu"' > etc/rc.conf
$ echo "/dev/vtbd0        /       ufs     rw      1       1" > etc/fstab
$ echo "./etc/fstab type=file uname=root gname=wheel mode=0644" >> METALOG
$ echo "./etc/rc.conf type=file uname=root gname=wheel mode=0644" >> METALOG
$ sudo makefs -D -f 1000000 -o version=2 -s 10g riscv.img METALOG

- Run QEMU
$ sudo qemu-system-riscv64 -nographic -machine virt -m 2048M -smp 2 \
    -kernel $DESTDIR/boot/kernel/kernel \
    -bios $HOME/opensbi/build/platform/generic/firmware/fw_dynamic.bin \
    -drive file=$DESTDIR/riscv.img,format=raw,id=hd0 \
    -device virtio-blk-device,drive=hd0 \
    -netdev tap,ifname=tap0,script=no,id=net0 \
    -device virtio-net-device,netdev=net0
```