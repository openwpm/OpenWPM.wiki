There are a number of commands that can be sent to the TaskManager.

## get

Using `manager.get(URL)` will load `URL` in a tab. The cookies, flash_cookies, http_request, http_response, and localStorage tables will be modified in the database.

## extract_links

Calling `manager.extract_links` will extract the links from `<a>` tags on the current page and save them to the `links_found` table. This can be used to find all the links on a page navigated to using [get](#get).  

The`links_found` table has two columns, `found_on` and `location`. `location` is a link that was found on the page stored in the `found_on` column. The`links_found` table will only exist if `extract_links` was called.