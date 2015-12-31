Javascript instrumentation is supported in Firefox via a Firefox plugin. This plugin is written using the new [jpm](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm) architecture, and as such requires Firefox 38 or higher to run.

You should first install npm `sudo apt-get install npm` and then install jpm `sudo npm install -g jpm`.

You can run a stand alone version of the extension using for testing using `jpm run` to test the extension. Currently, the extension will print all SQL queries to the console when used in this mode. Normally these queries would be passed on to the `DataAggregator`. 

Once tested, you can package your changes for use with OpenWPM with `jpm xpi`.

The instrumentation uses [FourthParty](https://github.com/fourthparty/fourthparty) (minus the HTTP instrumentation) as a starting point. At this point, a large portion of Fourthparty has been changed.

It possible to enable cookie, content policy, and javascript instrumentation via the `browser_params` dictionary.