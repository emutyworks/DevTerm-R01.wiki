*This is a memorandum of trial and error. Still on the way. This procedure does not boot.

* https://fedoraproject.org/wiki/Architectures/RISC-V/Allwinner
* https://fedoraproject.org/wiki/Architectures/RISC-V/GRUB2
* [Create DevTerm R01 OS image from scratch](https://github.com/clockworkpi/DevTerm/wiki/Create-DevTerm-R01-OS-image-from-scratch)
```
*This procedure was done with Fedora 34(Windows 10 Pro/Hyper-V).

- Prepare
$ sudo dnf makecache
$ sudo dnf install -y git make gcc-riscv64-linux-gnu gcc bison flex \
ncurses ncurses-devel swig python3 python3-devel openssl-devel autoconf \
automake patch gettext-devel zstd

- Build Linux Kernel for D1
$ mkdir -p build/efi build/grub build/rootfs build/modules
$ export EFI_DIR=$HOME/build/efi; \
export GRUB_INFO_DIR=$HOME/build/grub; \
export RISCV_ROOTFS=$HOME/build/rootfs; \
export MODULES_DIR=$HOME/build/modules; \

$ git clone https://github.com/tekkamanninja/linux.git
$ pushd linux
$ git checkout origin/allwinner_nezha_d1_devel
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv nezha_fedora_defconfig
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv menuconfig
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv

- Install
$ sudo make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv INSTALL_PATH=${GRUB_INFO_DIR} zinstall
$ sudo make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv INSTALL_MOD_PATH=${MODULES_DIR} modules_install
$ popd

$ pushd /lib/modules/
$ ls -la ${MODULES_DIR}/lib/modules/
----------
drwxr-xr-x. 3 root root 4096 Aug 27 09:13 5.16.0-806546-gaf3f4a1caec1
----------
$ sudo ln -s ${MODULES_DIR}/lib/modules/5.16.0-806546-gaf3f4a1caec1 5.16.0-806546-gaf3f4a1caec1
$ sudo mkinitrd --force ${GRUB_INFO_DIR}/initramfs-5.16.0.img 5.16.0-806546-gaf3f4a1caec1
$ popd

$ pushd ${GRUB_INFO_DIR}
$ ls -la vmlinuz*
----------
-rw-r--r--. 1 root root 9090473 Aug 27 08:42 vmlinuz-5.16.0-806546-gaf3f4a1caec1
----------
$ sudo ln -s vmlinuz-5.16.0-806546-gaf3f4a1caec1 vmlinuz-5.16.0

- Build grubriscv64.efi
$ sudo vi grub.cfg
----------
set default=0
set timeout_style=menu
set timeout=3

set debug="linux,loader,mm"
set term="vt100"

menuentry 'Fedora vmlinux-5.16.0' {
    linux /vmlinuz-5.16.0 earlyprintk=sunxi-uart,0x02500000 clk_ignore_unused initcall_debug=0 console=ttyS0,115200 console=tty0 root=/dev/mmcblk0p4 cma=8M mac_addr=84:10:12:12:01:04 LANG=en_US.UTF-8
    devicetree /board.dtb
    initrd /initramfs-5.16.0.img
}
----------

$ sudo mkdir -p boot
$ sudo vi boot/uEnv.txt
----------
bootcmd=load mmc 0:2 0x43000000 /EFI/fedora/grubriscv64.efi; bootefi 0x43000000
bootcmd_mmc0=devnum=0; run mmc_boot
----------
$ sudo ln -s boot/uEnv.txt uEnv.txt
$ mkdir extlinux
$ sudo vi extlinux/extlinux.conf
----------
menu title Fedora-riscv64-Allwinner-D1 Boot Options.
prompt 0
timeout 1

label Fedora-riscv64-Allwinner-D1 (5.16.0)
	kernel /vmlinuz-5.16.0
	append earlyprintk=sunxi-uart,0x02500000 clk_ignore_unused initcall_debug=0 console=ttyS0,115200 console=tty0 root=/dev/mmcblk0p4 cma=8M mac_addr=84:10:12:12:01:04 LANG=en_US.UTF-8 fbcon=rotate:1
	fdt /board.dtb
  initrd /initramfs-5.16.0.img
----------
$ popd

$ git clone git://git.savannah.gnu.org/grub.git
$ pushd grub
$ git remote add github.com_tekkamanninja https://github.com/tekkamanninja/grub.git
$ git fetch github.com_tekkamanninja
$ git checkout github.com_tekkamanninja/riscv_devel_Nikita_V3

$ mkdir build
$ export GRUB_INSTALL_DIR=$HOME/grub/build; \
export GRUB_BUILD_CONFIG="--target=riscv64-linux-gnu --with-platform=efi --prefix=${GRUB_INSTALL_DIR}"; \
export GRUB_DEFAULT_CFG_RISCV=${GRUB_INFO_DIR}/grub.cfg; \
export GRUB_BINARY_NAME_RISCV=grubriscv64.efi; \
export GRUB_BINARY_FORMAT_RISCV=riscv64-efi; \
export GRUB_PREFIX_DIR_RISCV=efi; \
export GRUB_UEFI_IMAGE_MODULES_RISCV="acpi adler32 affs afs afsplitter all_video archelp bfs bitmap bitmap_scale blocklist boot bswap_test btrfs bufio cat cbfs chain cmdline_cat_test cmp cmp_test configfile cpio_be cpio crc64 cryptodisk crypto ctz_test datehook date datetime diskfilter disk div div_test dm_nv echo efifwsetup efi_gop efinet elf eval exfat exfctest ext2 extcmd f2fs fat fdt file font fshelp functional_test gcry_arcfour gcry_blowfish gcry_camellia gcry_cast5 gcry_crc gcry_des gcry_dsa gcry_idea gcry_md4 gcry_md5 gcry_rfc2268 gcry_rijndael gcry_rmd160 gcry_rsa gcry_seed gcry_serpent gcry_sha1 gcry_sha256 gcry_sha512 gcry_tiger gcry_twofish gcry_whirlpool geli gettext gfxmenu gfxterm_background gfxterm_menu gfxterm gptsync gzio halt hashsum hello help hexdump hfs hfspluscomp hfsplus http iso9660 jfs jpeg json keystatus ldm linux loadenv loopback lsacpi lsefimmap lsefi lsefisystab lsmmap ls lssal luks2 luks lvm lzopio macbless macho mdraid09_be mdraid09 mdraid1x memdisk memrw minicmd minix2_be minix2 minix3_be minix3 minix_be minix mmap mpi msdospart mul_test net newc nilfs2 normal ntfscomp ntfs odc offsetio part_acorn part_amiga part_apple part_bsd part_dfly part_dvh part_gpt part_msdos part_plan part_sun part_sunpc parttool password password_pbkdf2 pbkdf2 pbkdf2_test pgp png priority_queue probe procfs progress raid5rec raid6rec read reboot regexp reiserfs romfs scsi search_fs_file search_fs_uuid search_label search serial setjmp setjmp_test sfs shift_test signature_test sleep sleep_test smbios squash4 strtoull_test syslinuxcfg tar terminal terminfo test_blockarg testload test testspeed tftp tga time tpm trig tr true udf ufs1_be ufs1 ufs2 video_colors video_fb videoinfo video videotest_checksum videotest xfs xnu_uuid xnu_uuid_test xzio zfscrypt zfsinfo zfs zstd"; \
export GRUB_MKIMAGE_ARG_RISCV="-c ${GRUB_DEFAULT_CFG_RISCV} ${GRUB_UEFI_IMAGE_MODULES_RISCV}";

$ git config --global http.postBuffer 524288000
$ git config --global core.compression 0
$ ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- ./bootstrap
$ ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- ./autogen.sh
$ ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- ./configure ${GRUB_BUILD_CONFIG}
$ ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- make install
$ pushd ${GRUB_INSTALL_DIR}
$ ./bin/grub-mkimage -v \
                   -o ${GRUB_BINARY_NAME_RISCV} \
                   -O  ${GRUB_BINARY_FORMAT_RISCV} \
                   -p ${GRUB_PREFIX_DIR_RISCV} \
                   ${GRUB_MKIMAGE_ARG_RISCV}

$ mkdir -p ${EFI_DIR}/EFI/fedora/
$ cp grubriscv64.efi ${EFI_DIR}/EFI/fedora/
$ popd
$ popd

- Download this file (This file contains "board.dtb".)
ubuntu_2104_devterm_d1_boot.tar.bz2
https://mega.nz/file/NEsV1SRQ#FexV7wJhiUQKLcfBol4bB5m8UsX1O5qWet8geONclY4

$ mkdir d1_boot
$ sudo tar xpjfv ubuntu_2104_devterm_d1_boot.tar.bz2 -C d1_boot
$ sudo cp d1_boot/board.dtb ${GRUB_INFO_DIR}/

- SPL(Boot0)
$ git clone https://github.com/smaeul/sun20i_d1_spl
$ pushd sun20i_d1_spl
$ git checkout origin/mainline
$ make CROSS_COMPILE=riscv64-linux-gnu- p=sun20iw1p1 mmc
$ popd

- OpenSBI
$ git clone https://github.com/tekkamanninja/opensbi -b allwinner_d1
$ pushd opensbi
$ CROSS_COMPILE=riscv64-linux-gnu- PLATFORM=generic FW_PIC=y BUILD_INFO=y make
$ popd

- U-boot
$ git clone https://github.com/tekkamanninja/u-boot -b allwinner_d1
$ pushd u-boot
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv nezha_defconfig
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv menuconfig
----------
Deveice Drivers --->
  MMC Host controller Support --->
    [*] Poll for broken card detection case
----------
$ make CROSS_COMPILE=riscv64-linux-gnu- ARCH=riscv u-boot.bin u-boot.dtb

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
$ popd

- Create disk image file
$ sudo dd if=/dev/zero bs=1048576 count=1024 of=disk.img
$ sudo echo -e "o\nn\np\n2\n69632\n319487\nn\np\n3\n319488\n1320959\nn\np\n4\n1320960\n\n\nt\n2\nc\na\n3\n\nw" | sudo fdisk disk.img
$ sudo fdisk -l disk.img
----------
Device     Boot   Start     End Sectors  Size Id Type
disk.img2         69632  319487  249856  122M  c W95 FAT32 (LBA)
disk.img3  *     319488 1320959 1001472  489M 83 Linux
disk.img4       1320960 2097151  776192  379M 83 Linux
----------

$ d=$(sudo losetup --show -f -P disk.img)
$ sudo mkfs.vfat ${d}p2
$ sudo mkfs.ext4 ${d}p3
$ sudo mkfs.ext4 ${d}p4

$ sudo mkdir -p /mnt/p2 /mnt/p3 /mnt/p4
$ sudo mount ${d}p2 /mnt/p2; \
sudo mount ${d}p3 /mnt/p3; \
sudo mount ${d}p4 /mnt/p4;

$ sudo cp -R ${EFI_DIR}/* /mnt/p2
$ sudo cp -R ${GRUB_INFO_DIR}/* /mnt/p3
$ sudo dd if=sun20i_d1_spl/nboot/boot0_sdcard_sun20iw1p1.bin of=${d} bs=512 seek=16
$ sudo dd if=u-boot/u-boot.toc1 of=${d} bs=512 seek=32800

$ sudo umount /mnt/p2 /mnt/p3 /mnt/p4
$ sudo losetup -d $d

*Please flash "disk.img" to Micro SD Card with balenaEtcher.
```