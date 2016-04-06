[Go To Wiki Home](https://github.com/citp/OpenWPM/wiki)

## Virtual Machines

OpenWPM is developed and deployed almost exclusively on Ubuntu machines. As such, we provide both an Ubuntu 14.04 64-bit VM option as well as instructions for a manual install on your personal machine.

### VirtualBox 
Image: [OpenWPM-Demo-v0.6.0.ova](https://webtransparency.cs.princeton.edu/openwpm/OpenWPM-Demo-v0.6.0.ova)

User: `openwpm`

Password: `openwpm`

Instructions for import are available [here](http://www.virtualbox.org/manual/ch01.html#ovf)

## Manual Installation and Dependencies

Currently, OpenWPM has primarily been written and tested on Ubuntu machines. The following sets of commands should enable it to run on a clean install of Ubuntu.

`git clone https://github.com/citp/OpenWPM/`

`cd OpenWPM`

`./install.sh`

This script should use the `apt-get` repository and the `pip` repository to install the necessary packages. You may get a prompt for your password as the installs use `sudo`. You may also get a prompt that asks if you would like to install a set of packages, which you should agree to.

The script will install a specific version of Selenium and Firefox which we know to work well together. This may not be the same version of Firefox that is installed on your system.

If you are developing the Firefox extension and need to re-compile the xpi install the dependencies in `install-dev.sh`.

## Running a Simple Measurement

The most basic application of the infrastructure is to visit some set of sites and save data, such as HTTP traffic and the cookies placed. The platform will output this information into a SQLite database.

After downloading the OpenWPM code, try running the following command in the main folder.

`python demo.py`

which will, by default, visit several pages and place a sample crawl database on your Desktop. You can configure the crawl by changing additional platform flags (per browser) in the `browser_params` list of dictionaries. You can find the available flags in `automation/default_settings.json`.

[Task Manager](https://github.com/citp/OpenWPM/wiki/Task-Manager)

All set up and ready to go? See a more in-depth demo here:

[Platform Demo](https://github.com/citp/OpenWPM/wiki/Platform-Demo)