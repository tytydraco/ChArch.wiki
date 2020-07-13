# User Configuration
1) Type `useradd -m <username>` to create a non-root user.
2) Use `passwd <username>` to set the password for the new user.
3) Login as your new user with `su - <username>`.

# SSH Server
You can setup SSHD for wireless access to your chroot container from another device.

1) `ssh-keygen -A`
2) `nano /etc/ssh/sshd_config`
3) Change `#PermitRootLogin` to `PermitRootLogin yes`
4) Change `#PasswordAuthentication` to `PasswordAuthentication yes`
5) Change `UsePam yes` to `#UsePam yes`
6) To start the SSHD server, run `/usr/bin/sshd`
7) On another machine, login using `ssh root@<android ip>` (default root password is `root`)