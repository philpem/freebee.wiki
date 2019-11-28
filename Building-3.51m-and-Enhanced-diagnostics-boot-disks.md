# Building 3.51m and Enhanced diagnostics boot disks

The standard Foundation Set install disks include Kernel 3.51 and the Standard diagnostics. These are limited to a hard disc geometry of 1024 cylinders and 8 heads.

Worse - the Standard Diagnostics will fail silently by pretending to correctly format the disk, while in fact it has not!


## Preparation

- Create a hard disk image with max. 1024 cylinders and 8 heads.
- Install UNIX 3.51 
- Install [FIXDISK 2.0](http://unixpc.taronga.com/kernel/FIXDISK2.0+IN.gz)
  * On the PC side:
    - `dd if=/dev/zero of=discim bs=512 count=800`
  * On the UNIX side:
    - F11 (load floppy disk)
    - `fdfmt10.nl` (format, 10-sector)
    - F11 (unload floppy disk)
  * On the PC side:
    - `dd if=FIXDISK2.0+IN.cpio of=discim bs=512 seek=10 count=790`
  * On the UNIX side:
    - F11 (load floppy disk)
    - `cd /tmp`
    - `dd if=/dev/rfp021 of=fixdisk.1 bs=512`
    - F11 (unload floppy disk)
  * On the PC side:
    - `dd if=FIXDISK2.0+IN.cpio of=discim bs=512 seek=10 count=790 skip=790`
  * On the UNIX side:
    - F11 (load floppy disk)
    - `cd /tmp`
    - `dd if=/dev/rfp021 of=fixdisk.2 bs=512`
    - F11 (unload floppy disk)
    - `cat fixdisk.1 fixdisk.2 > fixdisk.tmp`
    - `dd if=fixdisk.tmp of=fixdisk2.cpio bs=1024 count=685`
    - `mkdir fixdisk; cd fixdisk`
    - `cpio -icduvmB < ../fixdisk2.cpio`
    - `./Install`


## Creating the Diags floppy

- Create an empty floppy disk image file and mount it.
- Get [S4DIAG Enhanced](http://unixpc.taronga.com/kernel/s4diag.cpio.gz) and unpack it (gunzip/cpio)
- Run the Install script -- this will format the floppy, install the loader and copy the Enhanced diagnostics onto the disk.

In Expert mode (type `s4diag` at the prompt) -- the `V` command should show version `???` for Standard diags, or `???` for Enhanced.


## Creating the UNIX boot floppy

This disk replaces the Floppy Unix boot floppy.

- If you haven't already - install FIXDISK 2.0
- Create an empty floppy disk image file and mount it.
- Format the floppy and install the normal loader: `iv -i /dev/rfp020 /usr/lib/iv/FD10nl`
- Create the filesystem: `mkfs /dev/rfp021; dismount -f`
- Mount the filesystem: `mount /dev/fp021 /mnt`
- Copy the kernel: `cp /UNIX3.51m /mnt`
- Create the kernel link: `ln /mnt/UNIX3.51m /mnt/unix`
- Set owner, group and permissions: `chown root /mnt/UNIX3.51m; chgrp root /mnt/UNIX3.51m; chmod 555 /mnt/UNIX3.51m`
- Unmount the floppy: `umount /dev/fp021`


## Creating a combination disk

This has not been tested. It's theoretically possible though...

As above -- but use `iv -i /dev/rfp020 /usr/lib/iv/FD10vl` to install the verbose loader.
Also copy the s4diag image to the floppy.

When this disk is booted, the loader will ask which image to boot (`unix` or `s4test`).


## References

[Mightyframe: swapping VHB bootloaders](http://mightyframe.blogspot.com/2014/11/swapping-vhb-bootloaders-unix-pc.html)