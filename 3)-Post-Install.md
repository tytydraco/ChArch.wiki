# Adding Non-Root Users
1) Type `useradd -m <username>` to create a non-root user.
2) Use `passwd <username>` to set the password for the new user.
3) Login as your new user with `su - <username>`.

# SSH Server
You can setup SSHD for wireless access to your chroot container from another device. Note that you may want to specify `-k` to `charch` to keep your rootfs instance mounted, even after you exit the terminal.

1) Create your SSH keys with `ssh-keygen -A`.
2) Start editing the SSHD config with `nano /etc/ssh/sshd_config`.
3) Change `#PermitRootLogin` to `PermitRootLogin yes`.
4) Change `#PasswordAuthentication` to `PasswordAuthentication yes`.
5) Change `UsePam yes` to `#UsePam yes`.
6) To start the SSHD server, run `/usr/bin/sshd`.
7) On another machine, login using `ssh root@<android ip>` (default root password is `root`).

# X11 VNC Server
Use a VNC server to access a virtual display inside your rootfs instance.

1) Install the essentials: `pacman -S xf86-video-dummy xorg xorg-xinit xorg-fonts-misc x11vnc`.
2) Install the desktop environment or window manager of your choice: `pacman -S i3 dmenu`.
3) Install a compositer if you want transparency effects: `pacman -S picom`.
4) Edit `/etc/X11/xorg.conf.d/10-headless.conf` and paste the contents below to configure your virtual display.

```
Section "Monitor"
        Identifier "dummy_monitor"
        HorizSync 28.0-80.0
        VertRefresh 48.0-75.0
        Modeline "1920x1080" 172.80 1920 2040 2248 2576 1080 1081 1084 1118
EndSection

Section "Device"
        Identifier "dummy_card"
        VideoRam 256000
        Driver "dummy"
EndSection

Section "Screen"
        Identifier "dummy_screen"
        Device "dummy_card"
        Monitor "dummy_monitor"
        SubSection "Display"
        EndSubSection
EndSection
```
Source: [Arch Xorg Wiki](https://wiki.archlinux.org/index.php/Xorg)

5) Edit `~/vnc.sh` to create a script for easy VNC setup:

```
#!/bin/sh

if [ $EUID != 0 ]; then
    sudo "$0" "$@"
    exit $?
fi

export DISPLAY=:0
X &
sleep 1
x11vnc -geometry 1280x720 -forever -defer 0 -wait 5 -nonap -noxdamage -threads &
i3 &
picom -b &
```

NOTE: If your x11vnc fails with an error about `shmget`, add `-noshm` to the x11vnc command line.

NOTE: For a custom resolution, add `-geometry <horizontal>X<vertical>` to the x11vnc options list. A lower resolution will typically be faster.

8) Make it executable with `chmod +x ~/vnc.sh`.
9) If you are using picom as your compositer, you'll need to disable vsync or else it will spit out and error. Create a new configuration with `cp /etc/xdg/picom.conf /root/.config/picom.conf`.
10) Edit `/root/.config/picom.conf` and find the line that says `vsync = true;`, then change it to `false` instead.
11) You'll probably want a graphical terminal emulator and maybe a browser. Type `pacman -S alacritty firefox` to get them.
12) Execute: `~/vnc.sh`.
13) Now open a VNC viewer on your host machine, and use `localhost:5900` as the address.

# X11 Forwarding Over SSH
Unlike VNC, which requires a separate dummy display driver and X server, X11 forwarding can use an existing X11 server.

1) Edit `/etc/ssh/ssh_config` on the client computer; uncomment `# Host *` and change `# ForwardX11 no` to `ForwardX11 yes`.
2) Edit `/etc/ssh/sshd_config` inside the rootfs instance; change `#X11Forwarding no` to `X11Forwarding yes`.
3) Start SSHD inside the rootfs instance with `/usr/bin/sshd`.
4) On the client computer, connect to your server with `ssh -XYC root@<ip-address>`.
5) Start an X11 application, such as Alacritty or Firefox.

# X11 Android Server
This is similar to X11 forwarding over SSH, except the X11 server is hosted from a standalone application. 

1) Install [XServer XSDL](https://play.google.com/store/apps/details?id=x.org.server) on your Android device.
2) Enter your rootfs instance with `charch`.
3) Type `export DISPLAY=:0` and `export PULSE_SERVER=tcp:127.0.0.1:4713` to forward X11 and audio to the XServer app.
4) Start an X11 application, such as Alacritty or Firefox.