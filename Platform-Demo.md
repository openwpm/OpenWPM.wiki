[Go To Wiki Home](https://github.com/citp/OpenWPM/wiki)

## Overview

In this section, we present three basic development demos for working on the OpenWPM platform. In the first, we show how to run a basic crawl from scratch. In the second, we show how to add a new command to the platform. In the third, we provide a small example of data analysis that can be performed on the platform

## Running a simple crawl

The script below causes three browsers to crawl over a set of sites in lockstep. The two platform-specific tasks are instantiating the OpenWPM platform and ordering it to visit the given sites. 

````python
from automation import TaskManager
import tempfile
import time
import os
import copy
import json

NUM_BROWSERS = 3

# The list of sites that we wish to crawl
sites = ['http://www.example.com',
         'https://princeton.edu',
         'https://citp.princeton.edu/']

# Loads the default manager preferences and 3 copies of the default browser dictionaries
manager_params, browser_params = TaskManager.load_default_params(NUM_BROWSERS)

# Update browser configuration (use this for per-browser settings)
for i in xrange(NUM_BROWSERS):
    browser_params[i]['disable_flash'] = False #Enable flash for all three browsers
browser_params[0]['headless'] = True #Launch only browser 0 headless

# Update TaskManager configuration (use this for crawl-wide settings)
manager_params['data_directory'] = '~/Desktop/'
manager_params['log_directory'] = '~/Desktop/'

# Instantiates the measurement platform
# Commands time out by default after 60 seconds
manager = TaskManager.TaskManager(manager_params, browser_params)

# Visits the sites with all browsers simultaneously
for site in sites:
    command_sequence = CommandSequence.CommandSequence(site)
    command_sequence.get(sleep=0, timeout=60)
    command_sequence.dump_profile_cookies(120)
manager.execute_command_sequence(command_sequence, index='**') # ** = synchronized browsers

# Shuts down the browsers and waits for the data to finish logging
manager.close()
````

Generally, measurement crawls should be able to be run using scripts with lengths on the order of 100 lines of code. Even within this short script, there are several different options that a user can change. For instance, changing the line

```manager.execute_command_sequence(command_sequence, index='**')```

will cause the browsers to be driven in a different way. Setting `index` to `None` will change from the three browsers crawling in lock-step (i.e. each browser visits the same page in a synchronized way) to crawling the sites in a first-come, first-serve manner as browsers become available (i.e. each browser visits a different site).

More importantly, users can change the settings for task manager and individual browsers so that, for instance, certain browsers can run headless while others do not. We provide a method to read the default configuration settings into a dictionaries that can be passed to the `TaskManager` instance. Note that browser configuration is **per-browser**, so this command will return a list of dictionaries if `NUM_BROWSERS` is greater than 1.

`manager_params, browser_params = TaskManager.load_default_params(NUM_BROWSERS)`

## Adding a new command

OpenWPM commands exist as part of a command sequence object, which allows one to string together a sequence of actions for a browser to take and deploy that sequence to the first available browser from the manager. Adding a command to a `CommandSequence` object will cause the browser to execute it immediately after the previously added command as long as the previous command does not time out or fail.

Suppose we want to add a top-level command to cause the browser to jiggle the mouse a few times. We may want to have the browser visit a site, jiggle the mouse, and extract the links from the site. 

First, let's define the command in a way that we can call it from the `TaskManager`, serialize the call information, and send it across the process boundary to the `BrowserManager` that has access to the Selenium instance. In ```automation/CommandSequence.py```, we add the following:

````python

def jiggle_mouse(self, num_jiggles, timeout=60):
    """ jiggles mouse <num_jiggles> times """
    self.total_timeout += timeout
    if not self.contains_get_or_browse:
        raise CommandExecutionError("No get or browse request preceding "
                                    "the jiggle_mouse command", self)
    command = ('JIGGLE_MOUSE',num_jiggles)
    self.commands_with_timeout.append((command, timeout))
````

Notice that any arguments to the command are added both to the command sequence top-level method, and are then passed to the `command` tuple to be serialized and sent across the process boundary between the task manager and browser manager. The general format for the `command` tuple is first the internal (string) name of the function followed by the arguments to be passed to the browser manager's function (defined below). A timeout is given and set by default to 60 seconds. This is added to the overall sequence timeout. Finally, we check that the `CommandSequence` instance contains a `get` or a `browse` command prior to this command being added by checking `self.contains_get_or_browse`. This is necessary as it wouldn't make sense to have selenium jiggle the mouse before loading a page.

We next need to actually define the mouse jiggling command within the `BrowserManager`. Commands should be defined within the `automation/Commands/` directory. Since this is a generic browser command we'll add it to `automation/Commands/browser_commands.py`, but feel free to add a new module within `automation/Commands/` for your own custom commands

````python
from selenium.webdriver.common.action_chains import ActionChains

def jiggle_mouse(webdriver, number_jiggles):
    for i in xrange(0, number_jiggles):
        x = random.randrange(0, 500)
        y = random.randrange(0, 500)
        action = ActionChains(webdriver)
        action.move_by_offset(x, y)
        action.perform()
````

Here, `webdriver` is an instance of the Selenium webdriver contained within the `BrowserManager` process. Finally, we need to add in a hook to receive the serialized `command` tuple and call the `BrowserManager` command we just defined. To do so, we add in a new branch condition in `automation/Commands/command_executor.py` within the `execute_command` function. In particular, this function takes in a tuple in which the first argument will be the alias of the higher-level command (in this case `JIGGLE_MOUSE`). The new condition will simply call our newly-defined function as follows:

```python
if command[0] == 'JIGGLE_MOUSE':
    browser_commands.jiggle_mouse(webdriver=webdriver, number_jiggles=command[1])
````

Finally, the command sequence given to the Task Manager to visit a site, sleep for 10 seconds, jiggle the mouse 10 times, and collect links would look like this:

```python
site = 'http://www.example.com'

command_sequence = CommandSequence.CommandSequence(site)
command_sequence.get(sleep=10)
command_sequence.jiggle_mouse(number_jiggles=10)
command_sequence.extract_links()

manager.execute_command_sequence(command_sequence, index='**')
```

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
for url, top_url in cur.execute("SELECT DISTINCT h.url, v.site_url "
                                "FROM http_requests as h JOIN site_visits as v ON "
                                "h.visit_id = v.visit_id;"):
    if user_email in url and url.startswith("http:"):
        fp_sites.add(top_url)

# outputs the results
print list(fp_sites)
````

The variety of data stored in OpenWPM databases (with all instrumentation enabled) allows the above script to easily be expanded into a larger study. For instance, one step would be to see which parties are the recipients of the email address. Do these recipients later place cookies containing the email? Besides the site on which the original email leak was made, on which other first parties do these recipients appear as a third party? All of these questions are answerable through OpenWPM database instances.

Interested on collaborating on OpenWPM? See the next section outlining a development roadmap for the project 

[Future Work](https://github.com/citp/OpenWPM/wiki/Future-Work)