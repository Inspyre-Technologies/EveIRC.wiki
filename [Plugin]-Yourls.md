The Yourls plugin will allow users on IRC to have the bot send shortened URLs to the specified channel.

## Features
* Activate via a private message so you won't flood channels with huge URLs.
* You can have the bot output all converted URLs to a collection channel for later review/reference
* Will only work on channels the bot owner adds to the configuration (to avoid upsetting channel owners who dislike shortened URLs
* Set an auto-expiration time on shortened URLs
* Create custom keywords in your shortened URLs!

## Usage

```irc
<PRIVMSG:Eve> <Taylor> !yourls #lobby -t 30m <long_url>

<MSG:#Lobby> <@Eve> Taylor sent this link: <shortened_url>
```

**_Information/the existence of this plugin is subject (and likely) to change!!_**