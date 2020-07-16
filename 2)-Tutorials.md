Remember: If you are using a non-ARM device, you MUST specify a rootfs tarball URL. ARM devices are specifically supported by Arch Linux with a hardcoded URL pointing to the latest full rootfs tarball. Other architectures are not so lucky.

# Basic
This tutorial is for those who don't want to do any manual configuration, just a simple isolated chroot container. The default configuration is set to setup Arch Linux in either `/home/chroot/` or `/data/local/chroot/` depending if your host device is a Linux base or an Android base.

Let's start!
1) With root permissions, type `charch`. This will fetch the latest rootfs tarball from Arch Linux directly and automatically configure and enter it. If you are not using an ARM device, you will need to specify a URL to fetch the Arch Linux rootfs tarball from. Sadly, x86_64 does not have a fully functioning prebuilt rootfs tarball like ARM does, but it does have an extremely minimal bootstrap image. Head over to the [Arch Linux Archives](https://archive.archlinux.org/iso/) to find it. Copy the URL for your architecture and use `charch -u <url>`.

If all goes well, you should be logged in as root in your Arch Linux instance. If you get an error, head over to [issues](https://github.com/tytydraco/ChArch/issues) and provide a log to find help on fixing the bug.

2) The first thing you may want to do is update your packages. Type `pacman -Syu` and confirm your upgrades. If you are using the bootstrap rootfs tarball, this may not work as your pacman repositories are not setup. You will need to configure this manually.
3) Once you are finished in your Arch Linux instance, type `exit` to return to your host terminal.
4) You may want to unmount your host partitions from the Arch Linux instance. Type `unarch` to kill any running processes and proceed with the unmount. If you receive an error stating that the unmount failed, you may need to either manually kill any running processes in the Arch Linux instance, or reboot your host device to kill everything and unmount automatically.

# Intermediate
This tutorial is for users who are familiar with Linux syntax, and wish to experiment a bit with multiple chroot instances.

Let's start!
1) Begin with typing `lsarch` as root. This will list all of the rootfs instances that ChArch has created. If you have already completed the Basic tutorial, you should have one rootfs instance: `/home/chroot/rootfs/` on Linux, or `/data/local/chroot/rootfs/` on Android.
2) Let's say you'd like to own multiple rootfs instances, maybe dedicating one to software development, and another for Linux experiments. Since we already have a rootfs instance named `rootfs`, create a new one by typing `charch -n new`.
3) When finished, type `exit` and then `lsarch` to see your new instance list. You should now see two paths, one for `rootfs`, and one for `new`.
4) Let's remove both instances with `rmarch` and `rmarch -n new`. Note that the default rootfs instance (named `rootfs`) does not need to be specified. All ChArch commands assume this default instance name, however, you can specify one explicitly.
5) Now that we removed our rootfs instances, you should also type `rmarch -t` to delete the saved Arch Linux tarball, which can be >500 MiB in size. ChArch keeps the tarball by default for offline installation and to save bandwidth.
6) ChArch can also specify a root directory for your rootfs instances. Let's use `/tmp` as our new default directory. Type `charch -d /tmp`. This will create `/tmp/chroot/` and `/tmp/chroot/rootfs/`.

# Advanced
This tutorial is for power users who would like to try a different Linux flavor besides Arch Linux with ChArch.

1) Pick a flavor of linux that offers prebuilt rootfs tarballs. Some examples include `Kali Linux`, `Ubuntu`, and `Debian`. For this tutorial, we will use `Kali Linux`.
2) Navigate to the official Kali Linux [rootfs tarball](https://build.nethunter.com/kalifs/kalifs-latest/) page. Find the right tarball for your host architecture and copy it to your clipboard.
3) Type `charch -u "<url>" -n kali`, replacing `<url>` with something like `https://build.nethunter.com/kalifs/kalifs-latest/kalifs-amd64-full.tar.xz`.
4) If all goes well, you should be placed directly into a Kali Linux rootfs instance. Type `exit` to return to your host terminal.
5) Note that since you fetched a custom URL with `charch`, your backed-up tarball will be that of the distribution you last fetched. If you ever wish to return to the default Arch Linux tarball fetch, either type `rmarch -t` to remove the tarball entirely, or specify `-f` the next time you create a new rootfs instance with `charch` (i.e. `charch -f -n example`).
6) Let's practice cloning a rootfs instance. Type `cparch kali kali_bk` to backup your rootfs instance. This will take a while.
7) Type `lsarch` to see your rootfs instances. You should see both your original `kali` instance and your `kali_bk` instance.

# Removal
To remove a rootfs instance, simply type `rmarch`. If you want to specify a rootfs name, use `rmarch -n <name>`. To remove just the rootfs tarball, use `rmarch -t`. To remove your entire chroot container folder, type `rmarch -a` (NOTE: all rootfs instances must be removed prior to running this command).

# Sideloading
If you have a custom rootfs tarball that you want to use, but don't want to specify a URL to `charch`, you can manually sideload a tarball.

1) Navigate to your chroot container of choice. The default is `/home/chroot` for Linux and `/data/local/chroot/` for Android.
2) Remove any existing `rootfs.tar.gz` using `rmarch -t`.
3) Copy your rootfs tarball to `rootfs.tar.gz` (the final file should look like `/home/chroot/rootfs.tar.gz`).
4) Type `charch -n <name>` to create a rootfs instance called `name` that will use your custom tarball.
5) Type `rmarch -t` to remove your custom tarball.

If your image is already extracted, or you'd like to sideload a premade rootfs, you can follow these steps.

1) Navigate to your chroot container of choice. The default is `/home/chroot` for Linux and `/data/local/chroot/` for Android.
2) Copy your extracted rootfs here (the final folder could look like `/home/chroot/custom/`).
3) You can directly enter the rootfs using `charch -n <foldername>` (the command could look like `charch -n custom`).

# (Android) Using External Drives
Some power users may prefer to keep their ChArch folder on a MicroSD card or a USB OTG flash drive. There are a few steps we need to take.

1) First we need to figure out which device our external drive is on. With your drive unplugged, type `blkid` as root. Then plug in your drive, and type it again. You should see a new entry show up at the very bottom. It might look something like `/dev/block/sda`, or maybe `/dev/block/sdg`. Keep this path in your memory for later.
2) For chroot to work, your drive must be formatted as a UNIX compatible filesystem. The most popular choices are `ext4` and `f2fs`. If your device kernel supports `f2fs`, I'd suggest using it since it is optimized for flash storage. However, if you are in need of compatibility (i.e. using this ChArch external drive on older devices), I'd suggest `ext4`, as all Android devices support it. Type `mkfs.ext4 -f /dev/block/***`, where `***` is specific to your device. Replace `mkfs.ext4` with `mkfs.f2fs` if you chose to use `f2fs` instead of `ext4`.
3) Now, we need to mount the drive. Type `mount /dev/block/*** /mnt`, replacing `***` with the device specific hardware ID (obviously).
4) Time to create your ChArch directory! Type `charch -d /mnt` to use the default configuration. Note the `-d /mnt`, where `/mnt` is the path to your mounted external drive. Most ChArch commands from now on need a `-d` option if you want it to execute with respect to the external drive.
5) To unmount your rootfs instance, we'll use a similar process to Step #4. Type `unarch -d /mnt`.
6) To unmount your external drive completely, we need to unmount it from the `/mnt` folder. Type `umount /mnt`.