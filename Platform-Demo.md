[Go To Wiki Home](https://github.com/citp/OpenWPM-dev/wiki)

## Overview

In this section, we present three basic development demos for working on the OpenWPM platform. In the first, we show how to run a basic crawl from scratch. In the second, we show how to add a new command to the platform. In the third, we provide a small example of data analysis that can be performed on the platform

## Running a simple crawl

The script below causes two browsers to crawl over a set of sites in lockstep. The two platform-specific tasks are instantiating the OpenWPM platform and ordering it to visit the given sites. 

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

Generally, measurement crawls should be able to be run using scripts with lengths on the order of the one above. Even within this short script, there are several different options that a user can change. A few variations on the measurement include running the browsers in headless mode or running the crawl with more browser instances. Additionally, changing the line

```manager.get(site, index='**')```

will cause the browsers to be driven in a different way. For instance, setting ```index``` to ```None``` will cause the browsers to visit the site in a first-come, first-serve manner.

## Adding a new module

TODO: jiggle mouse example

## Running a simple analysis

Suppose that we ran the platform over some set of sites while logged into several sites while using a particular email. During the crawl, we turned on the proxy option to log HTTP traffic. One possible threat is, perhaps due to sloppy coding, the first-party leaks the user's email as plaintext over HTTP traffic. Given an OpenWPM database, the following script logs the first-party sites on which such a leakage occurs.

````python
import sqlite3 as lite

# connect to the output database
wpm_db = "<absolute_path_to_db>"
conn = lite.connect(wpm_db)
cur = conn.cursor()

# dummy user email and set of first-party sites on which email is leaked
user_email = "alice.bob@insecure.com"
fp_sites = set()

# scans through the database, checking for first parties on which the email is leaked
for url, top_url in cur.execute('SELECT DISTINCT url, top_url FROM http_requests'):
    if user_email in url and url.startswith("http:"):
        fp_sites.add(top_url)

# outputs the results
print list(fp_sites)
````

The variety of data stored in OpenWPM databases (assuming all logging settings are on) allows the above script to easily be expanded into a larger study. For instance, one step would be to see which parties are the recipients of the email address. Do these recipients later place cookies containing the email? Besides the site on which the original email leak was made, on which other first parties do these recipients appear as a third party? All of these questions are answerable through OpenWPM database instances.