* For the v2 plugin, you must be using the latest version of NamelessMC **v2** (currently v2-pre6)
* Make sure the api is enabled in the control panel
* Make sure that legacy api is disabled
* The API url should be in this format: `yoursite.com/index.php?route=/api/v2/API_KEY`. In NamelessMC versions older than v2-pre7 the control panel provides the api url in this format `yoursite.com/v2/API_KEY` which does not always work.
* Go to the address in your browser. Does it work? If it says "invalid api method" somewhere it works. If it works in your browser but not from the plugin, you are probably using cloudflare or some other ddos prevention system:
* Are you using cloudflare? Either use the non-cloudflare webserver address in config.yml, or find a way to exempt requests from the plugin in cloudflare from any checks.
* Restart your server, maybe it was an old error