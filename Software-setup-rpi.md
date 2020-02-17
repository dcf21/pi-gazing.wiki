# Pi Gazing software setup (Raspberry Pi)

This page lists the steps we follow to set up a Raspberry Pi 4 Model B to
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

Start from the latest version of Raspbian Buster Lite, which is available as an
SD card image. You can copy it onto an SD card as follows, being careful to
replace `/dev/sdg` with the Linux device corresponding to your SD card (getting
this wrong may corrupt your hard disk!).  More information is available on the
Raspberry Pi website.

To download the latest image of Raspbian Buster Lite, see the instructions on
this page: <https://www.raspberrypi.org/downloads/raspbian/>

```bash
wget https://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2020-02-14/2020-02-13-raspbian-buster-lite.zip
unzip 2020-02-13-raspbian-buster-lite.zip
cat 2020-02-13-raspbian-buster-lite.img | sudo dd of=/dev/sdg bs=32M status=progress
sudo sync
```

#### Setting the Pi

Insert the SD card into your Raspberry Pi, and connect a keyboard, monitor, and
network cable.  Boot the Raspberry Pi.

Once the Pi starts up, you can log in with the username `pi` and the password
`raspberry`.

#### Istall packages required to make the Pi headless

```bash
sudo apt-get update
sudo apt-get -y install openssh-server vim screen git
touch /boot/ssh
```

#### Reboot the Pi

At this point, you should reboot the Raspberry Pi:

```bash
sudo reboot
```

Once the Pi is rebooted, you should be able to log in again at a command
prompt.

#### Fetch the Pi Gazing source code

Fetch the Pi Gazing source code as follows:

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
hours.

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

