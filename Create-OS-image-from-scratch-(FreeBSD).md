*This is a memorandum of trial and error. 

* https://wiki.freebsd.org/riscv
* https://github.com/freebsd-riscv/freebsd

## Build kernel and boot with QEMU
```
*This procedure was done with FreeBSD 13.1(Windows 10 Pro/Hyper-V).

- Prepare
$ sudo pkg install git gawk gsed gmake texinfo

- Install External GCC Toolchain
$ export PREFIX=$HOME/riscv
$ sudo pkg install -y riscv64-gcc9 riscv64-binutils
$ git clone https://github.com/freebsd-riscv/riscv-gnu-toolchain
$ cd riscv-gnu-toolchain
$ git submodule update --init --recursive
$ ./configure --prefix=$PREFIX
$ gmake -j16 freebsd
```