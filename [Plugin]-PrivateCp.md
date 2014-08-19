### Authors
Namasteh

### Files
* [private_cp.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/private_cp.rb)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)

### Required Eve-Bot Plugins/Helpers
* [CheckMaster (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_master.rb)

### Description
There are certain functions of the bot that you won't want to use in a public channel for various reasons. This plugin serves to house those functions and will only respond and is able to be triggered in a personal message with the bot.

### Configuration
**FIRST YOU NEED TO HAVE A MASTER OF THE BOT (see "Masters" for more info)**

In order for this plugin to work it needs to be loaded into the bot. It should be loaded by default, but just in case:

* First, at the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/private_cp"
```
* Second, in the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::PrivateCp]
```

### Usage
**In order to use these commands you must be a Master of the bot, authed with NickServ, and be in a personal message with the bot!**

* !say \<channel\> \<message\>: This will force the bot to say a message in the given channel.
* !act \<channel\> \<action\>: This will force the bot to say an action in the given cahnnel.
* !ns \<command\>: This will force the bot to send a command to NickServ.
* !cs \<command\>: This will force the bot to send a command to ChanServ
