*This is a memorandum of trial and error. 

## Build kernel and boot with QEMU
https://wiki.freebsd.org/riscv  
https://github.com/freebsd-riscv/freebsd  
[FreeBSD on RISC-Vのビルド試行 1(FreeBSD on RISC-V build attempt 1)](https://msyksphinz.hatenablog.com/entry/2016/10/03/020000)  
```
*This procedure was done with FreeBSD 13.1(Windows 10 Pro/Hyper-V).

- Prepare
$ sudo pkg install git gawk gsed gmake texinfo subversion

- Install External GCC Toolchain
$ export PREFIX=$HOME/riscv
$ sudo pkg install -y riscv64-gcc9 riscv64-binutils
$ git clone https://github.com/freebsd-riscv/riscv-gnu-toolchain
$ cd riscv-gnu-toolchain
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
```