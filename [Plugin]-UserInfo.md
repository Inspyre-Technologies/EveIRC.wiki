### Author
Namasteh

### Files
* [user_info.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/user_info.rb)
* [userinfo.yaml](https://github.com/Namasteh/Eve-Bot/blob/master/docs/userinfo.yaml)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)
* JSON
* OStruct
* YAML
* Open-URI
* [Cinch-Toolbox](https://rubygems.org/gems/cinch-toolbox)

### Required Eve-Bot Plugins/Helpers
* [CheckAuth (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_auth.rb)
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)
* [CheckMaster (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_master.rb)

### Description
The UserInfo plugin serves as a single plugin to handle all the user-centric information in the bot. This includes information such as twitter handles, LastFM user names, weather locations, birthdays, custom greetings, etc, etc.

### Configuration
In order for this plugin to work it must be loaded in Eve.rb and Plugins.rb, it should be enabled by default, but just in case:

* At the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/user_info.rb"
```
* In the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::UserInfo]
```

### Usage
Here is some information on usage of the plugin:
* !set-w \<location\>: Save your location to the bot for future use in calling weather.
* !set-greeting \<custom-greeting\>: Save a custom greeting for the bot to use when you enter the channel.
* !set-twitter \<handle\>: Save your Twitter handle to the bot for use with the Twitter plugin! (use !@ to call your own Twitter information!)
* !set-birthday \<YYYY-MM-DD\>: Save your birthday to the bot for special surprises!

There are delete commands as well:

* !del-w: Delete your location data from the bot.
* !del-greeting: Deletes your custom greeting from the bot.
* !del-twitter: Deletes your Twitter handle from the bot.
* !del-birthday: Deletes your birthday from the bot.