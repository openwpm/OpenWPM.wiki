There are a number of commands that can be sent to the TaskManager.

# CommandSequence API
The TaskManager has a method `manager.execute_command_sequence()`, which accepts a `CommandSequence` object. The CommandSequence object allows you to concatenate multiple commands together to be executed by one browser in a single logical "site visit." For example:

```python
cs = CommandSequence(url='http://www.example.com', reset=False) # Top level site to visit
cs.get() # Visit the page
cs.dump_flash_cookies() # Record flash cookies from site visit
manager.execute_command_sequence(cs)
```

The available commands of a CommandSequence are:

## get
Using `cs.get(sleep, timeout)` will execute a visit to the CommandSequence's `url`. The cookies, flash_cookies, http_request, http_response, and localStorage, and site_visits tables will be modified in the database.

## browse
Using `cs.browse(num_links, sleep, timeout)` will load `URL` in a tab as `cs.get()` would. Once loaded, the browser will visit `num_links`, returning back to the homepage after each link. All links selected will be from the same hostname as `URL`. This may require a longer timeout, especially when used with [bot detection mitigation](https://github.com/citp/OpenWPM/wiki/Advanced-Features/). 

## save_screenshot
`cs.save_screenshot(screenshot_name, timeout)` will take a screenshot of the current page and save it to [data_directory]/screenshots/screenshot_name.png.

## dump_page_source
`cs.dump_page_source(dump_name, timeout)` will dump the html of the current rendered page to a file in [data_directory]/sources/dump_name.html.

## dump_flash_cookies
Calling `cs.dump_flash_cookies(timeout)` will read from flash storage and save any changes to the state since the URL of the CommandSequence was first retrieved (via 'get' or 'browse'). Note that this command closes the tab, so all commands that rely on the page existing should be done before this.

## dump_profile_cookies
Calling `cs.dump_profile_cookies(timeout)` will read from the browser's cookie store and save any changes to the state since the URL of the CommandSequence was first retrieved (via 'get' or 'browse'). Note that this command closes the tab, so all commands that rely on the page existing should be done before this.

## dump_profile
Calling `cs.dump_profile(dump_folder, closer_webdriver=False, compress, timeout)` saves the browsers local state as a gzipped tar into `dump_folder`. If `close_webdriver` is set to `True`, the manager will close the webdriver so all browser data syncs to disk before copying. You will likely want to use with command with `close_webdriver = True` when saving that state at the end of a crawl.

## extract_links

Calling `cs.extract_links(timeout)` will extract the links from `<a>` tags on the current page and save them to the `links_found` table. This can be used to find all the links on a page navigated to using [get](#get).  

The`links_found` table has two columns, `found_on` and `location`. `location` is a link that was found on the page stored in the `found_on` column. The`links_found` table will only exist if `extract_links` was called.


# Simple API (deprecated)

## get

Using `manager.get(URL)` will load `URL` in a tab. The cookies, flash_cookies, http_request, http_response, and localStorage, and site_visits tables will be modified in the database.

## browse

Using `manager.browse(URL, num_links)` will load `URL` in a tab as `manager.get()` would. Once loaded, the browser will visit `num_links`, returning back to the homepage after each link. All links selected will be from the same hostname as `URL`. This may require a longer timeout, especially when used with [bot detection mitigation](https://github.com/citp/OpenWPM/wiki/Advanced-Features/). 

**NOTE**: All records in the database will have a `visit_id` set to the corresponding site_url in the site_visits table, even for resources requested during visits to sub-links on the page. For example, some `http requests` may be labeled as coming from `http://www.yahoo.com` when they are actually from `http://www.yahoo.com/news/` after a homepage link was clicked.
