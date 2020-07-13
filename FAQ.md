# Q: My non-root users can't use the internet!
A: You might need to add your non-root users to the net groups.

1) Type `groups` and find the net related ones (`inet`, `net_raw`)

If there are no net groups, add them manually to the top of `/etc/group`:

```
inet:x:3003:root
net_raw:x:3004:root
```

2) `usermod -a -G inet <username>`
3) `usermod -a -G net_raw <username>`

# Q: Where am I supposed to find rootfs tarballs?
A: I wish there was a universal rootfs tarball hub, but there isn't. Each distro has their own page with their own supported architectures. Here are some common distro rootfs tarball links.

- [Arch Linux](http://fl.us.mirror.archlinuxarm.org/os/)
- [Ubuntu](http://cdimage.ubuntu.com/ubuntu-base/releases/)
- [CentOS](http://isoredirect.centos.org/altarch)
- [Kali Linux](https://build.nethunter.com/kalifs/kalifs-latest/)

# Q: What is the default DNS?
A: Using the DNS from the host machine is unreliable, especially on Android, as it is extremely volatile. The default DNS is from Cloudflare.

- Primary: `1.1.1.1`
- Secondary: `1.0.0.1`

# Q: (Android) Why is my `/data` partition suddenly mounted with `suid` and `exec`?
A: ChArch remounts your chroot container root directory with `exec` and `suid` to allow chroot to function, and for `sudo` to work properly. `unarch` will **not** remount it with `nosuid` and `noexec`, since other chroot instances could be running at the time, and remounting the filesystem could break the running instance. Rebooting will remount with the default mount options.