# Setting up the Pi Gazing software on a Linux PC

This page lists the steps we follow to set up the Pi Gazing software on a
desktop PC or laptop.

There are two reasons why you might want to do this:

* You might be planning to plug your Pi Gazing camera into your PC, and use
  your PC to analyse the video stream (instead of a Raspberry Pi).

* You might be planning to use your PC as a central repository for your
  observations. In this case, you will have a Raspberry Pi controlling your
  camera, but you will set this to upload its observations to your PC each day,
  where you will find the web interface is a lot more responsive.

In both cases, the set up installations are very similar.

#### Getting started

The steps below assume that you are running Ubuntu 18.04 LTS. The steps will be
almost identical on any other version of Ubuntu or Debian, though some package
names will be slightly different.

We don't currently have instructions available for other Linux distributions,
though you simply need to translate the names of Ubuntu packages into
corresponding packages in your package manager.

#### Fetch the Pi Gazing source code

```bash
sudo apt-get -y install git

# Pull an image of the Pi Gazing control software from GitHub

git clone https://github.com/dcf21/pi-gazing.git
```

#### Build code, and make directories for data storage

```bash
cd pi-gazing
./install.sh
```

#### Configure your installation

You now need to provide some details about your Pi Gazing installation.

The file `pi-gazing/configuration/installation_settings.conf` contains a list
of settings which describe your set up. It is important that you go through and
set all of these. More information about these settings can be found
[here](Software-configuration).

If you plan to use this Pi Gazing installation to make observations, you
**must** configure your installation's latitude and longitude, your
installation's name and unique ID, the model of camera and lens that you are
using. More details about this can be found on our [software
configuration](Software-configuration) page.

If you are only planning to use this installation as a repository, you can
leave these settings unconfigured. You may still want to set your repository to
export observations to an external server.

#### Additional set up

Once you have correctly configured your `installation_settings.conf` file, you
may need to run a couple of scripts to propagate this into the database.

1. Add your observatory's details to the database

	If you plan to make observations with this installation, you need to run the
script

```bash
pi-gazing/src/cmd_line_admin/update_observatory_status.py
```

	You will be asked a series of questions allowing you to manually enter the
latitude, longitude, lens name, etc. If these are correctly set in your
`installation-info.py` file, you can simply press enter each time to accept the
defaults.

2. Set up a web interface user account

	You will probably want to create user logins for the observatory's web
interface:

```bash
pi-gazing/src/cmd_line_admin/update_user.py
```

	You should leave the `roles` option as its default value of `user voter
obstory_admin import` to give the account you create full administrative
privileges. Run the script multiple times to create multiple logins. Note that
you can create more account later through the web interface if required.

3. Configure your observatory to upload its data to an external server

	If you want this system to export observations to an external server, you
need to have added your log in details to the remote server to the file
`installation_info.py` (see our [software
configuration](Software-configuration) page). Then, run the script:

```bash
pi-gazing/src/initialisation/default_exports.py
```

	This will configure your camera to upload all events and images to the
remote server. If you don't run this, the installation will not upload its data
to any external location.
