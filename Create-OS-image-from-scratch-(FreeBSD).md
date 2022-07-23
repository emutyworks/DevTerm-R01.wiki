* [[Build kernel and boot with QEMU]]  

*This is a memorandum of trial and error.  

I'm trying to boot with DevTerm R-01 :D  
First, goal is to boot.  
Next, we plan to port device drivers and so on.  

I did a boot test but it failed. :( I will continue to challenge.  
[[Connect with USB UART]]  
<a target="_blank" href="https://pbs.twimg.com/media/FYQmi7DUYAAg51w?format=png&name=large"><img src="https://pbs.twimg.com/media/FYQmi7DUYAAg51w?format=png&name=large" width="500"></a>  

## Build kernel and boot with DevTerm R-01
* https://wiki.freebsd.org/riscv
* [FreeBSD on RISC-Vのビルド試行 1(FreeBSD on RISC-V build attempt 1)](https://msyksphinz.hatenablog.com/entry/2016/10/03/020000)
* RISC-V Open Source Supervisor Binary Interface (OpenSBI)  
https://github.com/tekkamanninja/opensbi
* https://wiki.freebsd.org/riscv/QEMU  
Generate a root filesystem  
Create EFI partition  
Create Image File  
* https://fedoraproject.org/wiki/Architectures/RISC-V/Allwinner  
Firmware Build order
* https://wiki.freebsd.org/UEFI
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
$ sudo make TARGET_ARCH=riscv64 buildkernel
$ cd ..

- Bootloader
$ git clone https://github.com/tekkamanninja/opensbi -b allwinner_d1
$ cd opensbi
$ gmake CROSS_COMPILE=riscv64-none-elf- PLATFORM=generic FW_PIC=y BUILD_INFO=y
$ cd ..

$ cd freebsd-riscv
$ export DESTDIR=$HOME/riscv-world
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installworld
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR distribution
$ make TARGET_ARCH=riscv64 -DNO_ROOT DESTDIR=$DESTDIR installkernel

---
https://wiki.freebsd.org/riscv/QEMU  
Generate a root filesystem  
Create EFI partition  
Create Image File

```