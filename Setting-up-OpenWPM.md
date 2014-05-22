[Go To Wiki Home](https://github.com/citp/OpenWPM-dev/wiki)

## Installation and Dependencies

Currently, OpenWPM has primarily been written and tested on Ubuntu machines. The following sets of commands should enable it to run on a clean install of Ubuntu.

`sudo apt-get install htop git firefox python-dev python-pip libxml2-dev libxslt-dev libffi-dev libssl-dev build-essential xvfb`

`sudo pip install pyvirtualdisplay beautifulsoup4 selenium netlib pyasn1 PyOPenSSL mitmproxy python-dateutil tld`

`git clone https://github.com/citp/OpenWPM-dev/`

If you need Flash on Ubuntu 14.04 64-bit Amazon EC2 instances, run the following commands:

`sudo sh -c 'echo "deb http://archive.canonical.com/ubuntu/ trusty partner" >> /etc/apt/sources.list.d/canonical_partner.list'`

`sudo apt-get update`

`sudo apt-get install adobe-flashplugin`

## Running a Simple Measurement

The most basic application of the infrastructure is to visit some set of sites and save data, such as HTTP traffic and the cookies placed. The platform will output this information into a SQLite database.

After downloading the OpenWPM code, try running the following command in the main folder.

`python run_simple_crawl.py <db_location> <db_name> <site_list>`

where `<db_location>` is the absolute path of the folder in which you want to dump the crawl database, `<db_name>` is the name of the crawl database and `<site_list>` is the absolute location of a file containing a list of sites, with one site on each line.

Additional platform option flags are contained within `run_simple_crawl.py` and will be displayed when running this program without any arguments. Essentially, this crawl file instantiates an instance of the platform and calls its page visiting function. More details of this high-level infrastructure are contained in the next section:

[Task Manager](https://github.com/citp/OpenWPM-dev/wiki/Task-Manager)

All set up and ready to go? See a more in-depth demo here:

[Platform Demo](https://github.com/citp/OpenWPM-dev/wiki/Platform-Demo)