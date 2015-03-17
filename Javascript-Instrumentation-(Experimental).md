Javascript instrumentation is experimentally supported in Firefox via a Firefox plugin. This plugin is written using the new [jpm](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm) architecture, and as such requires Firefox 38 or higher to run. Unfortunately, selenium does not support Firefox 38 yet, so for now we will pin to version 0.0.23 of jpm.

You should first install npm `sudo apt-get install npm` and then install jpm `sudo npm install -g jpm@0.0.23`.

You can run a stand alone version of the extension using for testing using jpm and a dummy server created with `SocketInterface.py`

1. Navigate to `/automation/Extension/firefox/`
2. Create `profile_dir` as a directory
3. In a separate terminal, run `python SocketInterface.py` and make note of the dummy server address
4. In `profile_dir` create `database_settings.txt` with `host,port,crawl_id`.
5. Run `jpm run -b /usr/bin/firefox-trunk --profile ./profile_dir/ -v`

Once tested, you can package your changes for use with OpenWPM with `jpm xpi`.

As a start, I've ported [FourthParty](https://github.com/fourthparty/fourthparty) (minus the HTTP instrumentation) and made it possible to enable cookie, content policy, and javascript instrumentation via the `browser_params` dictionary.