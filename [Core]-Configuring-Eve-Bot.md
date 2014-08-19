## Eve.rb
This is the most important file of the bot. This is the core script that feeds all the information Eve-Bot needs to run.

### Master Dispatch
The first line of the following bit of code from Eve.rb is opening up an array and naming it "Config". The second line is the line that you have to edit for this functionality of the bot. The dispatch function will provide the Masters of the bot with vital information from the bot such as core command usage and other things. Each of the fields as listed: "foo", "bar", "you" can be edited, removed, or added to. What you want to add here are IRC NICKS that you want to receive the broadcasts:

```ruby
Config = OpenStruct.new
Config.dispatch = ["foo", "bar", "you"]
```

### Bot Infomation
```ruby
bot = Cinch::Bot.new do
configure do |c|
c.server = "irc.sinsira.net"
c.channels = ["#Eve"]
c.nick = "Eve"
c.user = "Eve"
c.realname = "Eve 6.5"
```
* c.server: In c.server you want to put the hostname that the bot should connect to. If the network that you want the bot on has a round robin I would suggest you put that in this field in case a server goes down.
* c.channels" In c.channels you want to put a list of channels that you would like the bot to join on connect. In order to use multiple channels you would use the following format:
```ruby
c.channels = ["#Eve",
              "#foo",
              "#bar"
             ]
#Please take note that there are commas after the first two entries, but there is no comma after the last. Only enter a comma if another entry will follow.
```
* c.nick: In the c.nick field you want to enter the nick that you want Eve-Bot to connect under. It is highly advised that you register the nick before connecting that bot, for a seamless flow into operation.
* c.user: In the c.user field you want to enter what you want for the user info of the bot. You can leave this as is or put something else there.
* c.realname: **DO NOT CHANGE THIS FIELD**

You are now ready [add yourself as master](https://github.com/Namasteh/Eve-Bot/wiki/%5BCore%5D-Adding-Yourself-as-Master).