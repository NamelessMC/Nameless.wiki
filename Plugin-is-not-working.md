If you get nullpointerexceptions in the console while the server is running, when using plugin commands, etc. restart the server. These errors happen when the plugin failed to load, so have a look at the console for any errors at startup. It's probably one of the errors below.

If you get `MalformedJsonException`, `JsonSyntaxException`, `Use JsonReader.setLenient(true) to accept malformed JSON`, `Not a JSON Object: null`, etc. follow the instructions below

* For v2-pr7 use version beta-32, for v2-pr8, v2-pr9 use 1.0.0-alpha
* Make sure the api is enabled in StaffCP
* Make sure that legacy api is disabled (skip if you are using v2-pr8+)
* If you're using pr9, make sure to update the endpoints as explained in the [installation instructions](https://www.spigotmc.org/resources/nameless-plugin-for-v2.59032/)
* The API url should be in this format: `http(s)://yoursite.com/index.php?route=/api/v2/API_KEY`.
* Make sure the URL does not redirect. For example, if your website uses `https://` it is very important that the API URL uses `https://` not `http://`
* Go to the address in your browser. Does it work? If it says "invalid api method" somewhere it **works** (NOT an error). If it works in your browser but not from the plugin, skip the next point
* If you have access to a linux command line, run `curl yourapiurl`, it should say "Invalid API method", if it does not, use `curl -v yourapiurl` to get more information.
* Are you using CloudFlare? Either use the non-CloudFlare webserver address in config.yml, or find a way to exempt plugin requests from CloudFlare checks. [This CloudFlare support page](https://support.cloudflare.com/hc/en-us/articles/200504045-Using-CloudFlare-with-your-API) may help. [Example by KentuckyFriedData in discord](https://cdn.discordapp.com/attachments/471036966276825098/678630234685177865/unknown.png)
* If you are getting `MalformedJsonException: Use JsonReader.setLenient(true)` errors but not using cloudflare it's probably your webhost messing with the plugin's requests. If you are using shared hosting, contact them.
* Restart your server, maybe it was an old error