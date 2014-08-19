### Authors
@Namasteh

### Files
* [wikipedia.rb](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/wikipedia.rb)

### Dependencies
* [Cinch](https://rubygems.org/gems/cinch)
* [Cinch-Toolbox](https://rubygems.org/gems/cinch-toolbox)

### Required Eve-Bot Plugins/Helpers
* [CheckIgnore (Helper)](https://github.com/Namasteh/Eve-Bot/blob/master/lib/plugins/config/check_ignore.rb)

### Description
The _Wikipedia_ plugin for Eve-Bot queries Wikipedia for the terms provided and returns with the closest matching article, with a preview.

### Configuration
In order for this plugin to work you must make sure it's loaded into the bot. It should be loaded by default, but just in case:

* At the end of plugins.rb put this:
```ruby
require_relative "../lib/plugins/wikipedia.rb"
```
* In the c.plugins section of Eve.rb put this:
```ruby
[Cinch::Plugins::Wikipedia]
```
This plugin needs no additional configuration or API keys as it scrapes HTML data from the page.

### Usage
The following command can be used:
* !(wiki(pedia)) \<terms\>: Returns with the article most closely matching your terms.

Example:
> [17:02:39] <@Namaste> !wiki Boxxy

> [17:02:41] <@Eve> Wikipedia ∴ Boxxy is a character performed by American Internet celebrity, Catherine "Catie" Wayne, known for her highly energetic vlogs.[2] Her rise in popularity began in late 2008 and early 2009. [http://is.gd/9jhmPg]