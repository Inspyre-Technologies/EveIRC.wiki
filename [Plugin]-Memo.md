### Authors
Namasteh

### Files
* [memo.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/memo.rb)
* [memos.yaml](https://github.com/Namasteh/Eve-Bot/blob/master/docs/memos.yaml)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)
* YAML

### Required Eve-Bot Plugins/Helpers
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

### Description
The Memo plugin of the bot is used to store messages for users that are away that are sent by other users. The bot will wait for the target user to speak again (in a channel that it is in) and then deliver the stored message via a personal message to the target user.

### Configuration
In order for this plugin to work it must be loaded into the bot. It should be loaded by default but I've included this section just in case.

* First, at the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/memo"
```
* Second, in the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::Memo]
```

### Usage
* !memo \<user\> \<message\>: This will have the bot store the message until the target user is seen speaking in a channel that the bot is in. Then the bot will deliver it via a PM.

