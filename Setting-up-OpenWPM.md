[Go To Wiki Home](https://github.com/citp/OpenWPM/wiki)

## Virtual Machines

OpenWPM is developed and deployed almost exclusively on Ubuntu machines. As such, we provide two Ubuntu 14.04 64-bit VM options in addition to instructions for a manual install on your personal machine. Both VMs are version 0.1.1 of OpenWPM, so we recommend running `git pull origin master` to get a newer version if necessary.

### Amazon EC2 AMI
Image: [Public ami-2862a640](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-2862a640)

We recommend running on an m3.medium EC2 instance. Note that you will need an EC2 account and will be charged while using the VM if you decide to go this route. Be sure to terminate your instance of the VM when finished.

### VirtualBox 
Image: [OpenWPM-0.1.1.ova](http://www.cs.princeton.edu/~ste/openwpm/OpenWPM-0.1.1.ova)

User: `OpenWPM`

Password: `password`

Instructions for import are available [here](http://www.virtualbox.org/manual/ch01.html#ovf)

## Manual Installation and Dependencies

Currently, OpenWPM has primarily been written and tested on Ubuntu machines. The following sets of commands should enable it to run on a clean install of Ubuntu.

`git clone https://github.com/citp/OpenWPM/`

`cd OpenWPM`

`./install.sh`

This script should use the `apt-get` repository and the `pip` repository to install the necessary packages. You may get a prompt for your password as the installs use `sudo`. You may also get a prompt that asks if you would like to install a set of packages, which you should agree to.

The script will install a specific version of Selenium and Firefox which we know to work well together. This may not be the same version of Firefox that is installed on your system.

If you need Flash on Ubuntu 14.04 64-bit Amazon EC2 instances, run the following commands:

`sudo sh -c 'echo "deb http://archive.canonical.com/ubuntu/ trusty partner" >> /etc/apt/sources.list.d/canonical_partner.list'`

`sudo apt-get update`

`sudo apt-get install adobe-flashplugin`

If you are developing the Firefox extension and need to re-compile the xpi:

`sudo apt-get install npm`

`ln -s /usr/bin/nodejs /usr/bin/node` since the Ubuntu package manager names it `nodejs`

`sudo npm install -g jpm@0.0.23`

## Running a Simple Measurement

The most basic application of the infrastructure is to visit some set of sites and save data, such as HTTP traffic and the cookies placed. The platform will output this information into a SQLite database.

After downloading the OpenWPM code, try running the following command in the main folder.

`python demo.py`

which will, by default, visit several pages and place a sample crawl database on your Desktop. You can configure the crawl by changing additional platform flags (per browser) in the `browser_params` list of dictionaries. You can find the available flags in `automation/default_settings.json`.

[Task Manager](https://github.com/citp/OpenWPM/wiki/Task-Manager)

All set up and ready to go? See a more in-depth demo here:

[Platform Demo](https://github.com/citp/OpenWPM/wiki/Platform-Demo)