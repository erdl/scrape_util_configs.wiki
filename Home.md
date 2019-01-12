# How to add Webctrl sensors to frog-uhm project

Modify `webctrl-config.toml` and `value-remap.toml`, specifically:
 1. Start from `webctrl-config.toml` and copy and paste the template from the other sensors, modifying webctrl sensor path (i.e. the ABSPATH), and giving it a unique name and the proper unit. 
 2. Then go to `value-remap.toml` and scroll to the bottom where a long list of sensor names is being assigned a purpose id. Here, you have to manually concatenate the `building`, `sensor name you created` and `unit` with the `-` symbol, as done with the others. 

After this is done, you are all set. Wait enough time for the cron-job to re-run scrape-utils, and check the reading table for the purpose ids you added, they should be there. No resets in the server are necessary. 

If you are wondering what the other block of purpose ids are, they are likely some within logic of scrape-utils to perform average operations, etc from a collections of sensors. No one knows how to edit that, so please do not modify.

Lastly, note that the webctrl-config.toml is NOT versioned. This is because it unfortunately also includes the username and password of the API, which should NOT be versioned. Because of that, we gave up versioning the value-remap.toml, to avoid inconsistency of the files and confusion. 
