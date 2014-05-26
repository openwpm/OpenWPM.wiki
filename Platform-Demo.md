[Go To Wiki Home](https://github.com/citp/OpenWPM-dev/wiki)

## Overview

In this section, we present three basic development demos for working on the OpenWPM platform. In the first, we show how to run a basic crawl from scratch. In the second, we show how to add a new command to the platform. In the third, we provide a small example of data analysis that can be performed on the platform

## Running a simple crawl

The script below causes two browsers to crawl over a set of sites in lockstep. The two platform-specific tasks are instantiating the OpenWPM platform and ordering it to visit the given sites. 

A few variations to try are turning headless browsing on or adding multiple browsers. Similarly, changing the line

```manager.get(site, index='**')```

will cause the browsers to be driven in a different way. For instance, setting ```index``` to ```None``` will cause the browsers to visit the site in a first-come, first-serve manner.

````python
from automation import TaskManager
import tempfile
import time
import os

# The list of sites that we wish to crawl
sites = ['http://www.example.com',
         'https://cs.princeton.edu',
         'https://citp.princeton.edu/']

# Creates a temporary directory, where we will save the crawl DB
db_loc  = tempfile.mkdtemp() + '/'
db_name = 'openwpm_demo.sqlite'

# Instantiates the measurement platform
# Launches two (non-headless) Firefox instances which log data using mitmproxy
# Commands time out by default after 60 seconds
manager = TaskManager.TaskManager(db_loc, db_name, browser='firefox', timeout=60,
                                  headless=False, proxy=True, num_browsers = 2)

# Wait for user input to begin the crawl
raw_input("Press ENTER to continue...")

# Visits the sites with both browsers simultaneously, 5 seconds between visits
for site in sites:
    manager.get(site, index='**') # ** = synchronized browsers
    time.sleep(5)

# Shuts down the browsers and waits for the data to finish logging
manager.close()
````

# 