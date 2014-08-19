### Authors
@Namasteh

### Files
* [fun.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/fun.rb)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)

### Required Eve Plugins/Helpers
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

### Description
The _Fun_ plugin simply contains some fun things that you can use in the channel.

### Configuration
In order for this plugin to work it needs to be loaded into Eve-Bot. It should be loaded into the bot by default, but just in case:

* At the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/fun.rb"
```
* In the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::Fun]
```

No further configuration is needed for this plugin.

### Usage
Here are the commands you can use with this plugin:

* !revive \<user\>: Calling this command will cause the bot to throw a "Phoenix Down" on \<user\>, reviving them.
* !rose \<user\>: Calling this command will cause the bot to give a rose to \<user\> from you!

Example:
> [17:24:40] <@Namaste> !revive dave

> [17:24:44] Eve throws a Phoenix Down on dave, effectively reviving them!

> [17:25:46] <@Namaste> !rose dave

> [17:25:46] Eve gives dave a rose from Namaste.

> [17:25:46] <@Eve> --<--<--{@