### Authors
- @b0nk 
- @Namasteh

### Files
- [last_fm.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/last_fm.rb)

### Dependencies
* Cinch
* JSON

### Required Eve-Bot Plugins/Helpers
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

### Description
The LastFM plugin queries Last.FM when you trigger it. Using the Last.FM API the user can get "now playing" information and use the "TasteOMeter" to compare their tastes with other IRC users or usernames on Last.FM.

### Configuration

In order for this plugin to work the following is required to insert into Eve.rb for operation.

At the end of plugins.rb put this:

```ruby
require_relative "../lib/plugins/last_fm"
```
In the c.plugins section of Eve.rb put this:

```ruby
[Cinch::Plugins::LastFm]
```
You will now need an API key which you can get from [here](http://www.last.fm/api/account/create), best part is; it's free!

Now, take your newly created API key and insert the following into Eve.rb where 'foo' is your new API key. **DO NOT SHARE YOUR KEY WITH ANYONE OR COMMIT IT TO GITHUB**:
```ruby
c.plugins.options[Cinch::Plugins::LastFm]  = { key: 'foo' }
```

### Usage
Here comes the fun part, the usage of the plugin by users in your channel. 
* !np: Returns what your user name is currently playing on LastFM for through your scrobbler.
* !compare \<user/username\>: This will compare the tastes of you and another IRC user or you and a user of LastFM.

Example of !np:
> [17:14:23] <@Namaste> !np

> [17:14:24] <@Eve> (Last.FM)Namaste - Track: "Master of Tides" | Artist: Lindsey Stirling | Album: "Shatter Me" | Loved <3 | Plays: 3 | electronic, violin, bestsongever, electric strings

Example of !compare:
> [17:18:35] <@Namaste> !compare dave

> [17:18:36] <@Eve> (Last.FM) Comparison: Namaste [========        ] dave | Similarity 46% | Common artists: Meat Loaf, Psy, Quiet Riot, The Doors, "Weird Al" Yankovic
