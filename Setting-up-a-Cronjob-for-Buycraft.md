So you've got Buycraft all setup and ready to go. You've already synced it once and it's appearing on your website all nice and pretty. But you don't want to have to keep coming back every so often and clicking that darndable reset button? Well.. why not use Cron like it suggested?

What? You don't know how to setup a Cron job? Well just sit right there in that chair, pull up a cup of coffee and I'll guide you through the process.

* go to http://yourwebsitehere.com/admin/addons and click on settings next to donate.
* Click on Synchronize Donor Store.
* This is where you get the url you're going to need to tell Cron to run. So copy the url that's in red there and set it off to the side in a notepad document for safe keeping. We don't want it to run away, locks and bars ain't going to help. He'll chew right through them.
* We're going to need to login to putty now, we'll need the root account.
* go to /var/spool/cron/crontabs
*  now use your favorite linux text editor. I use nano, because it's cooler, and I'm a big kid. 

* `nano root`

* You're going to create a new line at the bottom of cron tab and you'll enter something similar to this

* `*/5 * * * * wget -O - http://savagecraft.net/addons/Donate/sync.php?key=blahblahblahblahcoffeeblahblah >/dev/null 2>&1`

* You're just going to replace the url with your own url that you kept for safe keeping in that notepad document.. what do you mean it ran away! You were supposed to keep that thing safe, now it's out running around.. probably ate the neighbors dog by now..

* in any case, just press ctrl + x and when it asks you if you want to actually save and your not just trying to play games with it. Press Y

There you go, all done. Nothing else to it. It should auto sync every 5 minutes now. Enjoy!