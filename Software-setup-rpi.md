# Pi Gazing software setup (Raspberry Pi)

This page lists the steps we follow to set up a Raspberry Pi 3 Model B+ to
control a Pi Gazing observatory.  [Separately](Software-setup-pc), you can find
the steps we follow to set up a desktop PC or laptop to take the place of the
Raspberry Pi.

As described elsewhere on this Wiki, you may well want to set up the Pi Gazing
software on a PC, even if you are using a Raspberry Pi to control your camera.

To browse the data recorded by your camera, you will need to set up a web
interface (described below). Given the limited CPU cycles available on a
Raspberry Pi, you may find this runs very sluggishly if you use it while your
camera is observing. The solution to this problem is to set your Raspberry Pi
to export its observations to a PC (which also has the Pi Gazing software and
web interface installed). For more information, see the [PC set-up
instructions](Software-setup-pc).

#### Getting started

Installing Pi Gazing can take around 6 hours to complete, since it includes
building a number of pieces of software from source.  This is scripted to
happen automatically, so that you can leave the Pi unattended while the
software installs.

Start from the latest 32-bit version of Ubuntu (i.e. ARMv7/aarch32; not
ARMv8/aarch64), which is available as an SD card image. You can copy it onto an
SD card as follows, being careful to replace `/dev/sdg` with the Linux device
corresponding to your SD card (getting this wrong may corrupt your hard disk!).
More information is available on the Raspberry Pi website.

Note that the video acceleration features are not supported by ARMv8/aarch64
kernels, so Pi Gazing will fail to build if you select a 64-bit operating
system.

To download the latest image of Ubuntu 18.04 from the Ubuntu website, see the
instructions on this page: <https://ubuntu-mate.org/download/>

```bash
wget https://ubuntu-mate.org/raspberry-pi/ubuntu-mate-18.04.2-beta1-desktop-armhf+raspi-ext4.img.xz
xzcat ubuntu-mate-18.04.2-beta1-desktop-armhf+raspi-ext4.img.xz | sudo dd of=/dev/sdg bs=32M status=progress
sudo sync
```

#### Setting the Pi

Insert the SD card into your Raspberry Pi, and connect a keyboard and monitor.
Boot the Raspberry Pi.

When you are asked to log in, the default username and password are `ubuntu`
and `ubuntu`.

You will be asked to immediately set a new password for the `ubuntu` account,
and then you will be presented with a Linux command prompt.

#### Install packages required to make the Pi headless

```bash
sudo apt-get install openssh-server vim screen
```

#### Set up network interface to Pi

Choose a hostname for your pi, e.g. `meteorpi-clean`.

You should edit the file `/etc/hostname` to contain this name. You should also add a line to the file `/etc/hosts` of the form:

```bash
127.0.0.1 meteorpi-clean
```

You now have two options. Either you can assign your Raspberry Pi a static IP
address, or you can allow it to get its own address via DHCP.

##### Option 1: DHCP

This should already be enabled by default, so you need to do nothing further.

##### Option 2: Static IP address

Create a new file `/etc/netplan/01-netcfg.yaml.` and insert the lines:

```
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
     dhcp4: no
     addresses: [192.168.1.222/24]
     gateway4: 192.168.1.1
     nameservers:
       addresses: [8.8.8.8,8.8.4.4]
```

Replace the IP address `192.168.1.222` with the static IP address you want to
use, and the gateway address `192.168.1.1` with your gateway address.

#### Reboot the Pi (optional)

At this point, you can reboot the Pi if you wish.

Once the Pi is rebooted, you should be able to log into it from other machines
on the same network via the address `meteorpi-clean.local` or similar. This may
make it easier to continue with the following steps while working on other
things.

#### Fetch the Pi Gazing source code

First, you need to install `git` in order to fetch the Pi Gazing source code:

```bash
sudo apt-get -y install git
```

You can then fetch the Pi Gazing source code as follows:

```bash
git clone https://github.com/dcf21/pi-gazing.git
```

#### Configure your installation

Before you start, you need to provide some details about your Pi Gazing
installation.

The file `pi-gazing/configuration_local/installation_settings.conf` contains a
list of settings which describe your set up. It is important that you go
through and set all of these. More information about these settings can be
found [here](Software-configuration).

If you plan to use this Pi Gazing installation to make observations, you
**must** configure your installation's latitude and longitude, your
installation's name and unique ID, the model of camera and lens that you are
using. More details about this can be found on our [software
configuration](Software-configuration) page.

If you are only planning to use this installation as a repository, you can
leave these settings unconfigured. You may still want to set your repository to
export observations to an external server.

#### Build the Pi Gazing code, and install dependent software

You are now ready to build the Pi Gazing software. This step may take around 6
hours on a Raspberry Pi.

```bash
cd pi-gazing
./install.sh
```
#### Set the SD card to run the observing code immediately on boot

Edit the file `/etc/rc.local`. Insert the following lines before `exit 0`:

```bash
# Run Pi Gazing
/home/pi/pi-gazing/src/observe/observe.sh &
```

