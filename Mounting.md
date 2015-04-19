# Introduction
To mount a BitLocker Drive Encrypted (BDE) volume you can use bdemount.

There is support for the following back-ends:

* Dokan library
* fuse
* OSXFuse

To build bdemount see [Building](https://github.com/libyal/libbde/wiki/Building).

# Mounting
To mount a BDE volume you can either:

* mount it directly from a device file;
* mount it directly our of a RAW storage media image at a certain offset.

To mount directly from a device file:
```
bdemount -r 599907-126192-034078-378543-435050-262383-683309-100661 /dev/sda2 /mnt/bdevolume/
```

To mount directly our of a RAW storage media image at a certain offset:
```
bdemount -r 599907-126192-034078-378543-435050-262383-683309-100661 -o 524288 image.raw /mnt/bdevolume/
```

Note that bdemount takes an offset in bytes if you're copying the output from mmls multiply by the sector size:
```
bdemount -r 599907-126192-034078-378543-435050-262383-683309-100661 -o $(( 1024 * 512 )) image.raw /mnt/bdevolume/
```

This will expose a device file that provides the RAW volume data contained in the BDE volume.
```
/mnt/bdevolume/bde1
```

If you get the error:
```
No sub system to mount BDE volume.
```

That means fuse was not detected when building the bdetools, check if you have fuse-dev installed and if ./configure is able to detect it.
The last part of the ./configure output shows you this in an overview.

You can now mount the device file as a loopback device:
```
mount -o loop,ro /mnt/bdevolume/bde1 /mnt/ntfs_file_system
```

## Obtaining the volume offset
There are several ways to obtain the volume offset.

* Linux fdisk
* mmls of the [SleuthKit](http://www.sleuthkit.org)

### Linux fdisk
On Linux you can run fdisk with the list option (-l):
```
sudo fdisk -l /dev/sda
```

Or directly on a partitioned RAW storage media image file:
```
fdisk -l image.raw
```

## Why is /mnt/bdevolume/ not accessible as root
By default fuse prevents root access to the mount point when a BDE volume is mounted.
To enable this functionality first check the fuse documentation.

Make sure the fuse configuration file:
```
/etc/fuse.conf
```

Contains:
```
user_allow_other
```

Pass "allow_root" to the fuse sub system using the bdemount -X option:
```
bdemount -X allow_root -r 599907-126192-034078-378543-435050-262383-683309-100661 image.raw /mnt/bdevolume/
```

## Windows
To mount a BDE volume on Windows:
```
bdemount -r 599907-126192-034078-378543-435050-262383-683309-100661 -o 524288 image.raw x:
```

At the moment the bdemount keeps a hold on the console.

This will expose a device file that provides the RAW volume data contained in the BDE volume.
```
X:\BDE1
```

# Unmounting
You can unmount /mnt/bdevolume/ using umount:
```
umount /mnt/bdevolume/
```

Or fusermount:
```
fusermount -u /mnt/bdevolume/
```

## Windows
At the moment terminate the process running in the console.

# Troubleshooting
First of all make sure to check the output of configure.
If you're seeing something like the following output configure was unable to detect an usable fuse.
```
Building:
   ...
   FUSE support:                                    no
```

On Mac OS X:

* make sure that you only have OSXFuse installed and not another variant, like MacFuse, besides it.
* try adding the C pre processor flags that set the fuse API version, e.g.

```
CPPFLAGS=-DFUSE_USE_VERSION=26 ./configure
```

* if all else fails; file a support issue and attach config.log

On Ubuntu:
```
fusermount – failed to open /etc/fuse.conf – Permission denied
```

Make sure you're part of the group fuse:
```
sudo addgroup <username> fuse
```

If fusermount keeps complaining it cannot open fuse.conf:
```
sudo chmod o+r /etc/fuse.conf
```

